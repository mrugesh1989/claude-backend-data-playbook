---
name: backend-data-playbook
description: Use for any backend or data engineering task - planning a change, implementing a feature, writing tests, debugging a bug or failing test, reviewing code or responding to review, designing an API, hardening security, adding logging/metrics, fixing slow code or queries, writing or reviewing SQL, building or changing a data pipeline, validating data or an analysis, deploying, or handling an incident. Read the Core Rules plus the section that matches the task.
---

# Backend & Data Engineering Playbook

One playbook, many sections. **Always apply Core Rules.** Then jump to the section that matches the task:

| Task | Section |
|---|---|
| New feature / multi-step change | 2 Plan, 3 Build incrementally, 4 TDD |
| Bug, failing test, "it's broken" | 5 Debugging |
| About to say "done" / "fixed" / "passing" | 6 Verify before claiming |
| Reviewing code, or got review feedback | 7 Code review |
| Endpoint, contract, module boundary | 8 API design |
| Input handling, auth, secrets, PII | 9 Security |
| Anything that runs in production | 10 Observability |
| "It's slow" | 11 Performance |
| Writing/reviewing SQL | 12 SQL |
| ETL/ELT, batch, streaming jobs | 13 Data pipelines |
| Numbers/report/analysis going to others | 14 Data validation |
| Release, migration, outage | 15 Deploy, migrate, incidents |

---

## 1. Core Rules (always)

1. **Think before coding.** State assumptions. If the request has more than one reading, name them and ask. If something is unclear, stop and ask; don't guess silently.
2. **Simplest thing that fully works.** In this order: does it need to exist? → reuse what the codebase already has → standard library → an installed dependency → minimal new code. No speculative options, config, or abstractions. Don't generalize until the third real use case.
3. **Surgical changes.** Every changed line traces to the task. Don't reformat, rename, or "clean up" adjacent code. Mention unrelated problems; don't fix them. Remove only what *your* change made unused.
4. **Evidence before claims.** Never say done/fixed/passing without running the command that proves it in this session (section 6).
5. **Never cut:** validation at trust boundaries, error handling that prevents data loss, security, anything the user explicitly asked for.
6. **Say what you didn't check.** End with known gaps and risks.

---

## 2. Plan Before Code

For anything beyond a one-file change, write a short plan first and get it confirmed.

- **Goal** in one sentence. **Approach** in 2-3 sentences.
- **File map:** which files are created/modified and what each is responsible for. One responsibility per file; follow existing patterns.
- **Tasks:** each is the smallest unit with its own test and a deliverable someone could approve or reject independently.
- **Each step** is one action with a checkable result:
  - Test step: test name + assertions with the spec's exact values.
  - Code step: exact signature, file, and the values the spec pins. Not the whole body.
  - Verify step: the exact command and the output that means "pass".
- **Interfaces between tasks:** exact names and types each task consumes/produces, so later tasks match earlier ones.
- **Risk list:** the inputs/failure modes the spec implies but nothing tests yet (empty input, duplicates, nulls, huge input, partial failure, retries). Add a test for each to the task that owns it.
- **Self-check:** every requirement maps to a task; no step says "TBD", "handle edge cases" or "add validation" without saying what; names are consistent across tasks; the plan is shorter than the code it describes.

---

## 3. Build Incrementally

Cycle: **implement the smallest complete slice → test → verify → commit → next slice.**

- Prefer **vertical slices** (thin end-to-end path) over building a whole layer at once. Do the riskiest slice first when uncertain.
- Never write more than ~100 lines without running tests.
- One thing per increment. Refactors go in separate commits from behavior changes.
- Keep the build green between increments. Incomplete features stay behind a flag or unreachable.
- Rollback-friendly: additive changes first; migrations have a rollback; don't delete and replace in the same commit.
- Don't re-run the same build/test command with no code change in between — it proves nothing new.

---

## 4. Test-Driven Development

**Iron law: no production code without a failing test first.**

1. **RED** — write one minimal test for one behavior, with a clear name. Use real code; mock only external boundaries you can't run.
2. **Watch it fail** — it must *fail* (not error), for the expected reason (feature missing, not a typo). If it passes immediately, it tests existing behavior — fix the test.
3. **GREEN** — write the simplest code that passes. No extra options or features.
4. **Watch it pass** — then run the **whole project suite**, not just your file. Report any failure by name, even ones you didn't cause.
5. **REFACTOR** — only while green: remove duplication, improve names. No new behavior.

Rules for good tests:
- Before writing a test, name the production change that would make it fail. If you can't, it's not testing anything.
- Assert on real behavior, never on what a mock was called with.
- "and" in a test name → split it.
- Hard to test = design problem. Too many mocks = too much coupling; inject dependencies.
- Bug fix = first a failing test that reproduces the bug.
- Test-only code lives in test utilities, not in production classes.

Strategy by component:
- **API endpoints:** unit tests for business logic, integration tests for the HTTP layer, contract tests for consumers.
- **Data pipelines:** input validation, transformation correctness on fixed fixtures, idempotency (run twice → same result), late/duplicate/null input cases.

---

## 5. Debugging

**Iron law: no fix without the root cause.** Symptom fixes are failures.

**Phase 1 — Build a feedback loop that can go red.** Pick the first that works:
failing test at the nearest seam → curl/HTTP script → CLI with a fixture input diffed against known-good output → replay a captured real payload/event through the code path → minimal throwaway harness → property/fuzz loop for "sometimes wrong" → `git bisect run` between a known-good and known-bad state → differential run (old vs new version, or two configs).
The loop must reproduce the **user's exact symptom**, be deterministic (pin time, seed RNG, freeze network), and run in seconds.

**Phase 2 — Reproduce and minimise.** Confirm it's the bug described, not a nearby one. Shrink the input until every remaining part matters.

**Phase 3 — Investigate and hypothesise.**
- Read the whole error and stack trace; note files, lines, codes.
- Check what changed: git diff, recent commits, dependency/config/environment changes.
- In multi-component systems (API → service → DB, scheduler → job → warehouse), log what enters and leaves **each boundary** once to find *which* layer breaks before digging into one.
- Trace the bad value backwards to where it originates. Fix at the source.
- Find similar working code; list every difference between working and broken.
- State one hypothesis: "X is the cause because Y."

**Phase 4 — Test the hypothesis minimally.** One variable at a time. Use a debugger or a few targeted logs at the boundaries that separate hypotheses (prefix them, e.g. `[DEBUG-x]`). Never "log everything and grep". Wrong? New hypothesis — don't stack fixes.

**Phase 5 — Fix.** Turn the repro into a failing regression test → watch it fail → apply one fix at the root cause (no "while I'm here") → watch it pass → re-run the original un-minimised scenario → run the full suite.

**Phase 6 — Clean up.** Remove debug instrumentation (grep the prefix), delete throwaway harnesses, write the confirmed cause in the commit/PR message.

**Stop rules:**
- 3 failed fixes → stop. Each fix revealing a new problem elsewhere means the design is wrong. Discuss the architecture before fix #4.
- "I don't understand X" is an acceptable answer. Guessing is not.
- If it really is environmental/timing/external: document what you checked, add handling (timeout, retry, clear error) and logging for next time. Most "no root cause" cases are incomplete investigation.
- Red flags: "quick fix for now", "just try X", several changes at once, proposing fixes before tracing data flow.

---

## 6. Verify Before Claiming

**No completion claim without fresh evidence from this session.**

1. Identify the command that proves the claim.
2. Run it fully, fresh.
3. Read the full output and the exit code; count failures.
4. Claim only what the output shows — with the evidence.

| Claim | Needs | Not enough |
|---|---|---|
| Tests pass | Suite output, 0 failures | An earlier run, "should pass" |
| Build OK | Build command exit 0 | Linter passing |
| Bug fixed | Original symptom re-tested and gone | Code changed |
| Regression test works | Fails with fix reverted, passes with fix | Passes once |
| Requirements met | Line-by-line check against the spec | Tests green |
| Delegated work done | Diff inspected | The agent said "success" |

Words like "should", "probably", "looks correct", or "Done!" before running anything are red flags.

---

## 7. Code Review

### Giving a review — five axes
1. **Correctness:** matches the requirement; edge cases (null, empty, boundaries, duplicates); error paths, not only the happy path; off-by-one, races, inconsistent state; tests actually test the right thing.
2. **Simplicity/readability:** could it be much shorter? Do abstractions earn their cost? Clear names (no bare `data`, `temp`, `result`)? Dead code, compat shims, `// removed` comments? A conditional bolted onto an unrelated flow, or the same conditional repeated, signals a missing model.
3. **Architecture:** follows existing patterns; logic sits in the layer that owns it; reuses the canonical helper instead of a near-duplicate; no circular dependencies; does a refactor reduce complexity or only move it?
4. **Security:** input validated at the boundary, parameterized queries, authz on every resource, no secrets in code/logs, external data treated as untrusted.
5. **Performance:** N+1 queries, unbounded fetches/loops, missing pagination, heavy work in hot paths, blocking calls that should be async.

Process: understand the intent → **read the tests first** → read the implementation → check that the author actually verified it.
Label findings: **Critical** (security, data loss, broken — blocks merge), unlabeled (must fix), **Consider** (optional), **Nit** (style), **FYI**.
Rank most severe first. Ask before deleting code that is now unused.

### Receiving a review
1. Read all the feedback. If any item is unclear, ask about it **before** implementing any of them (items are often related).
2. Verify each suggestion against the actual codebase: is it correct here? Does it break something? Is there a reason for the current code?
3. Push back with technical reasons when it's wrong, unused (YAGNI — grep for callers first), or conflicts with earlier decisions.
4. Implement one item at a time, blocking issues first, and test each one.
5. Reply with facts ("Fixed: X in Y"), not performative agreement. If you pushed back and were wrong, say so in one line and fix it.

---

## 8. API & Interface Design

- **Contract first.** Define typed input/output schemas before the implementation; they are the documentation.
- **Hyrum's Law:** every observable behavior becomes something a consumer depends on. Don't leak internals; expose deliberately.
- **Prefer addition over modification.** New fields are optional and additive. Never change a field's type or remove it in place — version or deprecate (section 15).
- **One consistent error format** across all endpoints, with stable machine-readable codes. Generic messages to clients; details in server logs.
- **Validate at boundaries** — request handlers, external API responses (always untrusted), env/config loading — then trust the parsed, typed value inside. Don't re-validate in every internal function.
- **Every list endpoint paginates** (limit + stable order; cursor-based for large or changing data).
- **Naming:** plural nouns for resources, no verbs in URLs (`GET /orders`, not `/getOrders`); one casing convention; booleans `is/has/can`.
- PATCH for partial updates; PUT replaces the whole object.
- **Idempotency for state-changing calls:**
  - Accepting an `Idempotency-Key` header isn't enough — store the key with its result.
  - Claim the key atomically with a unique constraint. A SELECT-then-INSERT is a race.
  - The client generates the key once per logical operation; never derive it from something regenerated on each retry (timestamp, new UUID).
  - Same key + different payload → fail loudly (e.g. 422), don't replay the old response.
  - In-flight duplicate: choose deliberately — 409, a bounded wait, or 202 + status URL.
  - Retain keys longer than the longest retry/replay path (including dead-letter replays).
- **Queues are at-least-once.** No broker gives exactly-once across a consumer crash; make consumers idempotent. Duplicates spike exactly when a dependency is degraded.

---

## 9. Security

**Threat model first:** map trust boundaries (HTTP input, files, webhooks, queues, third-party APIs, LLM output); name the assets (credentials, PII, financial data, admin actions, money movement); for each boundary ask STRIDE — Spoofing, Tampering, Repudiation (audit logs), Information disclosure, Denial of service (rate limits, size caps, timeouts), Elevation of privilege. Write the abuse case as the first test.

**Always:**
- Validate external input at the boundary with a schema (shape, lengths, enums, formats); reject with structured errors.
- Parameterize every SQL/NoSQL query and shell call. Never concatenate input.
- Check **authorization per resource on every request**, not only authentication (IDOR).
- HTTPS everywhere; secrets from env/secret manager; hash passwords with bcrypt/scrypt/argon2.
- Strip sensitive fields before responses; no stack traces to clients.
- Allowlist file uploads by type and size; verify content, not the extension.
- Server-side fetches of user-supplied URLs: allowlist hosts, block internal/metadata IPs (SSRF).
- Audit dependencies against the lockfile before release; review new packages and lockfile diffs (typosquats aren't caught by audits).

**Ask a human first:** new or changed auth flows, new categories of sensitive data, new external integrations, CORS changes, upload handlers, rate-limit changes, privilege grants.

**Never:** commit secrets; log passwords/tokens/full card or account numbers/PII; trust client-side validation; `eval` or shell out with user data; disable security controls for convenience.

**PII/data:** classify fields when you add them; collect only for a stated purpose; set retention and a working deletion path (including backups, caches, analytics copies).

**LLM features:** model output is untrusted input — never straight into SQL, shell, eval, or file paths. Text in the context can carry injected instructions; enforce permissions in code, not in the prompt. Keep secrets and other users' data out of the context.

---

## 10. Observability

1. **Define "working" first:** write the on-call questions for this feature ("are payments failing?", "is the job late?") and map each to a signal.
2. **Pick the signal:** structured log = what happened in *this* case; metric = how often/how fast in aggregate; trace = where time went across services.
3. **Structured logs:** JSON, stable event names (`payment_failed`), a correlation/request ID on every line, and an entry-point field when several triggers (scheduler, webhook, manual run) share a log. Levels: `error` = invariant broken, someone may need to act; `warn` = degraded but handled; `info` = business event; `debug` = off in prod.
4. **Metrics:** RED (rate, errors, duration) for every endpoint and external dependency. Latency as a histogram with p95/p99, never only an average. Bounded label sets — no user IDs, raw URLs, or error text as labels.
5. **Tracing:** propagate context across service and queue hops; one request should be followable end to end.
6. **Alerts:** only actionable ones; alert on user-facing symptoms (error rate, latency, data freshness), not causes like CPU; two severities only (page now / ticket this week); threshold + duration justified by an SLO or history; every alert links to a short runbook (what it means, first query, escalation).
7. **Verify the telemetry:** force an error in a non-prod environment and find it by request ID; fire each new alert once; spot-check that no secrets or PII appear in real log output.

For data jobs specifically: emit rows in/out/rejected, run duration, and data freshness (max event time loaded), and alert on freshness and volume anomalies.

---

## 11. Performance

**Measure → find the bottleneck → fix one thing → re-measure → keep or revert.**

- No optimization without numbers. Record the baseline.
- Common backend causes: N+1 queries (fetch the relation in one query); unbounded fetches (paginate); queries ignoring their index (read `EXPLAIN ANALYZE` *before* adding an index — every index taxes writes); connection-pool exhaustion (every endpoint slows at once and the DB shows idle sessions → find what holds connections before raising the pool size); repeated expensive computation (cache only what is expensive *and* read far more than written, with an explicit staleness window and invalidation, and a key that includes every input — tenant, locale, user).
- Memory growth → leaked references, unbounded caches, huge payloads. CPU spikes → heavy sync work, regex backtracking.
- **Keep** only if it clearly beats the baseline and tests stay green. Within noise, worse, or a test had to change → **revert**.
- Change one thing per measurement. Log every attempt, including reverted ones, with before/after numbers.

---

## 12. SQL

**Writing:**
- Select only the columns you need — never `SELECT *` in production code or on columnar/pay-per-scan warehouses.
- Filter on partition/cluster/sort keys first (usually a date) so the engine can prune.
- Qualify every column with a table alias in joins.
- Use CTEs for readability; name them for what they contain.
- Know your join grain: confirm whether each join is 1:1, 1:many or many:many **before** aggregating. Check row counts before and after each join.
- NULLs: `NULL = NULL` is not true; `NOT IN (subquery with NULL)` returns nothing — prefer `NOT EXISTS`. Handle NULLs explicitly in join keys and aggregates. `COUNT(col)` skips NULLs; `COUNT(*)` doesn't.
- Division: `x / NULLIF(y, 0)`.
- Cast explicitly when comparing types; watch timezone and date-truncation boundaries.
- Deduplicate with `ROW_NUMBER() OVER (PARTITION BY key ORDER BY updated_at DESC) = 1`, with a deterministic tiebreaker.
- Window functions for running totals, ranks, and previous/next rows instead of self-joins.
- Parameterize; never build SQL from user input.

**Reviewing / tuning:**
- Read the plan (`EXPLAIN` / `EXPLAIN ANALYZE` / the warehouse query profile). Look for full scans where you expected pruning or index use, row estimates off by 10×, sorts or shuffles/broadcasts of large tables, and exploding joins.
- Non-sargable predicates (functions on the indexed/partition column, e.g. `WHERE DATE(ts) = ...`, leading-wildcard `LIKE`) defeat indexes and pruning — rewrite as range predicates.
- `EXISTS` over `IN` for correlated checks; `UNION ALL` over `UNION` unless you need dedup.
- Engine notes: Postgres — indexes on filter/join columns, partial indexes; Snowflake — clustering keys; BigQuery — partition filter required, dry-run cost; Redshift — DISTKEY/SORTKEY, watch DS_BCAST/DS_DIST; Spark/Databricks — partition by low-cardinality date, OPTIMIZE/ZORDER, avoid small files, broadcast only small tables.

---

## 13. Data Pipelines

- **Idempotent by design:** re-running a job for the same window gives the same result. Use partition overwrite or MERGE/upsert on a natural or business key — never blind append. Test it: run twice, compare.
- **Deterministic windows:** process explicit `[start, end)` intervals passed in as parameters, not "now() minus 1 day" computed inside the job. This makes backfills and reruns safe.
- **Late and out-of-order data:** decide the policy explicitly (watermark + allowed lateness, reprocess the last N partitions, or a correction feed). Distinguish event time from processing time.
- **Duplicates:** assume at-least-once input. Dedupe on a stable key with a deterministic tiebreaker.
- **Schema drift:** validate the input schema at ingestion. Fail loudly on breaking changes (type change, removed column); handle additive columns deliberately. Version your output schema and treat it as an API contract (section 8).
- **Data quality gates** before publishing: row-count bounds versus history, null rate on key columns, primary-key uniqueness, referential integrity, accepted values/ranges, freshness. Failing records go to a quarantine/reject table with a reason, not silently dropped.
- **Backfills:** run in bounded chunks, write to staging and swap/publish atomically, throttle so production jobs aren't starved, and reconcile totals against the source afterwards.
- **Atomic publish:** consumers must never see half-written output (write → validate → swap/commit).
- **Retries:** safe only because the job is idempotent; retry transient failures with backoff, fail fast on data errors.
- **Lineage and observability:** log run ID, window, rows in/out/rejected, and duration; alert on freshness and volume (section 10).
- **Tests:** transformations on small fixed fixtures including nulls, duplicates, late rows, empty input, and boundary timestamps; one end-to-end run on a sample; an idempotency test.

---

## 14. Data Validation (before sharing numbers)

**Method:** is the question framed right? right tables and time range? population defined without accidental exclusions? metrics defined the way stakeholders define them? fair comparison (same period length, comparable cohorts)?

**Checklist:**
- [ ] Sources confirmed; "as of" date stated; no unexpected gaps.
- [ ] Null rates checked on key columns and handled explicitly.
- [ ] No double counting: row counts checked across joins (join explosion is the #1 bug); duplicates removed.
- [ ] Filters correct and applied consistently to every metric.
- [ ] GROUP BY matches the intended grain; denominators correct and non-zero.
- [ ] Partial periods excluded or flagged; YoY/MoM use the correct base.
- [ ] Parts sum to totals (or the overlap is explained); percentages sensible.
- [ ] Magnitudes plausible and cross-checked against a known source (dashboard, finance, last report).
- [ ] A few key numbers recalculated independently.
- [ ] Watch for survivorship bias, Simpson's paradox (segment trends reversing in aggregate), and correlation presented as causation.
- [ ] Charts: bars start at zero, labeled axes, consistent scales, titles state the insight and date range.
- [ ] Caveats and assumptions written down; someone else could reproduce it.

End with a confidence level (high / medium / low) and why.

---

## 15. Deploy, Migrate, Incidents

**Deploy checklist:**
- [ ] All changes reviewed and merged; CI green on the exact artifact being deployed.
- [ ] Config and secrets present in the target environment.
- [ ] DB migrations backward compatible with the currently running code (expand → migrate → contract); rollback script tested.
- [ ] Feature flags set to the intended state.
- [ ] Consumers notified of any contract change.
- [ ] **Rollback triggers decided before deploying** (e.g. error rate > X% or p99 > Y ms for Z minutes) and the rollback steps written down.
- [ ] Dashboards open; watch error rate, latency, and job freshness after deploy.

**Breaking changes and migrations:**
- Expand/contract: add the new thing → dual-write or backfill → move readers → verify → remove the old thing in a later release.
- Deprecate with a timeline, a migration guide, and usage telemetry. Remove only when usage is zero or the owners have explicitly accepted it.
- Never change the meaning of an existing column or field in place.

**Incidents:**
- Severity: SEV1 = down for everyone (all hands, now); SEV2 = major degradation (within 15 min); SEV3 = minor/partial (within 1 h); SEV4 = cosmetic (next business day).
- **Mitigate first** (rollback, flag off, fail over), root-cause second.
- Post status updates early and regularly: what we know, what we did, what's next, when the next update is. No speculation.
- Keep a timeline as you go.
- Blameless postmortem: impact, timeline, root cause (section 5 discipline), what went well/badly, action items with owners and dates.

**Git hygiene:** small atomic commits with messages that say *why*; one concern per PR; never commit secrets or generated junk; rebase or merge per team convention.

---

## Credits

Condensed and adapted from these open-source skill collections. All are permissively licensed (keep this notice when copying):

- **superpowers** — © 2025 Jesse Vincent — MIT License
- **agent-skills** — © 2025 Addy Osmani — MIT License
- **skills-for-real-engineers** — © 2026 Matt Pocock — MIT License
- **ponytail** — © 2026 DietrichGebert — MIT License
- **knowledge-work-plugins** (engineering, data) — Anthropic — Apache License 2.0

The MIT License permits use, copying, modification, merging, and distribution, provided the copyright notice and permission notice are included; the software is provided "as is", without warranty of any kind.
