# 1. Architecture

[← Overview](../README.md) · Next: [Security →](2-security.md)

## Goals and scope

- A private chat for a small, invited group of people: 1:1 chats, groups of up to 32, text, voice messages, images, files, favourites, voice calls.
- End-to-end encrypted. The server routes and stores ciphertext.
- Runs on AWS serverless with **no idle cost** and a **hard ceiling** on the worst-case bill.
- Reachable from networks where a single domain or IP range may be blocked.

## Components

| Component | Role | Why this choice |
|---|---|---|
| **API Gateway HTTP API** | Every REST call (accounts, vault, contacts, history, groups, files, management) | Cheapest managed HTTP front, stage-level throttling, access logs with no query strings |
| **API Gateway WebSocket API** | Live traffic: send, push, read marks, heartbeat, call signalling, and call audio when there is no direct path | Managed connections. The server pushes with `PostToConnection`, so no server keeps a socket open |
| **Lambda `api`** (512 MB) | The HTTP routes | 512 MB because a proof-of-work check is 16 Argon2id hashes of 8 MiB each, and Lambda CPU scales with memory |
| **Lambda `ws`** (256 MB) | `$connect`, `$disconnect`, `$default` frames | Small frames, small function |
| **Lambda `jobs`** (256 MB) | The 5-minute sweep, daily jobs, the AWS usage collector, the operator task | **No public address** and a role of its own (see [Security](2-security.md)) |
| **EventBridge Scheduler** | Starts `jobs` every 5 minutes | One clock. Daily jobs run when they are 24 hours past their last run |
| **DynamoDB `main`** | Users, vault records, contacts, groups and wrapped keys, messages, invites, configuration, audit log, queues, usage figures | Provisioned capacity: overload throttles instead of billing |
| **DynamoDB `ephemeral`** | Sessions, proof-of-work challenges, WebSocket tickets, login-failure counters, connections | Everything has a TTL. Kept apart so short-lived churn never competes with user data for capacity |
| **S3 files bucket** | Encrypted voice messages, images and sent files, files saved with favourites | Large blobs (up to 2 MB) would cost up to about 2,000 write units each as a database transaction |
| **SSM Parameter Store** | OPAQUE server keys, proxy and origin verification secrets | SecureString, read by the functions at start. Never in Terraform state |
| **CloudWatch** | Logs (7 days), 6 alarms, metrics for the usage page | Inside the free tier (10 alarms) |

All three functions are **one Go code base** built three times (`arm64`, `provided.al2023`). The same handler also runs locally on `net/http` with in-memory storage, so the contract tests run against the identical logic.

## Storage abstraction

```mermaid
flowchart TB
    H["Route handlers<br/>(accounts, chat, groups, admin)"] --> U["Unit of work<br/>reads, staged writes, version checks"]
    U --> KV{"KV interface"}
    KV --> MEM["In-memory KV<br/>local server, unit tests"]
    KV --> DDB["DynamoDB KV<br/>Query, GetItem,<br/>one TransactWriteItems per commit"]
    H --> T{"Transient interface"}
    T --> TM["In-memory"]
    T --> TD["DynamoDB ephemeral<br/>TTL, conditional deletes"]
    H --> S{"Sockets interface"}
    S --> SL["In-process sockets"]
    S --> SA["API Gateway Management API<br/>PostToConnection / DeleteConnection"]
```

Every backend behind each interface passes the same tests, and the full contract suite runs against real DynamoDB under random key prefixes that are cleaned up afterwards.

## Data model

Two tables, single-table design inside each. Partition and sort keys are prefixed by kind.

```mermaid
erDiagram
    USER ||--o{ VAULT_RECORD : "owns (ciphertext)"
    USER ||--o{ CONTACT : has
    USER }o--o{ GROUP : "member of"
    GROUP ||--o{ WRAPPED_KEY : "one per member per generation"
    CONVERSATION ||--o{ MESSAGE : "MSG#conv / seq"
    CONVERSATION ||--|| COUNTER : "next seq"
    MESSAGE ||--|| DEDUPE_MARK : "conv + clientMsgId"
    USER ||--o{ MONTHLY_COUNT : "messages, file bytes"
    FILE_RECORD ||--|| S3_OBJECT : "files/id"
    QUEUE_ROW }o--|| CONVERSATION : "FILEQ, FAVQ, GNOTE"
```

Messages live in `main`, not in their own table, so that one transaction can write **the message, the conversation counter, the de-duplication marker and the sender's monthly count** together.

The `ephemeral` table holds everything that may vanish: session hashes, challenges (single use, 2 minutes), WebSocket tickets (single use, 30 seconds), failure counters and connection records. Its one index (`by_user`) finds a person's open sockets for push.

## A request, end to end

Sending a message over the WebSocket:

```mermaid
sequenceDiagram
    autonumber
    participant A as Sender browser
    participant G as WebSocket API
    participant F as Lambda ws
    participant D as DynamoDB main
    participant E as DynamoDB ephemeral
    participant B as Recipient browser

    A->>A: Encrypt text with chat key and week's epoch constant
    A->>G: {t:"send", conv, clientMsgId, epoch, ct}
    G->>F: $default frame
    F->>E: Check session is live (strong read)
    F->>D: Read membership, counter, monthly count
    F->>D: TransactWriteItems: message + counter + dedupe mark + monthly count
    alt committed
        F-->>A: ack {seq, used}
        F->>E: Query by_user index for recipient sockets (eventual)
        F->>G: PostToConnection to each socket
        G-->>B: {t:"message", ...}
    else throttled
        F-->>A: error busy (nothing was written)
        A->>G: same frame, same clientMsgId, after 1.5 to 3 s
    end
```

Read marks use the same socket. The reader's page sends `{t:"read", conv, upTo}`, the function stores the position, answers `readAck` and pushes `read` to the sender. A mark that is not answered within a second is sent again, at most three more times. The push to the sender is sent once, so a page that is looked at and still shows its newest message as unread asks for the position itself.

What this shows:

- The server stamps the authenticated sender and the sequence number. It never trusts a sender id from the client.
- The commit happens **before** any push. A push that fails is logged and skipped: the data is stored, and the recipient finds it on the next read.
- Pushes to different people go out in parallel (8 at a time), one person's frames in order.

## Files

```mermaid
sequenceDiagram
    autonumber
    participant C as Browser
    participant A as Lambda api
    participant D as DynamoDB
    participant S as S3

    C->>C: Encrypt the file (at most 512 KiB for voice and images, 2 MB for a sent file)
    C->>A: POST /files {conv, size}
    A->>D: Check membership, switch, monthly byte quota. Count size now.
    A-->>C: Signed PUT URL (2 minutes, exact length)
    C->>S: PUT ciphertext
    C->>A: Send the message with the file reference (inside the ciphertext)
    Note over C,S: Download: GET /files/:id returns a 2-minute signed GET URL (members only)
```

The quota counts the size when the address is issued, so an upload that never happens still counts. The signature fixes the length, so only exactly `size` bytes are accepted. Large pictures are stored as one object of two sealed parts (preview, then full picture), so a chat bubble downloads only the preview with an HTTP `Range` request.

## The shared notebook of a 1:1 chat

Every 1:1 chat has one small notebook both people can edit: a single text of at most 1024 characters, the same as a message (about 4.3 KB sealed for Chinese, a third of that for English), one row of the `main` table (`NOTE#<conversation>`), with no expiry. The browser derives a key from the chat key (HKDF-SHA256 with a random salt per save) and seals the text with AES-256-GCM, binding the conversation id and the new version into the authenticated data, so the server stores bytes it cannot read and a text cannot be moved to another chat or replaced by an older one. Writes use the same optimistic version check as the vault: a stale save is refused with the stored version and ciphertext, and the person is offered "keep mine" or "use theirs".

Only one person edits at a time: an edit lock is a 45-second lease that the editing page renews every 15 seconds, so a page that crashes or loses its connection frees the notebook by itself, and the server also frees it when the holder's last WebSocket closes. The other person keeps reading the text as it was last saved, is told that somebody is editing, and sees the change when the editor saves: the save pushes a small notice in the same unit of work and the page reads the notebook again by itself.

Removing a contact deletes the notebook row in the same request as the chat, and deleting an account does the same for each of its chats; being one row, it needs no queue. A new chat between the same two people has a new conversation id, so an old notebook can never reappear.

## Background work

```mermaid
flowchart LR
    S["Scheduler<br/>every 5 min"] --> SW["sweep"]
    SW --> Q1["Close sockets of ended sessions"]
    SW --> Q2["Finish account deletions<br/>(15 chats per run)"]
    SW --> Q3["File queue FILEQ<br/>delete objects, 50 per step"]
    SW --> Q4["Favourite queue FAVQ<br/>40 per step, 5 steps a run"]
    SW --> Q5["Group notices GNOTE<br/>5 people per step"]
    SW --> Q6["Data migration<br/>a few accounts per run"]
    SW --> Q7["AWS usage snapshot<br/>daily or on request"]
    SW --> DJ{"Daily job due?<br/>24 h since last run"}
    DJ --> R["retention"]
    DJ --> DL["deletions"]
    DJ --> FL["files<br/>orphan sweep, counter correction"]
```

Each probe that asks "is there anything to do?" is an eventually consistent read (half price). The work it finds is done with strong reads. Work that does not fit in one transaction is split into small idempotent steps, so a run that is throttled or killed changes nothing that the next run cannot finish (see [Data integrity](4-integrity.md)).

## Infrastructure as code

Everything is Terraform, except the two things Terraform must not hold: the state bucket (created once by hand) and secret values (written once to SSM with the CLI). A test suite over the Terraform (`infra.test.js`) fails the build if, for example:

- point-in-time recovery, backups, streams or exports are switched on for any table, or a table is not provisioned,
- the provisioned capacity of all tables and indexes adds up to more than 25 read or 25 write units,
- Terraform reads or writes any secret value (it would land in the state),
- a log group keeps logs without a retention, or an API Gateway log carries a query string,
- the function role may read SSM parameters other than the chat's own, or S3 objects outside its two prefixes,
- the `api` / `ws` role gains CloudWatch or `DescribeTable` permissions, or the `jobs` function gains a public address,
- the bucket gains versioning, replication, logging, or loses its expiry rule,
- the stack has more than 10 alarms (the free tier).

Deployment uses GitHub Actions with an **OIDC** role that only the `main` branch of the server repository can assume. No long-lived AWS keys exist anywhere.
