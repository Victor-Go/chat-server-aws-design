# Chat Server on AWS: System Design

A private, end-to-end encrypted chat service (text, voice messages, images, files, groups, voice calls, a shared notebook in every 1:1 chat) running on AWS serverless in Hong Kong (`ap-east-1`). This repository documents how it is built and why. The server source is private; the web client is open source at [chat-front](https://github.com/Victor-Go/chat-front). This is the design, written for engineers who want to see the reasoning.

The interesting part is not the feature list. It is the set of constraints the service lives under, and how each one is held by construction rather than by hope:

| Constraint | How it is held |
|---|---|
| **The worst possible monthly bill stays under 250 USD**, even under a deliberate flood | Every cost line is bounded by a limit that refuses work *before* money is spent: provisioned database capacity, gateway throttling, per-person and global quotas. Billing alarms are only an early warning. |
| **The server cannot read anyone's messages** | Messages, files, keys and the per-user vault are encrypted in the browser. Passwords never reach the server (OPAQUE). |
| **Data that is deleted is really gone** | Backups, point-in-time recovery, exports and streams are off on purpose. Expired message keys are destroyed (crypto-erase), so even a leaked copy of the table cannot be read. |
| **No request leaves data half-written** | Every request is one unit of work committed as a single DynamoDB transaction with version checks. Long fan-out work goes through idempotent queues. |
| **The service stays reachable when a domain, IP range or CDN is blocked** | Several independent "lanes" (domains and paths) reach the same backend. The page tries them all, and a signed address list moves users to new lanes without a rebuild. |
| **All of it runs inside the AWS free tier at normal load** | 25 read + 25 write capacity units in total, split by measured cost per route. |

## Architecture at a glance

```mermaid
flowchart LR
    subgraph Clients["Browser (the only place plaintext exists)"]
        P["Chat page<br/>3 copies on 3 hosts"]
    end

    subgraph Lanes["Lanes: independent paths to one backend"]
        LA["Own domain A<br/>direct to API Gateway"]
        LB["Own domain B<br/>via Cloudflare"]
        LC["Generated execute-api<br/>address (last resort)"]
    end

    subgraph AWS["AWS ap-east-1"]
        HTTP["API Gateway<br/>HTTP API<br/>10 req/s throttle"]
        WS["API Gateway<br/>WebSocket API<br/>10 msg/s throttle"]
        API["Lambda api<br/>Go, arm64, 512 MB"]
        WSF["Lambda ws<br/>Go, arm64, 256 MB"]
        JOBS["Lambda jobs<br/>no public address"]
        SCHED["EventBridge Scheduler<br/>every 5 min"]
        MAIN[("DynamoDB main<br/>20 RCU / 18 WCU")]
        EPH[("DynamoDB ephemeral<br/>3+2 RCU / 5+2 WCU<br/>TTL on everything")]
        S3[("S3 files<br/>private, encrypted,<br/>33-day expiry")]
        SSM["SSM Parameter Store<br/>SecureString secrets"]
        CW["CloudWatch<br/>7-day logs, 6 alarms"]
    end

    P --> LA & LB & LC
    LA & LB & LC --> HTTP & WS
    HTTP --> API
    WS --> WSF
    SCHED --> JOBS
    API & WSF & JOBS --> MAIN & EPH
    API & JOBS --> S3
    P -. "ciphertext only,<br/>2-minute signed URL" .-> S3
    API & WSF -. "push frames" .-> WS
    API & WSF & JOBS -. "read at start" .-> SSM
    JOBS -. "read-only metrics" .-> CW
```

Voice-call audio flows browser to browser over WebRTC, in calls of up to four people (a mesh, one connection per pair), and AWS only relays the small signalling frames. A pair with no direct path sends its audio through the WebSocket API and Lambda instead, on a separately capped route.

## The documents

| | Topic | What it covers |
|---|---|---|
| 1 | [Architecture](docs/1-architecture.md) | Components, why three Lambdas, data model, the request path, the unit of work |
| 2 | [Security](docs/2-security.md) | Threat model, end-to-end encryption, OPAQUE, proof of work, sessions, least-privilege IAM, the operator path |
| 3 | [Cost ceiling and capacity](docs/3-cost-and-capacity.md) | The 250 USD rule, the worst-case table, the free-tier capacity budget, read and write cost engineering |
| 4 | [Data integrity](docs/4-integrity.md) | Transactions, idempotent resends, optimistic concurrency, queues, counters, retention and crypto-erase |
| 5 | [Availability](docs/5-availability.md) | Lanes, page copies, the signed address list, failover in the client, degradation under throttling |
| 6 | [Operations](docs/6-operations.md) | Usage figures, the AWS usage page, scheduled jobs, alarms, logs, deployment |

## Numbers at a glance

| | |
|---|---|
| Compute | 3 Lambda functions, Go on `arm64` (Graviton), one code base |
| Database | 2 DynamoDB tables + 1 index, **provisioned** 25 RCU + 25 WCU in total (the free tier) |
| Throttles | HTTP API 10 req/s (burst 10), WebSocket API 10 msg/s (burst 10), its call-audio route 10 msg/s (burst 20) |
| Message | ≤ 1024 characters; ≤ 30,000 per person per month |
| Files | voice and images ≤ 512 KiB, sent files (also when saved with favourites) ≤ 2 MB, per-person monthly byte quota, 30-day retention |
| Groups | ≤ 32 members, invisible to non-members |
| Logs | 7 days, no bodies, no tokens |
| Tests | 203 Go unit test functions, a black-box contract suite run against both an in-memory simulator and the Go server (including against real DynamoDB), and 20 infrastructure guard tests over the Terraform |

## Design principles

1. **A cap is physical only if the request is refused before the money is spent.** Budgets lag by hours and only warn.
2. **A database charges for what it reads, not for what it returns.** Every limit reaches the store, and cost is measured per route.
3. **The server stores ciphertext and metadata, nothing else.** It is trusted to route, never to read.
4. **One request, one commit.** Either everything a request changes lands, or nothing does.
5. **Push is best effort, pull is the truth.** A missed push costs latency, never data.
6. **Deleting is a feature.** No backups, short retention, keys that are destroyed on schedule.
