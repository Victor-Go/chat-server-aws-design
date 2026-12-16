# 5. Availability

[← Data integrity](4-integrity.md) · Next: [Operations →](6-operations.md)

Availability here has two sides. The usual one: managed services, no servers to patch, graceful behaviour under load. And a less usual one: users on networks where a single domain, an IP range or a whole CDN may become unreachable at any time. The design treats *every name and every path as something that can disappear*.

## Lanes: several independent paths to one backend

A **lane** is an address with its own name, DNS answer, IP range and TLS name, leading to the same backend and the same data. Lanes fail independently.

```mermaid
flowchart LR
    subgraph Copies["Page copies (same build)"]
        P1["Static host 1"]
        P2["Static host 2"]
        P3["Static host 3"]
    end
    subgraph LanesHTTP["API lanes"]
        A["Own domain A<br/>direct to API Gateway"]
        B["Own domain B<br/>through Cloudflare"]
        C["Generated execute-api<br/>address"]
    end
    subgraph LanesWS["WebSocket lanes"]
        WA["ws. on domain A"]
        WB["ws. on domain B"]
        WC["Generated wss<br/>address"]
    end
    Copies --> LanesHTTP
    Copies --> LanesWS
    LanesHTTP --> H["HTTP API"]
    LanesWS --> W["WebSocket API"]
    H --> BE["Same Lambdas, same tables"]
    W --> BE
```

- The server does not care which lane a request used. A session works on all of them, and a WebSocket ticket issued on any API lane is good on any WebSocket lane.
- The same page build is served from **three independent static hosts**. Nothing in a copy is bound to its origin (sessions and usable keys live in memory), so signing in on another copy is just a normal sign-in.
- API Gateway cannot serve an HTTP API and a WebSocket API on one domain name, so every domain carries two host names, `api.` and `ws.`.

## Failover in the client

The client needs no server support to choose a lane.

```mermaid
sequenceDiagram
    participant C as Client
    participant A1 as API lane 1
    participant A2 as API lane 2
    participant A3 as API lane 3

    C->>A1: GET /health
    Note over C: after 1.5 s with no answer, or at once on failure
    C->>A2: GET /health
    A2-->>C: valid health document (first answer wins)
    Note over C: lane 2 is used from now on (memory only)
    C->>A2: requests...
    A2--xC: network error
    C->>A1: GET /health ... A3 ...
    Note over C: a GET is repeated once on the lane that answers.<br/>A write is never repeated on another lane (it may have arrived).
```

- **Any HTTP answer, even an error, is the server's** and does not change the choice. Only no answer at all moves to the next lane.
- **WebSocket**: a lane that does not open within 8 seconds, or is refused, hands over to the next after 250 ms, round and round, with back-off after a full round. A lane that opened stays in use, through drops and the 110-minute roll-over.
- **Checking the live channel without a WebSocket.** A browser hides why a WebSocket handshake failed. So the client sends one plain `no-cors` HTTPS request to each WebSocket host. Any HTTP answer proves that the name, the address, the port and TLS work, which is what a blocker acts on. Nothing runs in the server for it: no Lambda, no database, at any rate.

The status bar tells the person exactly which side is reachable:

| Sign-in interface (`/health`) | Live channel | Shown |
|---|---|---|
| ok | ok | connected, with latency |
| ok | fails | chat channel unreachable (signing in still works) |
| fails | ok | sign-in interface unreachable |
| fails | fails | server unreachable |

## Moving users to new lanes without a rebuild

When a name is blocked, a new one is added and published as a **signed address list**. The phone app, which cannot be redeployed, trusts that list by its signature alone, keeps the newest one, fetches it again when the server cannot be reached, and can be given it by hand as one pasted line:

```mermaid
sequenceDiagram
    participant O as Operator (offline key)
    participant H as Every page copy
    participant C as Client

    O->>O: Add a new lane name (certificate, DNS, mapping)
    O->>H: Publish endpoints.json {seq: n+1, api: [...], ws: [...], sig}
    C->>H: Fetch the list from every copy (at most 2.5 s, before drawing)
    C->>C: Keep lists whose Ed25519 signature verifies.<br/>Take the highest seq.
    C->>C: Its lanes go in front of the build's own,<br/>which stay behind them as the fallback.
```

- The signature uses a key whose **public** half is in the build. The private key is kept offline.
- An address is used only if its host belongs to a **name family fixed at build time** (`*.domain-a`, `*.domain-b`), and the page's Content Security Policy allows nothing else. A stolen signing key alone therefore cannot send users to a foreign server.
- The client fetches every copy's list, so one updated copy is enough for the users of all three.

## Under load: degrade, never fail open

```mermaid
flowchart TD
    L["Load rises"] --> T1{"Above the gateway<br/>throttle?"}
    T1 -->|yes| R1["429 from the gateway.<br/>The client backs off."]
    T1 -->|no| T2{"Above provisioned<br/>DynamoDB capacity?"}
    T2 -->|"burst credit left"| OK1["Served from burst credit<br/>(about 5 minutes of unused capacity)"]
    T2 -->|"no credit"| R2["busy: nothing written.<br/>Client retries once after 1.5 to 3 s,<br/>then shows a resend button<br/>(same message id)."]
    T2 -->|no| OK2["Served"]
```

- `busy` is a clean refusal: the unit of work wrote nothing, so a retry is always safe (see [Data integrity](4-integrity.md)).
- **Push failures never fail the sender.** If looking up a recipient's sockets is throttled, the push is skipped and logged; the sender gets a normal `ack`, and the recipient finds the message on the next read.
- **Clients treat a reconnect like opening the conversation again**: they fetch the newest page and replace their cache. Anything missed while offline (messages, deletions) is picked up by that pull.
- The WebSocket idle timeout is 10 minutes and a connection lives at most 2 hours. The client sends a heartbeat every 5 minutes and reconnects transparently, with jitter, at about 110 minutes.

## Sessions and sockets stay in step

- A socket is bound to the session that issued its ticket. Sign-out, forced sign-out, suspension, password change, expiry and deletion all close it, and every frame re-checks the session.
- API Gateway cannot set a close code when it drops a connection. The server sends a last `{t:"bye", code, reason}` frame, then deletes the connection, and the client treats `bye` as a final close.
- A `410 Gone` from `PostToConnection` deletes that connection record at once. The 5-minute sweep closes sockets of ended sessions that were missed.

## Background work survives failure

- Every scheduled job records its last run, result and consecutive failures. After 10 failures in a row the job stops retrying by itself, so a bug cannot run up a bill, and waits for a manual run from the management page.
- Every queue step is idempotent, so a function that is killed mid-run loses nothing (see [Data integrity](4-integrity.md)).

## Deliberate trade-offs

| Choice | Why |
|---|---|
| **One region** (`ap-east-1`) | A second region would double the provisioned capacity and break the free-tier budget. DynamoDB, Lambda, API Gateway and S3 are already multi-AZ inside the region. |
| **No backups** | A restore would bring back data that users or the operator deleted. Erasure is a feature here, and the retention is 30 days anyway. |
| **Push is best effort** | A durable per-person push queue would cost writes on every message. Pull on reconnect gives the same end result for free. |
| **Throttle rather than scale** | Scaling on demand is what turns a flood into a bill. For a private service, a short `busy` is the right failure. |
