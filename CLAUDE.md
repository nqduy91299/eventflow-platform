# EventFlow

Reliable webhook delivery platform. Read `docs/PROJECT_SPEC.md` before working on any feature, and the ADRs in `docs/decisions/` before touching an area they cover.

The owner is building this to learn backend engineering and must be able to explain every line. Clear, small steps matter more than speed.

## How to work on a task

1. Read the GitHub issue (`gh issue view N`), the spec sections it relates to, and `docs/DECISIONS.md`.
2. Work on a branch named `N-short-name`, never directly on `develop`.
3. **Before writing code, give a short plan and wait for approval.** Cover the approach, the files to change, what can fail (crash, concurrent requests, timeout), and the tests that will prove it works.
4. Implement in small parts. After each part, stop and explain what it does and why.
5. Run the tests and show the real output. Never say something works without running it.
6. Open a pull request with `Closes #N` in the description.

Stay inside the issue. If something else needs fixing, suggest a new issue.

## Planning and creating issues

Never plan from memory or from an earlier chat. The repo is the source of truth.

1. Read `docs/DECISIONS.md`, `docs/ROADMAP.md` and the spec, then list all open and closed issues.
2. Compare the plan with what was really built. If they differ, tell the owner before creating anything.
3. Create issues only for the next one or two weeks, following the roadmap steps. Do not create one that already exists.
4. Show the list to the owner and wait for approval.
5. Match the style of issues #1–#14: a short reason, **Estimate** (1–3 hours), a **Done when** checklist, **Do after** with issue numbers, and a link to the spec. Set the label and a milestone named `Week N: topic`.
6. Update `docs/ROADMAP.md` with the new issue numbers and mark that week as planned.

A decision changes only when the owner says so. Record it in `docs/DECISIONS.md` on the same day, and update the spec and roadmap if they are affected. If two documents disagree, stop and ask.

## Decisions belong to the owner

- Do not write ADRs. Ask questions and point out weak arguments instead.
- If the spec is unclear, or a better option exists, say so and ask. Do not silently choose.
- If code has to differ from the spec, update the spec in the same pull request, after approval.
- Ask before adding a dependency, and say what it replaces.
- For the queue, transactions, idempotency and tenant isolation, let the owner try first if they want to, then review.

## Rules the code must follow

- PostgreSQL is the queue. Do not add Redis, BullMQ or an outbox.
- Save an event and its deliveries in one transaction.
- Never hold a database transaction open during an HTTP request.
- Claim deliveries with `FOR UPDATE SKIP LOCKED`. Save a result only if `lease_token` still matches.
- Prisma is for CRUD. Queue queries are hand-written, parameterized SQL in `packages/db`.
- Filter every tenant query by `organization_id`, taken from the API key and never from the request.
- Promise at-least-once delivery only. Never describe it as exactly-once.
- Never log or commit API keys, signing secrets or `.env` files.
- Strict TypeScript, no `any`. Validate external input at the boundary.

## Tests

- Queue, transaction and isolation tests run against a real PostgreSQL database, not mocks.
- The failure scenarios F1–F10 in the spec each need a test. Put the number in the test name.
- Never skip or weaken a test to make it pass.

## Commands

None yet. Add install, dev, test, lint and migration commands here when issues #4, #5 and #7 are done.
