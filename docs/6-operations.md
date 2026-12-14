# 6. Operations

[← Availability](5-availability.md) · [Overview](../README.md)

The operator should never need the AWS console for day-to-day questions. What it costs, what is failing and who is causing it are answered by the app's own management pages and one log query.

## What the operator sees

```mermaid
flowchart LR
    subgraph Live["Every function instance"]
        EV["Errors by code and route,<br/>messages, file bytes, connects,<br/>read and write units per route"]
    end
    subgraph DB["main table, 40-day TTL"]
        ST["STAT#day: counters (ADD)"]
        SQ["STATQ#day: units per route"]
        SR["STATR#day: recent refusals<br/>per instance, 8 kinds"]
        SP["STATP: paths no route answered<br/>one item under 4 KB"]
        AW["AWSSTAT: one snapshot<br/>of AWS usage"]
    end
    subgraph Pages["Management pages"]
        S1["Status: 7 days of counters,<br/>refusals by route,<br/>readCost, writeCost"]
        S2["AWS usage: last 24 h"]
        S3["Jobs: last run, failures,<br/>run by hand"]
        S4["Audit log"]
    end
    EV -->|"token-bucket flush"| ST & SQ & SR
    EV -->|"merge, 1 a minute per instance,<br/>200 a day in all"| SP
    J["jobs function<br/>(read-only metrics role)"] -->|"daily or on request"| AW
    ST & SQ & SR & SP --> S1
    AW --> S2
```

### Usage figures

- Kept in the database, summed across all function instances, for the last 7 UTC days.
- **They cannot be grown by an attacker.** Routes are recorded as registered patterns (`/vault/:id`), never raw paths. An unmatched path is recorded as "(no route)". An instance counts at most 60 kinds of refusal and puts the rest under "other". The recent-refusals list holds each kind once, with a count, so a flood of the same refusal is one line.
- **The paths a scanner asks for** (the ones no route answered) are kept in a separate list, because the counters above deliberately never hold a path. It is one item in the `main` table with a list of strings, oldest first, cut to under 4 KB, so a write is 4 write units and a read 0.5 read units (DynamoDB charges the whole item, so the size is the cost). Each path is the path only (no query string), at most 128 bytes, shown as plain text; a new one pushes the oldest out and a repeat is ignored. Writes are bounded three ways: an instance queues at most 16 and writes at most once a minute after merging into what is stored (nothing new, no write); the item counts its own writes and allows 200 a day in all; and the write is conditional on the version read, so two instances cannot overwrite each other. Worst case 800 write units a day whatever is sent, on capacity that is already provisioned. The item expires 7 days after its last write.
- **`readCost` and `writeCost`** list the DynamoDB units each route used. This is the first place to look before tuning anything (see [Cost](3-cost-and-capacity.md)).
- Normal operation (`stepup_required`, `conflict`) is not counted.

### The AWS usage page

```mermaid
sequenceDiagram
    participant A as Administrator
    participant API as Lambda api
    participant D as main table
    participant J as Lambda jobs (5-min sweep)
    participant CW as CloudWatch + DescribeTable

    A->>API: POST /admin/aws/refresh
    API->>D: Record the request time (no AWS call)
    API-->>A: refreshing
    J->>D: Probe: snapshot due or requested?
    J->>CW: 2 GetMetricData calls (~28 metrics) + DescribeTable per table
    J->>D: Replace the one snapshot
    J-->>A: push notice "aws"
    A->>API: GET /admin/aws (reads the item)
```

- Per function: invocations, errors, throttles, average and longest duration. Per table: read and write units used, the busiest 5 minutes per second, throttles, provisioned capacity, items and size, with the total provisioned across tables and indexes (what the free tier counts). Per API: requests, messages, connections. The bucket's size and object count.
- **The public functions read nothing from AWS.** Only `jobs` holds the read-only metrics permission. Requesting a refresh only writes a timestamp.
- One snapshot, replaced each time, no history. A collection costs under a cent a month.
- The page never polls: when the collector finishes, it pushes a notice and the page reads once.

### Finding the source of an error

Errors keep nothing about their caller in the database (so they cannot be used to spend write capacity). The HTTP API access log keeps method, path (no query string), caller address and user agent for every call, for 7 days. One query finds a scanner:

```
filter status like /^4/ or status like /^5/
| stats count(*) as n by ip, status, path
| sort n desc
| limit 30
```

A scanner shows up as paths no route of the page calls, no `Origin`, one address. A query over a week of this log costs a fraction of a cent.

## Alarms

Six CloudWatch alarms (the free tier allows ten): errors and throttles for each of the three functions, sent by email through SNS. A monthly AWS Budget sends early-warning email. Both are warnings; the caps themselves are structural (see [Cost](3-cost-and-capacity.md)).

## Scheduled jobs

| Job | When | What |
|---|---|---|
| `sweep` | every 5 minutes | close sockets of ended sessions, finish account deletions, work the file, favourite and group-notice queues, run data migrations, collect the AWS snapshot when due, start daily jobs that are due |
| `retention` | daily | expired invites, destroy epoch constants past 37 days, clean transient data, remove favourite uploads nobody claimed within a day, recount the audit log |
| `deletions` | daily | finish interrupted account deletions |
| `files` | daily | remove orphaned favourite objects older than two days, recount every person's favourites and correct drift (logged) |

Daily jobs run when they are 24 hours past their last run, so running one by hand moves its time of day. After 10 consecutive failures a job waits for a manual run.

## Deployment

```mermaid
flowchart LR
    DEV["Push to main"] --> GA["GitHub Actions"]
    GA --> T["Go unit tests,<br/>contract suite against the Go server<br/>(OPAQUE and development login)"]
    T --> B["Build 3 arm64 zips<br/>(one Go code base)"]
    B --> OIDC["Assume deploy role via OIDC<br/>(main branch only, no stored keys)"]
    OIDC --> UP["Update the 3 function codes"]
    TF["terraform plan, read, apply<br/>(by the operator)"] --> INFRA["Tables, roles, APIs,<br/>domains, schedule, alarms"]
```

- **Code and infrastructure deploy separately.** Code ships automatically on `main`. Infrastructure changes go through `terraform plan`, which is read before every `apply`.
- **Secrets are written once** with the CLI (`aws ssm put-parameter --type SecureString`), before any Terraform that refers to them.
- **Data changes need no downtime.** Stored items have no schema; a missing field reads as its zero value. What a zero value cannot express is done by a numbered migration that the sweep runs a few accounts at a time, within the table's small write capacity. An operator command finishes it at once.
- **Protocol changes** update the wire specification and a changelog for the front end in the same commit.

## The operator's toolbox

A small script sends operator events to the `jobs` function (see [Security](2-security.md)): make an administrator invite, list or revoke them, list administrators, change a title, delete an account (two-step, with a typed confirmation), let a locked account sign in again, wipe everything (with a typed confirmation), run a migration to the end. Unlocking and wiping are also Terraform actions, which run only when named. Everything else is in the app's management pages, behind permissions and the management lock.
