# 3. Cost ceiling and capacity

[← Security](2-security.md) · Next: [Data integrity →](4-integrity.md)

## The rule

> Preventing abuse and overspending comes before every feature. The worst possible bill in a month must stay under **250 USD by construction**.

Every feature has to answer one question in its design notes: *what is the most this can cost in a month if someone abuses it as hard as the limits allow?* The answer must be a number, and it must fit under the ceiling together with everything else.

## Why budgets are not caps

AWS Budgets and billing alarms lag by hours, and they only warn. A budget action that attaches a deny policy is a second line, not a cap: one day of a flood at line speed can cost more than the whole ceiling. So the caps are **structural**: the request is refused before the money is spent.

```mermaid
flowchart LR
    REQ["Request"] --> G{"Gateway throttle<br/>10 req/s, 10 msg/s"}
    G -->|"over"| X1["429 at the gateway<br/>(costs nothing)"]
    G --> F["Lambda"]
    F --> Q{"Quota check<br/>in the same commit"}
    Q -->|"over"| X2["429 monthly_limit / file_quota<br/>(nothing stored)"]
    Q --> D{"DynamoDB<br/>provisioned capacity"}
    D -->|"over"| X3["busy<br/>(throttled, never billed)"]
    D --> OK["Done"]
    B["Budget alerts"] -. "early warning only" .-> OPS["Operator"]
```

The four structural caps:

1. **Provisioned DynamoDB capacity.** Overload throttles with `busy`. It never bills more.
2. **API Gateway throttling** on both stages. Requests per second × seconds in a month × price per request is the ceiling of every request-driven cost.
3. **Counters checked in the same unit of work** that allows the action: messages per month, file bytes per month, stored favourite-file bytes. Past the counter the call is refused and nothing is transferred.
4. **A floor on counted size.** A request for 1 byte counts as at least 4 KiB, so a byte quota cannot be turned into millions of tiny objects.

**The shared notebook adds no cost line.** It is one row in the existing `main` table (no new table, no extra capacity, no object storage). A save is about 15 write units (a transaction counts double) and counts as one message of the sender's month, so the monthly limit and the provisioned capacity bound it; past either the answer is a refusal or `busy`, never a larger bill. The edit lock is two small rows with a TTL in the same table: a lock write is about 4 write units, and a renewal within 10 seconds of the last write writes nothing, so a chat makes at most 6 lock writes a minute, and only while somebody edits. Removing a contact or an account deletes the row in the same request.

## The worst-case table

Each line is a limit multiplied by a price. A month is 2,592,000 seconds. Prices are reference figures of the order AWS lists. Hong Kong is somewhat dearer than US regions, and the figures are re-checked whenever a limit is raised.

| Cost line | Bounded by | Worst case in a month | Order of cost |
|---|---|---|---|
| HTTP API requests | 10 req/s stage throttle | 25.9 M requests | ≈ 26 to 35 USD |
| WebSocket messages | 10 msg/s stage throttle | 25.9 M messages | ≈ 26 to 35 USD |
| WebSocket connection minutes | 5 sockets per person × invited people × 2-hour max life | 100 people: 21.6 M minutes | ≈ 5 USD |
| Lambda invocations | the two throttles + one sweep per 5 minutes | ≈ 52 M | ≈ 10 USD |
| Lambda compute | concurrency × memory × time | concurrency limit × 0.5 GB × 2.59 M s | per unit of concurrency ≈ 17 USD |
| DynamoDB | **provisioned** 25 RCU + 25 WCU (free tier) | cannot grow | 0 |
| DynamoDB storage | 30-day retention, 30,000 messages per person per month | well under the 25 GB free tier | 0 |
| S3 storage | per-person monthly byte quota (≤ 256 MB), 33-day expiry, stored favourite quota (≤ 100 MB) | 100 people: about 35 GB | ≈ 1 USD |
| CloudWatch Logs | 10 req/s × one short access-log line, 7-day retention | ≈ 8 GB ingested | ≈ 5 USD |
| CloudWatch metrics and alarms | about 28 metrics a day, 6 alarms (free tier is 10) | | < 1 USD |
| Voice call audio with no direct path | 10 msg/s on its own route, 1000 ten-minute tickets a month | 25.9 M frames in, 18 M out | ≤ 80 USD |

The request-driven lines together come to roughly 75 to 90 USD at a sustained flood at the throttle, all month, and the call-audio route adds at most about 80 USD. Normal use is inside the free tier.

### Files and signed URLs

A signed S3 address is a bearer token: until it expires, it can be used as often as the holder likes. So the quota counts the address **when it is issued**, and addresses live only 2 minutes and fix the upload length. With registration by invitation only, only a signed-in invited person can get an address at all, so egress is bounded by who can hold one. The design for opening registration to strangers is in place: bytes then go through the API function, which counts every byte against per-person and global counters.

### Voice calls

A call has up to four people and is a **mesh**: every two people have their own WebRTC connection, so the server stays stateless and only ever relays a small signalling frame from one person to one other (a contact). Each connection's description carries its candidates, so a pair costs two to four frames: a call of two is about 4 to 8 frames, a call of four about 30. The one limit that matters is the WebSocket API's throttle, which is for everybody together, so the clients start pairs as people answer instead of all at once. Ringing somebody costs one counter write, and a person can ring nine people a minute. A call that hears nothing for 15 seconds ends by itself. The record of a call is an ordinary end-to-end encrypted message written by the caller; when the call ended because the network went, the caller keeps it and sends it again once it is back, and says how the call ended in one more small frame (`summary`) that the other person shows as a note on its own device. The server stores nothing for it. The person who started a call can remove somebody or end it for everybody; the server keeps no call state, so the clients enforce it by dropping their own connection to whoever was removed. People in a call need not be each other's contacts: whoever rang them vouches, and the server proves it without keeping state by handing both a signed, six-hour pass for that pair and that call, which the signalling frames carry.

**When a pair has no direct path** (strict NATs, some mobile networks), its audio goes over the WebSocket API and Lambda. Lambda cannot be a TURN server (it accepts no UDP and cannot listen), so the browsers do it themselves: 200 ms pieces of 16 kHz ADPCM, a played-out delay of about half a second. Forwarding touches no database: the server seals a ten-minute ticket naming the other person's socket, and a frame is forwarded on the ticket alone. One frame serves up to three listeners, so a speaker is 5 frames a second whatever the size of the call. Two caps bound the cost: the route's own throttle (10 a second for everybody) and 1000 tickets a calendar month, which limit forwarding to 600,000 seconds. A relayed call of two costs about 0.12 USD an hour. Prices used (ap-east-1, 2026-12-10): 1.265 USD a million WebSocket messages, 0.28 USD a million Lambda requests, 0.12 USD a GB out.

An optional TURN server of our own, with a lower delay, is designed to cap itself: `max-bps` per allocation and a total bandwidth quota set the most it can move in a month (2 Mbit/s for a month is about 650 GB, which fits the ceiling on a fixed-price instance). Only people allowed to call get relay credentials, each for one hour. Each pair is its own allocation, so the per-user allocation quota is 6 (a call of four holds three per person).

What a group call adds to the relay's bytes, worst case, with every pair relayed (a voice is about 60 kbit/s on the wire, about 26 MB an hour each way):

| Call | Voices through the relay | Per hour of call |
|---|---|---|
| 2 people | 2 | about 52 MB |
| 4 people | 12 (each of four sends to three) | about 310 MB |

Per person-hour that is three times a call of two. At about 20 person-hours a month the worst case is about 1.6 GB, and the usual case (10 to 20 % of pairs have no direct path) is 0.1 to 0.3 GB: under 0.15 USD, inside the instance's transfer allowance. The caps are unchanged; they allow about three calls of four, fully relayed, at the same moment.

## The capacity budget

The DynamoDB free tier is **25 read and 25 write capacity units for all tables and indexes together**. Capacity is split by measured demand, not guessed:

```mermaid
pie showData
    title Read capacity units (25)
    "main" : 20
    "ephemeral" : 3
    "ephemeral by_user index" : 2
```

```mermaid
pie showData
    title Write capacity units (25)
    "main" : 18
    "ephemeral" : 5
    "ephemeral by_user index" : 2
```

- `main` gets the most: every message, vault write and contact lands there.
- The `by_user` index is the tightest part of `ephemeral`: every push queries it. A message to a group of 10 reads about 5 units of it. One minute of 60 group messages or 180 private messages runs on DynamoDB's burst credit (unused capacity is kept for about 5 minutes). A sustained rate above that throttles; it never bills.
- A guard test fails the build if the defaults add up to more than 25 + 25.
- Raising capacity is a single variable, at about 0.59 USD per write unit and 0.12 USD per read unit a month beyond the free tier, and every unit added is written into the worst-case table.

## Cost engineering: reads

> A database charges for what it **reads**, not for what it returns.

Read cost is **measured per route** in production: every `GetItem` and `Query` on `main` asks for `ReturnConsumedCapacity` (free), and the units are booked under the route pattern (`GET /messages`, `WS send`, ...). The status page shows the top routes by units for the last 7 days. The rules that follow:

| Rule | How it is applied |
|---|---|
| **A limit must reach the store** | A page of 50 messages passes `Limit 51` down to the `Query`. A chat of 2,700 messages costs 6 read units per page, independent of the chat's length. A test fails if a page reads more than a page. |
| **Count by an index, not by loading records** | User and group totals come from small index partitions, not from loading every record. A person's favourite count is a field (`FavN`) on the user record, kept in the same commit as every change: one read instead of up to 500. |
| **Read eventually where nothing is written** | Pages that only read (sign-in sync, status, users) use eventually consistent reads: half the units. A unit of work that turns out to write is thrown away and run again with strong reads (see [Data integrity](4-integrity.md)). |
| **Never scan what an attacker can grow** | Listing all connections is a `Query` of one partition, not a `Scan` of a table that also holds challenges anyone can create. |
| **Stop at the first expired item** | History is read newest first; the first message past retention ends the search. |
| **Cache what is safe to cache** | `GET /health` keeps its answer for 20 seconds per instance. No timer is used (a frozen Lambda has none): the cached entry carries its time and is compared with the request's own clock. |
| **Probe cheaply** | The 5-minute sweep asks "is there work?" with eventual reads, and does the work with strong ones. A finished data migration is remembered instead of being checked every run. |

## Cost engineering: writes

- A transaction costs **twice** the units of its items. Write units are booked per route from `ReturnConsumedCapacity` on every commit, so the expensive routes are visible.
- **Large blobs are not in the database.** A 350 KB file as a transaction would be about 700 write units, against 18 provisioned per second. Files go to S3.
- **Fan-out is queued.** Telling 32 group members that a group was dissolved costs 4 units each. It goes through a queue row worked off 5 people per step, so a burst never exceeds the table's capacity.
- **Read marks in a group cost no extra write.** Where each member has read to is already kept for the unread count, so showing it adds only pushes: one to a member whose view of the others moved, none when a later reader reaches a message someone has already read. A position only moves forward and never past the last message, so the pushes are bounded by the number of messages (and a group has at most 32 members).
- **Read marks are confirmed.** A read mark sent over the socket is answered with one small frame once it is stored. Without that answer within a second the page sends the mark again, at most three more times. A repeat moves nothing, so it costs reads and no write, and it stays under the same stage throttle.
- **Usage figures never write once per event.** Each instance collects in memory and flushes at the end of a request, paced by a token bucket (a burst of 5, then one every 10 seconds). A flood of refused requests moves the write rate by at most 6 a minute per instance, however many requests it is. A failed flush is **not retried**: a throttling table must not be asked again.
- **Activity is written at most every 30 seconds per session.** The page reports activity at most once a minute; the server writes it at most once every 30 seconds per session and answers the rest without writing, and there is one session per account, so a signed-in caller who sends it in a loop cannot use up the short-lived table's write capacity.
- **Errors write nothing about their caller.** Otherwise an attacker could spend write capacity by causing errors.

```mermaid
flowchart LR
    E["Events in one instance<br/>(errors, messages, bytes,<br/>read and write units)"] --> M["In-memory totals"]
    M --> TB{"Token bucket<br/>burst 5, +1 per 10 s"}
    TB -->|"token"| W["One UpdateItem ADD<br/>to the day's item<br/>(500 ms timeout)"]
    TB -->|"no token"| M
    W -->|"fails"| DROP["Drop, count the failure,<br/>no retry for a minute"]
```
