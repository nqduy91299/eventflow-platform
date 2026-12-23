# EventFlow: project specification

**Status:** draft, waiting for review. Section 11 lists the questions that are still open.

## 1. Problem

When a customer pays for order #123, a shop must tell its warehouse, accounting and email systems. It usually does this with HTTP calls (webhooks), and those calls fail:

- The warehouse is down, so the order is never packed.
- Accounting is slow, the shop times out and sends again, and revenue is recorded twice.
- Nobody can see what was sent, when, or what the other side answered.

EventFlow sits in the middle. The shop sends an event once. EventFlow stores it, delivers it to every subscribed endpoint, retries failures, and shows the full history.

EventFlow also sends again after a timeout, so it does not remove duplicates by itself. It gives every event a stable `event_id`, which lets accounting recognize the second copy and ignore it.

**User:** a developer whose product needs to send webhooks to other systems.

## 2. Guarantees

| EventFlow promises | EventFlow does not promise |
|---|---|
| An event answered with `202` is stored, with one delivery for each enabled endpoint subscribed to its type at that moment | Exactly-once delivery |
| Each delivery is attempted until it succeeds, fails permanently (section 6) or reaches the retry limit. It waits while its endpoint is disabled | Delivery in order |
| The same `Idempotency-Key` never creates a second event | Success when an endpoint stays broken past the retry limit |
| One organization can never read or change another's data | |

**Why duplicates can happen:** a worker can send a request, then crash before it saves the result. The next worker cannot know whether the receiver got it, so it sends again. Receivers must ignore an `event_id` they have already handled.

**Why there is no ordering:** one failing event would block every event behind it. Each event carries `created_at`, so a receiver can detect stale data.

## 3. Scope

**Must have**
- API keys (stored as hashes), endpoint management, event ingestion with idempotency
- Worker with leases and crash recovery
- Retry with backoff, dead-letter, manual replay
- HMAC signatures, SSRF protection, tenant isolation tests
- Fake receivers that can be switched to "down" or "slow"
- Minimal dashboard: event list, delivery timeline, replay button
- One benchmark, one demo video

**If there is time:** bulk replay, per-endpoint concurrency limit, circuit breaker, tracing.

**Later:** realtime updates, rate limiting, detailed roles, a full browser test suite.

**Not planned:** microservices, Kafka, Kubernetes, multi-region, billing, mobile.

## 4. Architecture

A modular monolith in one pnpm monorepo, with one PostgreSQL database.

```
Shop ──POST /v1/events──> api ──> PostgreSQL <──claim── worker ──> Warehouse
                           ^                                  ├──> Accounting
Dashboard (web) ───────────┘                                  └──> Email
```

| Path | Role |
|---|---|
| `apps/api` | NestJS. Accepts events, manages endpoints, serves the dashboard |
| `apps/worker` | Claims deliveries, sends them, records results |
| `apps/web` | Next.js dashboard |
| `apps/receiver` | Fake warehouse, accounting and email systems |
| `packages/db` | Schema, migrations, queue SQL |
| `packages/contracts` | Request and response types shared by `api` and `web` |

**PostgreSQL is the queue.** The event and its deliveries are saved in one transaction, so there is no gap where an event exists but its work was never queued. There is no Redis, BullMQ or outbox. The trade-off is that locking, retry and recovery are our own code. Prisma handles CRUD, and the queue uses hand-written SQL. The reasoning belongs in ADR-0001.

## 5. Data model

| Table | Key columns | Rules |
|---|---|---|
| `organizations` | `id`, `name` | |
| `api_keys` | `organization_id`, `key_hash`, `prefix`, `revoked_at` | The key is shown once and only its hash is stored. Keys are created and revoked with a script, not through the API |
| `endpoints` | `organization_id`, `url`, `event_types[]`, `secret_encrypted`, `enabled` | |
| `events` | `organization_id`, `type`, `payload`, `idempotency_key`, `request_hash`, `created_at` | `idempotency_key` is required. Unique `(organization_id, idempotency_key)` |
| `deliveries` | `organization_id`, `event_id`, `endpoint_id`, `status`, `attempt_count`, `next_attempt_at`, `lease_token`, `lease_expires_at`, `replay_of` | Unique `(event_id, endpoint_id)` where `replay_of` is null |
| `delivery_attempts` | `delivery_id`, `attempt_number`, `response_status`, `error_code`, `started_at`, `finished_at` | Created at claim time. Never changed once finished. Unique `(delivery_id, attempt_number)` |

Foreign keys from `deliveries` include `organization_id`, so the database itself rejects a delivery that links two organizations.

## 6. Delivery lifecycle

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> processing: claim
    processing --> succeeded: 2xx
    processing --> pending: failed, attempts left
    processing --> processing: lease expired, claimed again
    processing --> dead_letter: permanent error or no attempts left
```

1. **Claim.** The worker picks due rows with `FOR UPDATE SKIP LOCKED`, sets `processing`, writes a new `lease_token` and `lease_expires_at`, adds 1 to `attempt_count`, and creates the `delivery_attempts` row with no result yet. This transaction ends before any HTTP call.
2. **Send.** One signed request, with a 10-second timeout. The lease is 60 seconds, so it outlives the request. A worker claims only as many rows as it can send immediately.
3. **Record.** The delivery and its attempt are updated together, only if `lease_token` still matches. A slow worker that lost its lease cannot overwrite the new owner's result.
4. **Recover.** The claim query also picks `processing` rows whose lease has expired. They do not go back to `pending` first. The same transaction closes the unfinished attempt with the error `worker_lost`, so a crash is visible in the history. If no attempts are left, the row goes to `dead_letter` instead.

The attempt is counted at claim time, so a delivery that keeps crashing the worker still reaches the limit.

**Retry policy**

| Result | Action |
|---|---|
| `2xx` | Success |
| `410 Gone`, or an address blocked by SSRF protection | Dead-letter at once |
| Everything else: other statuses, timeout, DNS or connection error | Retry |

If the response has `Retry-After`, the next attempt waits for whichever is longer, that value or the normal wait, but never more than 8 hours.

There are 6 attempts in total. The waits are 1 minute, 5 minutes, 30 minutes, 2 hours and 8 hours, each with random jitter so failed deliveries do not all return together.

**Replay** creates a new delivery linked by `replay_of`. The old history stays, and `event_id` does not change.

**Disabled endpoints** get no new deliveries. Deliveries already waiting are held until the endpoint is enabled again.

## 7. API

### Requests to EventFlow

All routes use `Authorization: Bearer <api key>`. The organization always comes from the key, never from the request.

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/v1/events` | Accept an event |
| `GET` | `/v1/events` | List events, newest first, with cursor pagination |
| `GET` | `/v1/events/:id` | Event with its deliveries and attempts |
| `POST` | `/v1/deliveries/:id/replay` | Replay a dead-lettered delivery |
| `POST` `GET` | `/v1/endpoints` | Create and list endpoints |
| `GET` `PATCH` | `/v1/endpoints/:id` | Read and change one endpoint |

```http
POST /v1/events
Idempotency-Key: order-123-paid

{ "type": "order.paid", "data": { "orderId": 123, "amount": 500000 } }
```

| Case | Response |
|---|---|
| New event | `202` with the event id and the number of deliveries, which can be 0 |
| Same key, same body | `202` with the original event id |
| Same key, different body | `422` |
| Invalid body, or no `Idempotency-Key` | `400` |
| Body over 256 KB | `413` |
| Missing, unknown or revoked API key | `401` |
| Another organization's resource, by id | `404`, so its existence is not revealed |
| List routes | `200` with only the caller's own data |

### Webhooks sent by EventFlow

```http
POST https://warehouse.example/webhooks
Content-Type: application/json
webhook-id: <event_id>
webhook-timestamp: 1798002002
webhook-signature: v1,<base64>

{
  "id": "<event_id>",
  "type": "order.paid",
  "created_at": "2026-12-23T05:00:00Z",
  "data": { "orderId": 123, "amount": 500000 }
}
```

The body is the same on every attempt. Any `2xx` answer means the receiver has accepted the event. Headers and signature follow [Standard Webhooks](https://github.com/standard-webhooks/standard-webhooks/blob/main/spec/standard-webhooks.md). The signature arrives in week 5.

## 8. Security

- **Signatures.** Each request has `webhook-id` (the `event_id`), `webhook-timestamp` and `webhook-signature`. The signature is HMAC-SHA256 over `id.timestamp.body`. The timestamp is the time of this attempt, not of the event, and every attempt is signed again. Otherwise a retry 8 hours later would look too old. Receivers should reject old timestamps.
- **Secrets.** API keys are hashed. Signing secrets are encrypted, because the worker needs the original value to sign.
- **SSRF.** Users choose the URLs we call, so an attacker could point us at internal services. The worker resolves the hostname, rejects private, loopback, link-local and cloud metadata addresses (IPv4 and IPv6), and connects to the exact IP it checked. It does not follow redirects, and it limits response size and time. Only the local fake receivers are exempt, by explicit configuration.
- **Tenant isolation.** Every query is filtered by organization, and tests try to cross the boundary on every route.

## 9. Failure scenarios that need a test

| # | Scenario | Expected result |
|---|---|---|
| F1 | Two requests with the same key arrive together | One event, same id in both responses |
| F2 | The API crashes in the middle of saving | Event and deliveries are both saved, or neither is |
| F3 | Two workers claim at the same time | No delivery is claimed twice |
| F4 | A worker is killed after claiming | Another worker finishes the job after the lease expires, and the history shows the lost attempt |
| F5 | A worker is killed after sending, before saving | The receiver gets a duplicate with the same `event_id` |
| F6 | A slow worker reports after losing its lease | Its result is rejected |
| F7 | A receiver is down, then comes back | Delivered on a later attempt |
| F8 | A receiver never recovers | `dead_letter` after 6 attempts, then replay works |
| F9 | An endpoint URL resolves to a private IP | No connection is made, and the delivery goes to `dead_letter` |
| F10 | Organization A requests B's data | `404` on every route with an id. List routes never include B's data |

These tests use a real PostgreSQL database, not mocks.

## 10. Definition of done

The weekly plan is in [ROADMAP.md](ROADMAP.md).

**Done means:** F1–F10 pass in CI, the demo is online, the benchmark states its hardware and workload, and the video shows a receiver failing and recovering.

## 11. Open questions

Each has a recommended answer, already used in this spec.

1. **How do people sign in to the dashboard?** Recommended: paste an API key, kept in an `httpOnly` cookie, with organizations created by a seed script. User accounts would cost about a week.
2. **Should other `4xx` responses be retried?** Recommended: yes. A receiver can return `404` for a minute while it is deploying, and giving up at once would send every event from that minute to dead-letter. The cost is up to 5 useless requests when the error is permanent.
3. **Are 6 attempts over about 10.6 hours right?** Recommended: yes, kept as configuration. The cost: after a longer outage every delivery is in dead-letter and must be replayed one by one, so bulk replay is the first optional feature to add.
4. **How long is data kept?** Recommended: forever for now. Deleting an event also frees its idempotency key, so the two must be decided together.
