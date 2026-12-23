# Decisions

What has been decided, what is still open, and what was rejected. This file exists so that later work, by a person or an AI assistant, does not contradict or reopen earlier choices by accident.

**Rules**
- Only the owner changes a decision. Anyone else proposes a change and waits.
- Do not edit the meaning of an old entry. Mark it `Replaced by D-nn` and add a new one.
- An ADR holds the full reasoning. This file is the short index.

**Status**
- **Confirmed:** the owner agreed to it.
- **Default:** proposed and used for now, not yet confirmed. Reviewing the spec (#1) settles these.

## Confirmed

| ID | Decision | Why | Date |
|---|---|---|---|
| D-01 | Build a webhook delivery platform | The hard parts are real: crashes, retries, duplicates, security. Failures can be shown live | 2026-12-22 |
| D-02 | Modular monolith with separate `api`, `worker` and `web` processes | One person, one database. Microservices would add work without solving a problem we have | 2026-12-23 |
| D-03 | One pnpm monorepo, `eventflow-platform`, public | A schema or type change reaches every app in one pull request | 2026-12-23 |
| D-04 | TypeScript, NestJS, Next.js, PostgreSQL | One language everywhere | 2026-12-23 |
| D-05 | PostgreSQL is the queue (`FOR UPDATE SKIP LOCKED` plus a lease) | The event and its deliveries are saved in one transaction, so no work is lost between two systems. Full reasoning goes in ADR-0001 (#2) | 2026-12-23 |
| D-06 | Prisma for CRUD, hand-written SQL for the queue | Prisma cannot express the claim query | 2026-12-23 |
| D-07 | At-least-once delivery. Receivers ignore repeated `event_id`s | A worker can crash after sending and before saving, so exactly-once cannot be promised | 2026-12-23 |
| D-08 | No ordering guarantee | One failing event would block all events behind it | 2026-12-23 |
| D-09 | Idempotency key on ingest, backoff retry, dead-letter, replay | The core of reliable delivery | 2026-12-23 |
| D-10 | HMAC signatures, SSRF protection, tenant isolation | Required before the system is public | 2026-12-23 |
| D-11 | Develop locally with Docker Compose. Host on one Oracle Cloud VM with Caddy, first deployment in week 7. A paid VPS is the fallback | Free, and one server is enough. Oracle may have no free capacity | 2026-12-23 |
| D-12 | Specs and ADRs are Markdown in this repo | They change together with the code | 2026-12-23 |
| D-13 | Tasks are GitHub Issues on a GitHub Projects board | Anyone can view it, and a merged pull request closes its issue | 2026-12-23 |
| D-14 | Code one issue at a time with an AI assistant that plans first. The owner decides and writes the ADRs | The owner must be able to explain all of it | 2026-12-23 |

## Defaults, not yet confirmed

| ID | Default | Where |
|---|---|---|
| D-15 | Order of the weeks: a thin end-to-end flow in week 2, then make it stronger | [ROADMAP](ROADMAP.md) |
| D-16 | 6 attempts, waiting 1 min, 5 min, 30 min, 2 h, 8 h with jitter | Spec 6, question 3 |
| D-17 | Retry everything that is not `2xx`, except `410` and addresses blocked by SSRF protection, which go to dead-letter at once | Spec 6, question 2 |
| D-18 | 10-second request timeout, 60-second lease, attempt counted at claim time | Spec 6 |
| D-19 | Replay creates a new delivery and keeps the same `event_id` | Spec 6 |
| D-20 | A disabled endpoint holds its waiting deliveries until it is enabled again | Spec 6 |
| D-21 | Same key with a different body returns `422`. Another organization's data returns `404`. Body limit is 256 KB | Spec 7 |
| D-22 | Dashboard sign-in by pasting an API key. Organizations come from a seed script | Spec question 1 |
| D-23 | Data is kept forever for now | Spec question 4 |
| D-24 | The webhook body has `id`, `type`, `created_at` and `data`, and follows Standard Webhooks headers | Spec 7 |
| D-25 | The attempt row is created at claim time. After a crash, the next claim closes it as `worker_lost` | Spec 5, 6 |
| D-26 | `Idempotency-Key` is required. Without it the answer is `400` | Spec 5, 7 |
| D-27 | An event with no matching endpoint is accepted with 0 deliveries | Spec 2, 7 |
| D-28 | An expired lease is claimed directly, without going back to `pending` | Spec 6 |
| D-29 | `Retry-After` is respected up to 8 hours | Spec 6 |
| D-30 | API keys are created and revoked with a script. There are no key routes | Spec 5 |

## Open

| Question | Decide by |
|---|---|
| The 4 questions in spec section 11 (D-16, D-17, D-22, D-23) | Spec review, #1 |
| What happens when replay is pressed twice? | Week 4, step 4.12 |

## Rejected

| Option | Why not | Reconsider if |
|---|---|---|
| Redis with BullMQ | Two systems to keep in step, which then needs an outbox. It also hides the locking and retry logic | PostgreSQL becomes a measured bottleneck |
| Transactional outbox | Not needed while the queue is in the same database | The queue moves out of PostgreSQL |
| Microservices, Kafka, Kubernetes, Terraform | Nothing here needs them | Several teams or servers |
| Exactly-once delivery | Not possible over HTTP when a process can crash | Never |
| Jira | The free plan has no public view, and it is separate from the code | Working in a team that uses it |
| Notion or Confluence for the spec | A second copy goes out of date | Never for specs |
| Automatic release every night at 22:00 | Too much process for one person | After the first deployment |
| Turborepo or Nx | pnpm workspaces are enough | Builds become slow |
