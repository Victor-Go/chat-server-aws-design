# 2. Security

[← Architecture](1-architecture.md) · Next: [Cost ceiling and capacity →](3-cost-and-capacity.md)

## Threat model

| Protects against | Does not protect against |
|---|---|
| Network eavesdroppers | An actively malicious server (it could substitute public keys) |
| Leaks of the database, logs or backups | A tampered front end (the JavaScript is served by the page hosts) |
| Anyone reading AWS storage directly | Metadata analysis: the server sees who talks to whom, when, and sizes |
| Password database theft (no password-equivalent is stored) | |
| Bulk abuse: account farming, password guessing, floods | |

The server is trusted to route and to stamp sender identity. It is never trusted with plaintext.

## Defence in layers

```mermaid
flowchart TB
    subgraph L1["Edge"]
        A1["Lanes: own domains, Cloudflare, execute-api"]
        A2["Optional Cloudflare WAF rate rule on sign-in paths"]
    end
    subgraph L2["Gateway"]
        B1["Stage throttling: 10 req/s HTTP, 10 msg/s WebSocket"]
        B2["WebSocket $connect: Origin + single-use ticket + live session + max 5 sockets"]
    end
    subgraph L3["Function"]
        C1["Exact Origin allow-list on every request (403)"]
        C2["Proof of work on every call a stranger can make"]
        C3["Sessions: hash only, one per account, idle + 12 h absolute expiry"]
        C4["Per-person quotas and limits checked in the same commit"]
        C5["Management lock: step-up with password every 5 idle minutes"]
    end
    subgraph L4["Data"]
        D1["Ciphertext only: messages, files, vault, group keys, notebook pages"]
        D2["OPAQUE: no password-equivalent stored"]
        D3["No backups, 30-day retention, epoch keys destroyed"]
    end
    L1 --> L2 --> L3 --> L4
```

## End-to-end encryption

All cryptography runs in the browser. The server holds ciphertext and public keys.

```mermaid
flowchart LR
    PW["Password"] -->|"OPAQUE + Argon2id<br/>(in the browser)"| EK["export_key (KEK)"]
    EK -->|"wraps"| MK["Vault master key MK<br/>32 random bytes"]
    MK -->|"HKDF per record<br/>AES-256-GCM"| VR["Vault records:<br/>identity private key,<br/>contacts, chat keys,<br/>group keys, favourites"]
    VR --> CK["Chat key / group key"]
    EP["Week's epoch constant<br/>(held by the server,<br/>destroyed after 37 days)"] --> SK
    CK --> SK["Per-message subkey<br/>HKDF(key, epoch ‖ salt)"]
    SK -->|"AES-256-GCM<br/>AAD: version, epoch,<br/>conv, sender, msg id,<br/>key generation"| CT["Message ciphertext"]
```

- **Identity keys** are X-Wing (X25519 + ML-KEM-768), a hybrid post-quantum KEM, used to wrap chat and group keys for a recipient.
- **Every message** gets a fresh subkey, so random nonces are safe. The AAD binds the ciphertext to its conversation, sender, message id and key generation, so it cannot be replayed elsewhere.
- **A message needs two secrets to open**: the chat or group key (the users can destroy it by removing the contact or group) and the week's epoch constant (the server destroys it on schedule). Either side can make old messages unreadable.
- **Vault records** are encrypted one by one with AAD `userId ‖ recordId ‖ version`, so the server cannot swap one record for another.
- **Groups** rotate to a new key generation when a member leaves or is removed. Each member receives the key wrapped to their identity key.
- Nothing is written to cookies, `localStorage`, `sessionStorage` or the Cache API, and the session token and every usable key live only in memory: reloading or closing the page ends the session. IndexedDB is used only for a sign-in that is continued with a short code (below), and holds nothing that opens without the server.

## Authentication: OPAQUE

```mermaid
sequenceDiagram
    autonumber
    participant C as Browser
    participant S as Lambda api
    participant E as ephemeral table

    C->>S: POST /pow/challenge {action: login, subject: handle}
    S->>E: Store challenge (single use, 120 s). Count it as an attempt.
    S-->>C: {salt, parts, bits, memKiB, multiplier}
    C->>C: Solve 16 Argon2id parts (memory-hard)
    C->>S: POST /auth/login/start {handle, pow, startLoginRequest}
    S->>E: Spend the challenge (conditional delete)
    S-->>C: loginResponse (a fake but stable one for an unknown handle)
    C->>C: finishLogin: fails locally on a wrong password
    C->>S: POST /auth/login/finish {finishLoginRequest}
    S->>E: New session (store SHA-256 of token). End every older session.
    S-->>C: sessionToken, wrapped master key
```

- **OPAQUE (RFC 9807)**, ristretto255 + SHA-512 + 3DH, Argon2id stretching on the client. The server never sees the password and stores nothing a stolen database could be brute-forced against offline.
- The credential identifier is the immutable random `userId`, so a rename never forces a password reset.
- **Unknown handles get a fake, stable response**, and failures are counted for them too: the API never reveals whether an account exists.
- **Only current clients are served.** Every API request names the version of the web page or the app, and a request without it or from a version older than the oldest supported one is refused with 426 before any route runs (the health check and the CORS preflight excepted).
- **One session per account.** The account's record names the one session that counts, written in the same transaction as the sign-in, so overlapping sign-ins cannot leave two. A new sign-in ends the older session and closes its sockets with a final `bye` frame.
- Sessions are 256-bit random tokens. Only the hash is stored. Idle expiry is refreshed only by real user activity (heartbeats do not count), with a 12-hour absolute lifetime.
- **A lock ends the session on the server.** When the page locks (idle timeout, signing out, the page being left) it sends a logout without waiting for the answer (`keepalive`), so a session that no page can use again does not stay alive for the server's idle time. If the request is lost, the idle time ends it.
- **Step-up proofs.** Changing the password, deleting the account, unlocking the management pages and wiping everything each need a fresh OPAQUE exchange, which yields a single-use, purpose-bound proof valid for 2 minutes.

## Coming back with a short code, checked by the server

After a password sign-in the Android app and the web page may be continued with a 6-digit code, for a term the person picks (1 to 14 days) that use never extends. An account has one such registration. The web page keeps its registration in IndexedDB, with non-extractable WebCrypto keys where the phone has its hardware keystore. What follows describes the phone; the server's rules are the same for both.

- Registering needs more than a session token: a single-use ticket from that password sign-in, or the password proved again. A single-use ticket only makes the first registration; replacing one takes the password.

- The phone keeps no code and nothing a code can be checked against. What it sends is the code stretched with Argon2id and then keyed by an HMAC key that never leaves the hardware keystore.
- The server checks every code and counts in the same transaction as the answer, so parallel guesses are each counted once. The third wrong one destroys the registration.
- Local data opens only with a random share the server releases after a right code **and** a key of that phone. A copy of the database or of the phone alone opens nothing.
- Each request is signed with a key of the phone, and an unsigned one is not counted: knowing a device id does not let anybody use up the tries.
- A retry of the same entry after a lost answer is not counted twice.
- A session opened with the code has no administrator power. A password sign-in anywhere, a password change, a forced sign-out or a suspension ends the registration.
- The app locks when the screen locks, when it is left, and after 5 idle minutes; screenshots are blocked.

### What is kept between unlocks

A client that is continued with a code keeps what it has read, so that an unlock fetches only what changed: with nothing changed it is three requests.

- Everything kept is encrypted under a random data key, record names included. Messages, pictures and recordings stay the ciphertext that came from the server and are opened only for showing.
- The data key is stored only wrapped, under the server's share and the device's non-exportable key. It is unwrapped into memory after a right code and forgotten at every lock, so a killed process or a power cut is the same as a lock.
- The share is replaced at every unlock without touching the data. The client stores a wrap for the next share before it asks for the replacement and deletes the old wrap only after the server confirms; the server deletes the old share only on proof that the client holds the new one. An interruption at any step leaves a pair that opens, and a copy of the storage from before a replacement opens nothing.
- Whatever ends the sign-in deletes the share in the same transaction, and the end of the term deletes it within minutes. A local deletion that fails leaves bytes that do not open.
- What this gives up: somebody with the device and the code can read what was deleted elsewhere since the device last unlocked.

### Alerts while the app is locked

There is no push service. A locked phone holds one WebSocket that can only say that a message arrived or that somebody is calling.

- The ticket for it is asked with a signature of the phone's hardware key, without the code, and each request must be newer than the last one taken. The socket can read nothing and send nothing but a ping.
- It lasts as long as the sign-in's term: past it, nothing is sent even on a socket still open, and whatever ends the sign-in closes it.
- A message says only that there is one. The frames that make a call ring are passed on so the app can answer once unlocked.
- What it gives away: whoever holds the phone sees that messages and calls arrive.

## Proof of work and abuse controls

Every call a stranger can make costs work, except `GET /health` and asking for a challenge.

| Control | Detail |
|---|---|
| **Memory-hard proof of work** | 16 independent Argon2id parts of 8 MiB. Memory-hard, so a GPU gains little over a phone. Many small parts keep the solve time close to its mean. The server chooses the difficulty, never the client. |
| **Failure multiplier** | After 3 failed sign-ins to a handle, each further failure doubles the work, up to 32×. Counted when the challenge is **issued**, so parallel guessing is counted too. |
| **Backlog multiplier** | Contact requests get dearer when 5 or more are still waiting. |
| **Invites** | Registration is by invitation. Every invite works once, lasts at most 30 days, and is stored as a hash. The invite is checked **before** the handle, so someone without an invite cannot probe which names exist. |
| **Per-person limits** | 30,000 messages a month, a monthly file byte quota, a stored favourite-file quota, at most 5 sockets (a sixth replaces the oldest), at most 9 call invites a minute, text ≤ 1024 characters, voice and images ≤ 512 KiB, sent files (also when saved with favourites) ≤ 2 MB. |
| **Groups are invisible** | No directory and no self-join. Anything about a group a caller is not in answers 403/404. |
| **Deleting in a group** | The owner (or a moderating administrator) can stop ordinary members from deleting messages, their own included. The whole delete request is refused, its files too: the server cannot tell which file a message shows. |
| **Read marks in a group** | A message shows as read once any one other member has read it. The server tells a member only that the position moved: never who read, and never how many. A member who left no longer counts. |
| **Code names** | An administrator can give a person a code name that replaces their handle for everyone else, so two clients introduced here never learn each other's real handle. The real handle of such a person cannot be found by lookup. |
| **Who administers** | An ordinary account learns only of the administrator every new account starts with, of administrators among its contacts and of those in a group with it. Administrators see them all. |

## Who the caller is (client address)

Per-address limits are only as good as the address. The server trusts a forwarded address **only from a lane that proves itself**:

```mermaid
flowchart TD
    R["Incoming request"] --> Q1{"Carries x-proxy-verify<br/>equal to the SSM secret?"}
    Q1 -->|yes| CF["Use cf-connecting-ip<br/>(Cloudflare lane)"]
    Q1 -->|no| Q2{"Carries x-origin-verify<br/>(CloudFront mode)?"}
    Q2 -->|yes| CV["Use CloudFront-Viewer-Address"]
    Q2 -->|no| GW["Use the address API Gateway saw"]
    X["X-Forwarded-For sent by the client"] -.->|"never trusted"| R
```

A request without the secret is never refused. It just keeps the address the gateway saw, so every lane works at once and nobody can choose their own address, and with it their own rate limit.

## Least privilege

```mermaid
flowchart LR
    subgraph R1["Role: lambda (api, ws)"]
        P1["DynamoDB: item and query actions<br/>on the two tables only"]
        P2["S3: files/* and favs/* only"]
        P3["SSM: the chat's own parameters only"]
        P4["API Gateway: post to connections"]
    end
    subgraph R2["Role: lambda-jobs"]
        Q1["Same data access"]
        Q2["cloudwatch:GetMetricData (read-only)"]
        Q3["dynamodb:DescribeTable on the two tables"]
    end
    subgraph R3["Policy: operator"]
        O1["lambda:InvokeFunction on jobs only"]
    end
    subgraph R4["Role: github-deploy (OIDC)"]
        G1["Assumable only by the main branch<br/>of the server repository"]
    end
```

- The public functions **cannot read any account metrics or billing data**. Only `jobs`, which has no public address, can.
- The public functions **cannot invoke `jobs`**, because `jobs` also runs the operator task.
- No Cost Explorer or Budgets permission exists in any role.

## The operator path

Creating administrators, changing their titles, deleting an administrator, letting a locked account sign in again and wiping everything from outside the app are not API calls. They are events sent to the `jobs` function with `lambda:InvokeFunction`, so they are not reachable from the internet at all: only an AWS identity holding the `operator` policy can send them.

```mermaid
sequenceDiagram
    participant O as Operator (AWS SSO)
    participant J as Lambda jobs
    O->>J: {task: admin, op: delete-user, handle, dryRun: true}
    J-->>O: What would go (owned groups, contacts) + token (5 min, single use, this account only)
    O->>O: Type the handle to confirm
    O->>J: {task: admin, op: delete-user, handle, token}
    J-->>O: {ok: true}
    Note over J: Audit log actor: "aws operator" (a name no account can have)
```

A refusal is data (`{ok:false, error}`), not a Lambda error. An administrator invite code is shown once in the answer and never logged.

## Administration inside the app

- Every management call checks a **permission** carried by the caller's title, and the **management lock**: it opens at sign-in, closes after 5 idle minutes, and reopens only with a fresh OPAQUE exchange and proof of work. The server enforces it, so editing the page cannot skip it.
- One administrator cannot sign out, suspend, rename or delete another.
- Every action goes to an append-only audit log.
- Destructive actions need typed confirmation (`WIPE`, `WIPE ALL`, the target's handle) as well as the step-up proof.

## Secrets

| Secret | Where | Notes |
|---|---|---|
| OPAQUE server key pair and OPRF seed | SSM SecureString | Generated once. Never in the repository, environment variables or Terraform. |
| Proxy verification secret | SSM SecureString + a Cloudflare header transform rule | Proves a request came through the Cloudflare lane |
| Origin verification secret | SSM SecureString | For the optional CloudFront mode |
| Signed address list private key (Ed25519) | Offline, in a password manager | Only the public half is in the page build |

Terraform refers to parameter **names**, never values, so no secret ever lands in the state file. A guard test enforces this.

## Logs and personal data

- Logs keep **no bodies, passwords, tokens or tickets**, and are kept 7 days.
- The WebSocket ticket travels in the URL, so API Gateway access logs leave out the query string, and the WebSocket stage logs nothing.
- The HTTP access log records method, path, caller address and user agent for every call, on purpose: it is the one place where the source of a burst of 404s or 429s can be found. Errors write **nothing** about the caller to the database, so an attacker cannot spend the table's write capacity by causing errors.
- The database keeps only the last 10 sign-in records of each person (address, user agent and what the client says about itself: its version, language, time zone and screen size), one per address and client, written in the same transaction as a successful sign-in, and beside them one record of the latest unlock with a code (the same fields), in an item of their own so that the record read by every request stays small. They are shown to management and decide nothing; there is no fingerprinting and no location.
