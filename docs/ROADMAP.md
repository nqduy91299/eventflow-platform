# Roadmap

From an empty repo to an online demo in 10 weeks. Each step takes 15 to 90 minutes.

**Weeks 1–2 are planned** and have GitHub Issues. **Weeks 3–10 are proposed:** no issues yet, and steps may change as earlier weeks teach us something. Progress is tracked in the issues, not here.

| Week | Dates | Result | Status |
|---|---|---|---|
| 1 | 22–28 Dec | API, worker and database start locally from a fresh clone | Planned |
| 2 | 29 Dec – 4 Jan | One `order.paid` event reaches all three receivers | Planned |
| 3 | 5–11 Jan | A worker is killed while sending and the work still finishes | Proposed |
| 4 | 12–18 Jan | The warehouse goes down, comes back, and gets its order | Proposed |
| 5 | 19–25 Jan | F1–F10 all have tests, and the system is safe to put online | Proposed |
| 6 | 26 Jan – 1 Feb | Every attempt is visible in the dashboard, with replay | Proposed |
| 7 | 2–5 Feb | A public HTTPS link | Proposed |
| – | 6–14 Feb | Tet break | – |
| 8 | 15–22 Feb | Automatic deployment, backups, an honest benchmark, and time to catch up | Proposed |
| 9–10 | 23 Feb – 8 Mar | README and demo video. No new features | Proposed |

**If late:** cut dashboard polish first, then shrink the benchmark to a single measurement. Never cut F1–F10.

Nothing is reachable from the internet before week 7, because API keys and SSRF protection arrive in weeks 3 and 5.

## Week 1: foundation

- **#1 Spec:** 1.1 read sections 1–3 · 1.2 read section 6 and redraw the lifecycle · 1.3 answer section 11 and merge
- **#2 Queue ADR:** 1.4 try `FOR UPDATE` and `SKIP LOCKED` in two `psql` windows · 1.5 write context and options · 1.6 write decision and consequences, then have it challenged
- **#3 Data model:** 1.7 columns and Mermaid ERD · 1.8 reason for each constraint and index
- **#4 Monorepo:** 1.9 pnpm workspace and strict TypeScript · 1.10 `apps/api` with `GET /health` · 1.11 `apps/worker`, `packages/db`, `packages/contracts` · 1.12 ESLint and Prettier
- **#5 Local database:** 1.13 Docker Compose · 1.14 `.env.example` and README
- **#6 CI:** 1.15 lint, type check, test, build · 1.16 PostgreSQL in CI, protect `develop`

## Week 2: thin end-to-end flow

- **#7 Schema:** 2.1 Prisma, `organizations`, `endpoints` · 2.2 `events`, `deliveries`, `delivery_attempts` · 2.3 hand-written constraints, run in CI
- **#8 Seed:** 2.4 demo shop and three endpoints, safe to run twice
- **#9 Receivers:** 2.5 three routes returning `200` · 2.6 store and read back received events
- **#10 Ingest:** 2.7 validation, `400` and `413` · 2.8 event and deliveries in one transaction · 2.9 test F2
- **#11 Claim:** 2.10 write the query in `psql` · 2.11 move it to `packages/db` with a lease · 2.12 test F3
- **#12 Send:** 2.13 polling loop · 2.14 HTTP with timeout, no redirects · 2.15 record the attempt if the lease still matches · 2.16 graceful shutdown
- **#13 Read:** 2.17 `GET /v1/events/:id`
- **#14 End to end:** 2.18 one event reaches three receivers · 2.19 run it in CI

## Week 3: duplicates and crashes (proposed)

- **API keys:** 3.1 `api_keys` table, store only the hash · 3.2 guard that finds the organization · 3.3 remove the fixed organization, `401` for revoked keys
- **Endpoint management:** 3.4 `POST` · 3.5 `GET` and `PATCH`, filtered by organization · 3.6 disabling holds waiting deliveries
- **Idempotency:** 3.7 key, body fingerprint, unique constraint · 3.8 same body returns the old event, different body returns `422` · 3.9 test F1
- **Crash recovery:** 3.10 reclaim expired leases · 3.11 no attempts left goes to dead-letter · 3.12 test F4 · 3.13 test F5 · 3.14 test F6
- **ADR-0002:** 3.15 why at-least-once

## Week 4: retry (proposed)

- **Retry policy:** 4.1 classify results · 4.2 waiting times with jitter · 4.3 reschedule · 4.4 `Retry-After` with a limit · 4.5 dead-letter after 6 attempts · 4.6 controllable clock for tests
- **Failing receivers:** 4.7 switches for down, slow and error · 4.8 receivers ignore a repeated `event_id` · 4.9 test F7 · 4.10 test F8, first half
- **Replay:** 4.11 replay API · 4.12 decide what a second replay does, then test it · 4.13 test F8, second half
- **Review:** 4.14 run the failure demo by hand · 4.15 explain the worker without looking at the code

## Week 5: security (proposed)

- **Signatures:** 5.1 encrypt signing secrets · 5.2 generate a secret per endpoint · 5.3 HMAC headers · 5.4 receivers verify and reject old timestamps
- **SSRF:** 5.5 attack our own system first · 5.6 detect private IPv4 and IPv6 addresses · 5.7 connect to the exact IP that was checked · 5.8 response size limit, explicit exception for local receivers · 5.9 test F9
- **Tenant isolation:** 5.10 second organization in the test helpers · 5.11 test F10 on every route · 5.12 the database rejects cross-organization deliveries
- **Review:** 5.13 search the logs for secrets · 5.14 ADR-0003: SSRF protection

## Week 6: dashboard (proposed)

- **Read API:** 6.1 `GET /v1/events` with cursor pagination
- **App and sign-in:** 6.2 `apps/web` with shared types · 6.3 API key in an `httpOnly` cookie, and a "View demo" button without sign-in · 6.4 the Next.js server calls the API
- **Screens:** 6.5 event list · 6.6 pagination, loading, empty and error states · 6.7 delivery timeline · 6.8 replay button
- **Try it:** 6.9 if there is time, a demo page with a "customer pays" button and a switch for the warehouse · 6.10 watch one person use it

## Week 7: deployment (proposed)

- **Before this week:** create the Oracle Cloud account and VM early, because free capacity can take days to find
- **Package:** 7.1 Dockerfiles · 7.2 run everything with Docker Compose locally
- **Server:** 7.3 SSH, Docker, firewall · 7.4 Caddy and HTTPS · 7.5 first release, migration and seed · 7.6 check that the database and receivers are not public

Week 7 has only 4 days, so steps 7.7–7.9 are done in week 8. The demo holds only test data until then.

## Week 8: operations, benchmark and catch-up (proposed)

- **Operate:** 7.7 deploy on merge · 7.8 nightly backup and one real restore · 7.9 rollback guide
- **Benchmark:** 8.1 run F1–F10 and finish what is missing first · 8.2 choose one question, record hardware and data · 8.3 k6 script · 8.4 compare 1, 2 and 4 workers · 8.5 `EXPLAIN ANALYZE` on the claim query · 8.6 `docs/benchmark.md` with its limits
- **If there is time:** 8.7 Google sign-in (OAuth 2.0)

## Weeks 9–10: explain it (proposed)

- 9.1 rewrite the README · 9.2 someone else follows it from a fresh clone · 9.3 video script · 9.4 trial recording · 9.5 final 5–8 minute video

## Optional, only when everything above is on time

In this order: bulk replay, per-endpoint concurrency limit, circuit breaker, tracing.
