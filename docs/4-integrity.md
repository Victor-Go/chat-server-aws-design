# 4. Data integrity

[← Cost ceiling and capacity](3-cost-and-capacity.md) · Next: [Availability →](5-availability.md)

The service runs on functions that can be frozen, recycled or killed at any moment, against a database that throttles on purpose. Integrity therefore cannot depend on a process finishing what it started. Four mechanisms carry it.

## 1. One request, one commit

Every request runs as a **unit of work**: it reads what it needs, stages its writes in memory, and commits them as **one DynamoDB `TransactWriteItems`** (up to 100 items). Each item written carries a condition on the version that was read.

```mermaid
flowchart TD
    S["Request starts"] --> R["Reads (strong by default)"]
    R --> L["Business logic stages writes in memory<br/>(reads see the request's own staged writes)"]
    L --> C["Commit: one TransactWriteItems<br/>every item conditioned on the version read"]
    C -->|"success"| P["After the commit:<br/>pushes, S3 deletes"]
    C -->|"version changed"| RE["Run the whole unit again<br/>from fresh reads"]
    C -->|"throttled"| B["Answer busy<br/>nothing was written"]
    RE --> R
```

- Either everything a request changes lands, or nothing does. There is no partial state to clean up.
- Side effects that cannot be in a transaction (pushes, S3 deletes) happen **after** the commit. If they fail, the stored data is still right: pushes are best effort, and S3 objects are cleaned by a queue or by their expiry.
- The same unit of work runs against the in-memory store in tests, so the commit semantics are tested without AWS.

## 2. Eventual reads that can never write

Eventually consistent reads cost half. But a unit of work that writes based on a stale read would fail its version checks again and again for as long as the copy is old. So:

```mermaid
flowchart LR
    A["Read-only route<br/>asks for eventual reads"] --> B["Run with eventual reads"]
    B --> D{"Did it want to<br/>write, push or fail?"}
    D -->|"no"| OK["Answer"]
    D -->|"yes"| T["Throw the run away<br/>(nothing left behind)"]
    T --> S["Run again with strong reads"]
```

Sessions, epochs, vault records, messages and group keys are always read strongly. A run under eventual reads leaves nothing outside its commit, so throwing it away is free of side effects.

## 3. Resending is always safe

Clients cannot know whether a request that got no answer arrived. So every message carries a client-chosen id, and the server stores it together with a de-duplication marker **in the same commit**:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant D as DynamoDB

    C->>S: send {conv, clientMsgId: X, ct}
    S->>D: commit message + counter + mark(conv, X)
    D-->>S: ok
    S--xC: ack lost (socket dropped)
    C->>S: send again {conv, clientMsgId: X, ct}
    S->>D: read mark(conv, X): exists
    S-->>C: ack with the stored seq (nothing new written)
```

- A refusal (`busy`) leaves nothing behind, so the resend is a first write.
- A duplicate is answered with the message the server already has, however many times it arrives.
- The client rule is simple: when unsure, send **the same message with the same id**, never a new one. A late `ack` turns a "failed" message into a sent one by itself.

**Paging cannot skip or repeat.** History pages are cut by the server sequence number, which only grows and is never reused. Messages arriving meanwhile cannot shift a page. A client that sees a gap in sequence numbers on a pushed frame loads what is between.

## 4. Work that does not fit one commit: idempotent queues

Some operations are too large for one transaction or for the table's per-second capacity: deleting a chat's files, deleting up to 1,000 favourites when a contact is removed, telling 32 people that a group was dissolved, finishing an account deletion. Each one becomes **a queue row written in the same commit as the decision**, worked off in small steps by the 5-minute sweep.

```mermaid
stateDiagram-v2
    [*] --> Queued: request commits the decision<br/>and the queue row together
    Queued --> Step: sweep picks the row
    Step --> Step: one unit of work does a few items<br/>and shortens the row in the same commit
    Step --> Queued: throttled or killed:<br/>nothing changed, next run continues
    Step --> [*]: last items done,<br/>row deleted in the same commit
```

| Queue | Step size | Guarantee |
|---|---|---|
| `FILEQ` (files of a deleted conversation) | 50 objects | Objects are deleted **first**, records and the row after. A failed S3 call leaves everything for the next run. Downloads are refused as soon as the conversation is gone. |
| `FAVQ` (favourites of a removed chat) | 40 favourites, 5 steps a run | Objects first, then records. Each deletion writes a marker, so every device learns of it on its next sync. |
| `NOTEQ` (shared notebook of a removed chat) | 10 pages, 5 steps a run | The row goes in the same commit as the last pages; a repeat finds nothing. Conversation ids are never reused, so a row cannot delete a later chat's pages. |
| `GNOTE` (notices of a dissolved group) | 5 people | The messages are sent and the row is shortened in one commit: nobody is told twice or skipped, whatever fails or runs at the same time. |
| Account deletion | 15 chats per run | The account is marked `deleting` first (it can no longer act), then every step is idempotent. |
| Data migration | a few accounts per run | `SYS.Schema` records the last finished migration. A new database starts at the newest number. |

## Counters that cannot drift

Counters save reads (see [Cost](3-cost-and-capacity.md)), but a counter is only right while every writer follows the rules. For the favourite counter:

1. It changes only on a **change of state** (not there or deleted → live: +1; live → deleted: −1).
2. It changes **in the same unit of work** as the record, by the number of records that *actually* changed.
3. It is read only through one function. A missing counter means "not counted yet" and is counted from the records on first use.
4. A test runs a mixed sequence of every writer and compares the counter with the records after each step. A tripwire test fails when the number of writers changes, so a new writer cannot be added without being covered.
5. A daily job recounts and corrects. A correction is logged, because it means a writer broke rule 1 or 2.

Monthly counters (messages, file bytes) are conditional updates (`used < limit`) inside the same commit that allows the action, so a burst of parallel requests cannot pass the limit.

## Retention and erasure

Integrity also means that what should be gone is gone.

```mermaid
flowchart LR
    D0["Day 0<br/>message sent,<br/>file uploaded"] --> D30["Day 30<br/>retention ends:<br/>every read hides it"]
    D30 --> D32["Day 30 to 32<br/>DynamoDB TTL<br/>removes the row"]
    D32 --> D33["Day 33<br/>S3 lifecycle<br/>removes the file"]
    D33 --> D37["Day 37 after the<br/>epoch was made<br/>constant destroyed:<br/>any copy is unreadable"]
```

- **Reads never trust TTL.** DynamoDB's TTL can delete up to about 48 hours late, so every read filters out anything older than the retention period itself.
- **Crypto-erase.** A message is sealed under the chat key **and** a weekly epoch constant held by the server. The constant is destroyed 37 days after it was made. From then on, nothing can open those messages, wherever a copy may be.
- **Wipes are immediate.** An administrator can destroy all message epochs or all favourite epochs at once. Rows stay with their metadata until retention ends, but nothing can open them. Every client is told to drop readable text of destroyed epochs from memory.
- **No backups, on purpose.** Point-in-time recovery, backups, exports and streams are off for every table and versioning is off for the bucket, so a restore can never bring wiped text back. Guard tests enforce it.
- **Wipe everything** bumps a generation number first, so any session from before is dead on whichever instance receives it, and is retried until it completes. Until then the server refuses every call.

## Testing the guarantees

- **Contract suite**: one black-box suite defines the protocol. It runs against an in-memory simulator, the local Go server, and the Go server on real DynamoDB tables (under random key prefixes, cleaned up afterwards).
- **Go unit tests** cover what the suite cannot reach from outside: monthly limits at the month boundary, paging, retention, a page reading only a page, counter drift, queue steps, the bound on usage-figure writes under a flood.
- **Infrastructure guard tests** keep the Terraform honest: no backups, provisioned capacity within the free tier, no secrets in state, least-privilege roles.
