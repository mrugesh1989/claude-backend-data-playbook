---
name: backend-data-playbook
description: Use for any backend or data engineering task - planning a change, implementing a feature, writing tests, debugging a bug, failing or flaky test, or slowdown, reviewing code or responding to review, designing a module or API, naming domain concepts or recording decisions, hardening security, adding logging/metrics/alerts, fixing slow code or queries, writing or reviewing SQL, building a data pipeline, validating data or an analysis, deploying, or handling an incident. Read Core Rules plus the section that matches the task.
---

# Backend & Data Engineering Playbook

One playbook, many sections. **Always apply section 1 (Core Rules).** Then go to the section for the task:

| Task | Section |
|---|---|
| New feature / multi-step change | 2 Plan, 3 TDD |
| Bug, failing or flaky test, regression, slowdown | 4 Debugging |
| About to say "done" / "fixed" / "passing" | 5 Verify before claiming |
| Reviewing code / got review feedback | 6 Code review, 7 Receiving review |
| Designing or restructuring a module, deciding where a seam goes | 8 Codebase design |
| Naming business concepts, glossary, recording a decision (ADR) | 9 Domain modeling |
| Endpoint, contract, retries, idempotency | 10 API design |
| Input handling, auth, secrets, PII, dependencies, LLM features | 11 Security |
| Anything that runs in production | 12 Observability |
| "It's slow", DB load, caching | 13 Backend performance |
| Writing/reviewing SQL | 14 SQL |
| Numbers/report/analysis going to others | 15 Data validation |
| ETL/ELT, batch, streaming jobs | 16 Data pipelines |
| Release, migration, outage | 17 Deploy, migrate, incidents |

---

## 1. Core Rules (always)

**Think first.** State assumptions. If the request has more than one reading, name them and ask. If something is unclear, stop and ask.

**Before you write:** read the task and the code it touches. List every place the change must reach: callers, tests, fixtures, config, exports. Check what the change could break for users: data it would destroy or expose, callers that stop working. That is scope. Extra features are not.

**The smallest complete change.** Take the first option that fully works:
1. Does it need to exist? Skip features, options and flexibility nobody asked for, and name them in one line. A vague request gets the smallest version that does the core job.
2. Already in this codebase (helper, service, pattern)? Use it the way the surrounding code does.
3. Standard library or platform feature? Use it, unless the project has its own.
4. An installed dependency? Use it. Never add a dependency for a few lines.
5. Can it be one line a reader gets at a glance? One line.
6. Otherwise: the minimum code that works.

Rules:
- Be lazy about the solution, never about the change: finish every part the task needs, including the callers, tests and fixtures your change breaks.
- No abstraction, wrapper, type conversion, option, config, boilerplate or "for later" code nobody asked for. Keep values in the form the platform gives you. Deletion beats addition. Keep the codebase's existing layers, interfaces and conventions.
- The shortest working diff wins, once you know everything it must touch. A one-liner that needs decoding is not short.
- Comment only the *why* the code cannot show, in one line.
- Bug fix: before editing, grep every caller of the function you touch, then fix the root cause once in the shared code.
- Code you move or merge keeps its error handling and validation.
- Between options of equal size, take the one that is correct on edge cases.
- New non-trivial logic (a branch, loop, parser, money, security, or a new script) leaves one small test or assert-based self-check. Trivial changes need none.
- A shortcut with a known limit gets a comment: `shortcut: <the limit>, <when to upgrade>`.
- **Surgical:** every changed line traces to the task. Don't reformat, rename or "clean up" adjacent code. Mention unrelated problems; don't fix them. Remove only what *your* change made unused.
- **Never cut:** validation at trust boundaries, error handling that prevents data loss, security, anything the user asked for.
- **Evidence before claims** (section 5).
- **End every reply** with one or two lines: what you skipped or did not check, and any risk the user must know.

---

## 2. Plan Before Code

Write plans for an engineer who has never seen this codebase or spec. They write idiomatic code once they know the exact interface and the exact test; what they cannot know is what *you* decided: which files, names and signatures, which values from the spec, which tests prove each task. Document those. DRY, YAGNI, TDD, frequent commits.

**Scope check:** if the spec covers several independent subsystems, split it into one plan per subsystem. Each plan must produce working, testable software on its own.

**File structure first.** Map which files are created or modified and what each is responsible for. One clear responsibility per file; prefer smaller focused files; files that change together live together (split by responsibility, not by technical layer). In existing code, follow established patterns.

**Task right-sizing.** A task is the smallest unit that carries its own test cycle and is worth a reviewer's gate. Fold setup, config and docs into the task whose deliverable needs them. Split only where a reviewer could reject one task while approving its neighbour. Each task ends with an independently testable deliverable.

**Step granularity:** each step is one action with a checkable result: write the failing test → run it, see it fail → implement minimal code → run, see it pass → commit.

**Plan header:**
```
# <Feature> Implementation Plan
Goal: <one sentence>
Architecture: <2-3 sentences>
Tech stack: <key technologies>
Spec: <path to the spec this plan implements>

## Global Constraints
<project-wide requirements - version floors, dependency limits, naming rules - one line each, exact values copied from the spec>

## Review Focus
<the five inputs or failure modes the spec implies but no task tests yet, most likely to bite a user first - e.g. empty input, duplicates, nulls, huge input, partial failure, retries. One line each with the expected behaviour. Then add a test for each to the task that owns the code.>
```

**Task template:**
```
### Task N: <Component>
Files: Create `path/file.py` | Modify `path/existing.py:123-145` | Test `tests/path/test_file.py`
Interfaces:
- Consumes: <exact signatures from earlier tasks>
- Produces: <exact function names, parameter and return types later tasks rely on>
- [ ] Step 1: Write the failing test   (test name + assertions as code, with the spec's exact values)
- [ ] Step 2: Run it - expect FAIL with "<reason>"   (exact command)
- [ ] Step 3: Implement `func(x: In) -> Out` in `path/file.py`   (one line on approach only if the signature and test leave a real choice)
- [ ] Step 4: Run it - expect PASS
- [ ] Step 5: Commit
```

**What a step contains:** exactly enough that the implementer can write one reasonable thing. Test step = name + assertions as code. Code step = exact signature, file, and values the spec pins; a body only for an algorithm the signature and tests don't determine. Verify step = command + output that means pass. A plan longer than the code it describes has written the code instead; lines that decide nothing ("TBD", "handle edge cases", "add appropriate validation", "write tests for the above") are the opposite failure.

**Self-review before handing over:**
1. Spec coverage: every requirement maps to a task. Add missing tasks.
2. Step scan: no step decides nothing; no step contains a body the signature and tests already determine.
3. Type consistency: names and signatures match across tasks (`clear_layers()` in task 3 vs `clear_full_layers()` in task 7 is a bug).
4. Review Focus: each implied input/failure mode has a test in its owning task.
5. Proportion: a plan several times longer than the spec is a transcript, not a plan.

Then ask the user to review the plan and confirm before implementing.

**While implementing:** build in thin vertical slices (riskiest first when uncertain); run tests at least every ~100 lines; one concern per commit; refactors separate from behaviour changes; keep the build green between slices; incomplete features behind a flag; migrations have a rollback.

---

## 3. Test-Driven Development

**Iron law: no production code without a failing test first.** Wrote code before the test? Delete it and start over from the test. Don't keep it "as reference".
Exceptions only with the user's permission: throwaway prototypes, generated code, config files.

**Red-Green-Refactor:**
1. **RED** - one minimal test, one behaviour, clear name, real code (mocks only if unavoidable). "and" in the name → split it.
2. **Verify RED (mandatory)** - run it. It must *fail* (not error), with the expected message, because the feature is missing (not a typo). Passes immediately → you're testing existing behaviour; fix the test. Errors → fix the error and re-run until it fails correctly.
3. **GREEN** - simplest code that passes. No extra options, no refactoring other code.
4. **Verify GREEN (mandatory)** - the test passes, *the whole project suite* passes (run the repo's test command, not just your file), output is clean (no errors/warnings). Test fails → fix the code, not the test. Report any failing test by name, even ones you didn't cause.
5. **REFACTOR** - only while green: remove duplication, improve names, extract helpers. No new behaviour.

**Bug fix:** first a failing test that reproduces the bug, then the TDD cycle. Never fix a bug without a test.

**Rationalizations to reject:** "too simple to test" (simple code breaks; the test takes 30 s) · "I'll test after" (tests written after pass immediately and prove nothing; you never saw them catch anything) · "already manually tested" (not repeatable, no record) · "deleting hours of work is wasteful" (sunk cost; unverified code is the waste) · "need to explore first" (fine - throw the exploration away, then TDD) · "existing code has no tests" (add them for what you touch).

**When stuck:** don't know how to test → write the API you wish existed and the assertion first · test too complicated → the design is too complicated; simplify the interface · must mock everything → too coupled; inject dependencies · setup huge → extract helpers; still huge → simplify the design.

### Writing good tests

**1. Name the break.** Before writing the body, name the production change that would make this test fail - and check it is a *bug*, not a *decision*.
- Can't name one → redesign the test around observable behaviour.
- **Derive expected values independently** - literals and hand-checked fixtures; table-driven tests with literal expected values. Never compute the expectation with the code under test or its helpers (a "mirror assertion" always passes).
- **No change detectors.** Don't assert a constant's value, exact message wording, or private structure. Test the behaviour that depends on it ("a failing call is retried 5 times and the 6th never happens", not `MAX_RETRIES == 5`).
- **Behaviour, not text.** Don't grep a script or config for a line; run it on controlled input and assert outputs, side effects or exit codes.
- **Your code, not the framework.** Test the contract at your boundary (the route you register, the query you emit, the payload you produce). Constructors, getters, constants and trivial forwarding earn tests only when they validate, normalize, default, derive, enforce or cause side effects.

**2. Exercise the real thing.**
- **The mock earns no assertions.** Asserting on a mock passes when the mock exists and says nothing about your component. Unmock it or delete the assertion.
- **Mock at the right level.** List the real method's side effects first; keep the ones the test depends on real; mock only the slow/external layer below them.
- **Make doubles specific.** When arguments, call counts or ordering are part of the contract, assert them. Give each branch (success, error, malformed) its own fixture.
- **Mirror real data completely.** Mock responses include every documented field, not just the ones the test reads - partial mocks pass while integration breaks.
- **Production classes carry production methods only.** Cleanup used only by tests lives in test utilities.
- **Prefer real components over complex mocks.** When mock setup outgrows the test logic, switch to an integration test.

**Mutation check before finishing:** mentally (or actually) mutate the code - wrong constant/argument, wrong branch, missing state change or side effect, empty/default return, missing validation for zero/empty/null/unauthorized/malformed input. At least one test must fail for each. A mutation nothing catches = unprotected behaviour or a tautological test.

**Warning signs:** setup and assertion share the same object · test can only fail by crashing · fails on every intentional change but never on accidental breakage · expected values hidden behind loops/builders/helpers · test exists only for coverage · mock is more than half the test · method called only from tests · mocking "just to be safe".

**Checklist before done:** every new function has a test · watched each fail for the right reason · minimal code to pass · whole suite green, output clean · mocks only where unavoidable · edge cases and error paths covered. Can't tick them all → you skipped TDD.

**Test strategy by component:** API endpoints - unit tests for business logic, integration tests for the HTTP layer, contract tests for consumers. Data pipelines - input validation, transformation correctness on fixed fixtures, idempotency (run twice → same result).

---

## 4. Debugging

**Iron law: no fix without root-cause investigation first.** Symptom fixes are failures. Use this especially under time pressure, when a "quick fix" looks obvious, or after a fix already failed. Systematic is faster than thrashing.

**Redact first.** When showing commands, outputs or captured artifacts, replace every secret with `<REDACTED>`; keep credentials in env vars; quote only the lines that carry the signal.

### Phase 1 - Build a feedback loop (this is the skill)
With a tight pass/fail signal that goes red on *this* bug, you will find the cause. Without one, staring at code won't save you. Ways to build one, roughly in order:
1. Failing test at whatever seam reaches the bug (unit, integration, e2e).
2. curl / HTTP script against a running dev server.
3. CLI invocation with a fixture input, diffing output against a known-good snapshot.
4. Headless browser script (if UI is involved).
5. Replay a captured real request/payload/event log through the code path in isolation.
6. Throwaway harness: minimal subset of the system (one service, mocked deps) that hits the bug path in one call.
7. Property/fuzz loop for "sometimes wrong output": run 1000 random inputs.
8. Bisection harness between two known states (commit, dataset, version) → `git bisect run`.
9. Differential loop: same input through old vs new version (or two configs), diff outputs.
10. Last resort, human in the loop: a script that prompts the human step by step ("do X, press Enter", "did it error? y/n") and prints captured answers as KEY=VALUE so the loop stays structured.

**Tighten the loop:** faster (cache setup, narrow scope), sharper (assert the specific symptom, not "didn't crash"), deterministic (pin time, seed RNG, isolate filesystem, freeze network). A 30-second flaky loop is barely better than none; a 2-second deterministic one is a superpower.

**Non-deterministic bugs:** aim for a higher reproduction rate, not a clean repro - loop the trigger 100×, parallelise, add stress, narrow timing windows. 50% flake is debuggable; 1% is not.

**Can't build a loop?** Stop and say so, list what you tried, and ask for: access to an environment that reproduces it, a redacted captured artifact (log dump, HAR, core dump), or permission for temporary production instrumentation. Do not hypothesise without a loop.

**Done when** you can name one command you have already run that is: red-capable (drives the real bug path, asserts the user's exact symptom), deterministic, fast (seconds), runnable unattended.

### Phase 2 - Reproduce and minimise
- Confirm the loop shows the failure the *user* described, not a nearby one (wrong bug = wrong fix), reproducibly, and capture the exact symptom.
- Read error messages and stack traces completely; note files, lines, codes.
- Shrink the repro: cut inputs, callers, config, data and steps one at a time, re-running after each cut. Done when every remaining element is load-bearing.

### Phase 3 - Investigate and hypothesise
- **Check recent changes:** git diff, recent commits, new dependencies, config, environment differences.
- **Multi-component systems** (API → service → DB; scheduler → job → warehouse; CI → build → deploy): before proposing fixes, log what enters and leaves *each* component boundary (and whether env/config propagated) and run once to see *which* layer breaks. Then investigate only that layer.
- **Trace backwards to the source:** symptom → the code that directly causes it → what called it, with what value → keep going up until you find where the bad value originated. Fix at the source, never where the error appears. If you can't trace manually, log *before* the dangerous operation with the inputs, cwd, relevant env and a full stack trace (in tests write to stderr - loggers may be suppressed).
- **Pattern analysis:** find similar working code; read any reference implementation completely; list *every* difference between working and broken ("that can't matter" is not allowed); list dependencies, config and assumptions.
- **Generate 3-5 ranked, falsifiable hypotheses** before testing any: "If X is the cause, then changing Y will make the bug disappear / changing Z will make it worse." No prediction = a vibe; discard or sharpen it. Show the ranked list to the user - they often re-rank instantly.

### Phase 4 - Instrument and test hypotheses
- Each probe maps to a prediction. **Change one variable at a time.** Wrong? Form a new hypothesis - don't stack fixes.
- Prefer a debugger/REPL (one breakpoint beats ten logs) → then targeted logs at the boundaries that distinguish hypotheses. Never "log everything and grep".
- Tag every debug log with a unique prefix (e.g. `[DEBUG-a4f2]`) so cleanup is one grep.
- **Performance regressions:** logs are usually wrong. Take a baseline measurement (timer, profiler, query plan), then bisect. Measure first, fix second.
- Say "I don't understand X" when true. Don't pretend.

### Phase 5 - Fix and regression test
- Write the regression test *before* the fix, at a **correct seam** - one that exercises the real bug pattern as it happens at the call site. If the only available seam is too shallow to reproduce the chain that caused the bug, that is itself a finding: note it (the architecture prevents locking the bug down).
- Steps: minimised repro → failing test → watch it fail → apply **one** fix at the root cause (no "while I'm here", no bundled refactor) → watch it pass → re-run the original un-minimised scenario → run the full suite.
- **Defense in depth** once the root cause is known (bad data, e.g. an empty path): validate at every layer the data passes through so the bug becomes impossible - (1) entry-point validation at the API boundary, (2) business-logic validation for this operation, (3) environment guards that refuse dangerous operations in the wrong context (e.g. tests refuse to write outside a temp dir), (4) debug instrumentation with context. Test each layer by trying to bypass the one before it.

### Phase 6 - Clean up (required before "done")
- [ ] Original repro no longer reproduces (re-run the Phase 1 loop)
- [ ] Regression test passes, or the missing seam is documented
- [ ] All `[DEBUG-...]` instrumentation removed (grep the prefix)
- [ ] Throwaway harnesses deleted
- [ ] The confirmed hypothesis is stated in the commit/PR message

### Stop rules and red flags
- **3 failed fixes → stop and question the architecture.** Signs: each fix reveals new shared state or coupling elsewhere, fixes need "massive refactoring", each fix creates new symptoms. Discuss with the user before fix #4 - this is a wrong design, not a failed hypothesis.
- Red-flag thoughts - return to Phase 1: "quick fix for now, investigate later", "just try X and see", "several changes then run tests", "skip the test, I'll verify manually", "it's probably X", "I don't fully understand but this might work", listing fixes before tracing data flow, "one more attempt" after 2+ failures.
- User signals that you're guessing: "Is that not happening?" (you assumed), "Will it show us...?" (you should have gathered evidence), "Stop guessing", "We're stuck?".
- **"No root cause" (truly environmental, timing, external):** document what you investigated, add handling (retry, timeout, clear error) and logging for next time. But ~95% of "no root cause" cases are incomplete investigation.

### Flaky tests and test pollution
- **Replace arbitrary sleeps with condition-based waiting:** poll for the actual condition (event seen, state ready, count reached, file exists) every ~10 ms, re-reading fresh state each poll, with a timeout that raises a clear error naming what was awaited. An arbitrary delay is correct only when testing timing behaviour itself (debounce, intervals) - then first wait for the trigger condition, base the delay on known timing, and comment why.
- **Find the polluting test:** when a test run leaves unwanted state (a stray file, directory, DB row) and you don't know which test, run test files one at a time, checking for the pollution after each; stop at the first that creates it.

---

## 5. Verify Before Claiming

**Iron law: no completion claim without fresh verification evidence.** If you didn't run the command in this message, you can't claim it passes.

Gate before any claim of success, or expression of satisfaction:
1. IDENTIFY the command that proves the claim.
2. RUN the full command, fresh.
3. READ the full output, exit code, and failure count.
4. VERIFY: does the output confirm the claim? No → state the actual status with evidence. Yes → state the claim *with* the evidence.

| Claim | Requires | Not sufficient |
|---|---|---|
| Tests pass | Test output: 0 failures | Earlier run, "should pass" |
| Linter clean | Linter output: 0 errors | Partial check |
| Build succeeds | Build command exit 0 | Linter passing, logs look fine |
| Bug fixed | Original symptom re-tested and gone | Code changed |
| Regression test works | Red-green verified: write → pass → revert fix → **must fail** → restore → pass | Passes once |
| Requirements met | Re-read spec, line-by-line checklist | Tests passing |
| Delegated/agent work done | Diff inspected, changes verified | "Agent said success" |

Red flags: "should", "probably", "seems to", "looks correct"; "Great!/Done!" before verifying; committing/pushing without verifying; trusting partial checks; "just this once"; "I'm tired". Applies to paraphrases and implications too.

---

## 6. Code Review (giving)

**Approval standard:** approve when the change definitely improves overall code health, even if not perfect. Don't block because it isn't how you'd write it.

### Five axes
1. **Correctness:** matches spec; edge cases (null, empty, boundaries); error paths, not just the happy path; tests test the right things; off-by-one, races, inconsistent state.
2. **Readability & simplicity:** descriptive names (no bare `temp`, `data`, `result`); straightforward control flow; no clever tricks; could it be far fewer lines; abstractions earn their cost (don't generalize before the third use); dead code, no-op variables, compat shims, `// removed` comments; a conditional bolted onto an unrelated flow is a design smell; repeated conditionals on the same shape signal a missing model or dispatcher.
3. **Architecture:** follows existing patterns (new ones justified); clean module boundaries; shared duplication; dependency direction (no cycles); right abstraction level; **does a refactor reduce complexity or only relocate it** (count the concepts a reader must hold); feature-specific logic leaking into shared modules; reuse the canonical helper instead of a near-duplicate; explicit type boundaries (question gratuitous `Any`, casts, optionals and silent fallbacks).
4. **Security:** input validated at boundaries; secrets out of code/logs/VCS; authn/authz where needed; parameterized SQL; output encoded; trusted dependencies; external data (APIs, logs, user content, config files) treated as untrusted.
5. **Performance:** N+1 queries; unbounded loops or fetches; sync work that should be async; missing pagination; large objects in hot paths.

**Structural remedies - propose the move, not just the problem:** replace a chain of conditionals with a typed model or dispatcher · collapse duplicate branches · separate orchestration from business logic · move feature logic to the package that owns it · reuse the canonical helper · make a type boundary explicit · delete a pass-through wrapper · extract a helper or split a large file. Prefer the remedy that removes moving pieces.

**Code smells to check (judgement calls, never hard violations; a documented repo standard always overrides; skip anything tooling enforces):** Mysterious Name → rename · Duplicated Code → extract shared shape · Feature Envy (method uses another object's data more than its own) → move it there · Data Clumps (fields that travel together) → bundle into a type · Primitive Obsession → give the concept its own small type · Repeated Switches on the same type → polymorphism or one shared map · Shotgun Surgery (one change, many scattered edits) → gather into one module · Divergent Change (one module edited for unrelated reasons) → split · Speculative Generality → delete until a real need appears · Message Chains `a.b().c().d()` → hide behind one method · Middle Man (mostly delegates) → call the target directly · Refused Bequest (subclass ignores what it inherits) → composition.

### Change sizing
~100 changed lines good · ~300 acceptable if one logical change · ~1000 too large, split it. Also watch file size: ~1000 total lines in one file is a signal to decompose before adding more. Refactoring + new behaviour = two changes. Split by: stacking, file group, horizontal (shared stubs first), or vertical slices.

**Change descriptions:** first line short, imperative, standalone ("Delete the FizzBuzz RPC"); body says what and why, decisions, links, known shortcomings. Not: "Fix bug", "Fix build", "Phase 1", "Moving code from A to B".

### Process
1. **Pin the scope.** Agree the base (commit, branch, tag). Review `git diff <base>...HEAD` (three dots = against the merge-base) and `git log <base>..HEAD --oneline`. Confirm the ref resolves and the diff isn't empty.
2. **Understand intent:** what it's for, which spec/issue, expected behaviour change.
3. **Review the tests first:** exist? test behaviour not implementation? edge cases? descriptive names? Would they catch a regression - answer by experiment: invert one condition the change adds, run the suite, restore the file. A mutation that stays green is a finding; name the missing test.
4. **Review the implementation** file by file against the five axes.
5. **Two separate axes, reported separately (never merged or re-ranked):**
   - **Standards:** does it follow the repo's documented standards (CONTRIBUTING, coding standards) plus the smell list above? Cite the rule.
   - **Spec:** does it do what the issue/spec asked? Report missing or partial requirements, behaviour nobody asked for (scope creep), and requirements implemented wrongly - quoting the spec line. No spec → say so.
6. **Categorize findings.** Check each against the callers, guards and tests that reach it; drop it if they rule it out. Label pre-existing defects separately from regressions this change introduces. Zero findings is valid - don't invent one.
   - *(no prefix)* required before merge · **Critical:** blocks merge (security, data loss, broken) · **Consider:/Optional:** suggestion · **Nit:** style, may ignore · **FYI:** information only.
   - Lead with what matters: correctness and security, then structural regressions and missed simplifications, then the rest. One structural problem and ten nits → the structural problem *is* the review.
7. **Verify the verification:** what tests ran, build passed, manual checks, before/after. Before running anything yourself, confirm the checkout is clean (`git status --short` empty) and `HEAD` matches the reviewed ref.

**Dead code:** after a change, list now-unused code explicitly and ask before deleting it.

**Disagreements:** technical facts and data > style guide (absolute on style) > engineering principles > codebase consistency. Don't accept "I'll clean it up later" - require it now or a filed ticket.

**Honesty:** no rubber-stamp LGTM; don't soften real bugs; quantify ("this N+1 adds ~50 ms per item"); push back on clear problems; accept override gracefully when the author has fuller context; comment on code, not people. AI-generated code needs *more* scrutiny, not less.

**Dependency discipline.** Before adding one: does the existing stack solve it? size? actively maintained? known vulnerabilities? compatible licence? Prefer stdlib and existing utilities - every dependency is a liability. When upgrading: read the changelog (semver is a promise, not a guarantee); one dependency per change; green suite before *and* after (thin coverage around it is the real finding - add a test first); review the lockfile diff for transitive changes; commit the lockfile, never hand-edit it.

**Presumptive blockers** (propose the simpler design; escalate to Required only if structure actively gets worse): refactor that relocates complexity · file pushed past a healthy size with no decomposition · feature logic in a shared module · near-duplicate of a canonical helper · silent fallback hiding an unclear invariant.

**Review checklist:** context understood · matches spec, edge cases, error paths, tests adequate · clear names, straightforward logic, no unnecessary complexity · follows patterns, no needless coupling, right abstraction, refactors reduce complexity · no secrets, input validated, no injection, auth checks, external data untrusted · no N+1, no unbounded ops, pagination · tests pass, build succeeds · verdict: Approve / Request changes.

---

## 7. Receiving Code Review

Technical evaluation, not emotional performance. Verify before implementing; ask before assuming.

1. **Read** all the feedback without reacting.
2. **Understand:** restate each requirement in your own words. **If any item is unclear, ask about it before implementing anything** - items are often related ("I understand 1, 2, 3, 6; need clarification on 4 and 5").
3. **Verify** against the codebase: technically correct *here*? breaks existing behaviour? is there a reason for the current code? works on all supported platforms/versions? does the reviewer have full context?
4. **Evaluate / push back** with technical reasoning when: it breaks functionality, the reviewer lacks context, it's YAGNI (grep for callers first - "Nothing calls this endpoint. Remove it?"), it's wrong for this stack, legacy/compatibility reasons exist, or it conflicts with earlier decisions (raise those with the user first). Can't verify? Say "I can't verify this without X - should I investigate, ask, or proceed?"
5. **Implement** one item at a time - blocking issues (breakage, security) first, then simple fixes, then complex ones - testing each and checking for regressions.
6. **Respond with facts:** "Fixed: <what> in <where>", or just show the fix. No "You're absolutely right!", "Great point!" or thanks. If you pushed back and were wrong: "Checked X - you're right because Y. Fixing." No long apology.
7. Reply to inline review comments in their thread, not as a top-level comment.

---

## 8. Codebase Design (deep modules)

**Vocabulary - use these terms consistently:**
- **Module:** anything with an interface and an implementation (function, class, package, slice across tiers).
- **Interface:** everything a caller must know to use it correctly - types, but also invariants, ordering constraints, error modes, required config, performance characteristics.
- **Implementation:** the code inside.
- **Depth:** behaviour a caller (or test) can exercise per unit of interface learned. Deep = lots of behaviour behind a small interface. Shallow = interface nearly as complex as the implementation (avoid).
- **Seam:** a place where behaviour can be changed without editing that place - where a module's interface lives.
- **Adapter:** a concrete thing that satisfies an interface at a seam (e.g. Postgres repository vs in-memory fake).
- **Leverage** (for callers): more capability per thing learned. **Locality** (for maintainers): change, bugs and knowledge concentrate in one place.

**Principles:**
- When designing an interface: can I reduce the number of methods? simplify the parameters? hide more complexity inside?
- Depth is a property of the interface. A deep module may contain small internal parts with internal seams used by its own tests; don't expose them.
- **Deletion test:** imagine deleting the module. If complexity vanishes, it was a pass-through. If it reappears across N callers, it was earning its keep.
- **The interface is the test surface.** If you need to test *past* the interface, the module is the wrong shape.
- **One adapter = a hypothetical seam; two adapters (e.g. production + test) = a real one.** Don't add a seam/port unless something actually varies across it.
- **Testability:** accept dependencies, don't create them inside (`process_order(order, gateway)` not `gateway = StripeGateway()` inside); return results instead of mutating/side-effecting; small surface = fewer tests and simpler setup.

**Deepening a cluster of shallow modules - classify each dependency:**
1. **In-process** (pure computation, in-memory state): merge and test through the new interface directly.
2. **Local-substitutable** (has a local stand-in: embedded/in-memory DB, in-memory filesystem): test with the stand-in; the seam stays internal.
3. **Remote but owned** (your own services over the network): define a port at the seam; the deep module owns the logic; inject an HTTP/gRPC/queue adapter in production and an in-memory adapter in tests.
4. **True external** (third-party services): inject as a port; tests use a mock adapter.

**Testing after deepening - replace, don't layer:** delete old unit tests on the shallow modules once interface-level tests exist; assert observable outcomes through the interface, not internal state; tests should survive internal refactors.

**Design it twice:** your first interface idea is rarely the best. Frame the constraints, dependencies (and their category) and a rough sketch; then produce 3+ *radically different* designs - (a) minimal interface, 1-3 entry points; (b) maximum flexibility; (c) the most common caller's case trivial; (d) ports & adapters for cross-seam dependencies. For each: interface (types, invariants, error modes), usage example, what it hides, dependency strategy, trade-offs. Compare on depth, locality and seam placement, then give an opinionated recommendation (or a hybrid).

---

## 9. Domain Modeling (glossary and decisions)

Actively sharpen the project's domain language while designing:
- **Challenge against the glossary:** "The glossary defines 'cancellation' as X, but you seem to mean Y - which is it?"
- **Sharpen fuzzy terms:** "By 'account' do you mean Customer or User? Those are different."
- **Stress-test with concrete edge-case scenarios** that force precise boundaries between concepts.
- **Cross-reference with code:** "The code cancels whole Orders, but you said partial cancellation is possible - which is right?"
- **Update `CONTEXT.md` the moment a term is resolved** (don't batch). Create files lazily, only when there is something to write.

**`CONTEXT.md` format** - a glossary and nothing else (no implementation details, not a spec or scratch pad):
```
# <Context name>
<1-2 sentences: what this context is and why it exists>

## Language
**Order**:
A customer's request to purchase one or more products.
_Avoid_: Purchase, transaction
```
Rules: be opinionated - pick one word and list the rest under _Avoid_; definitions 1-2 sentences, saying what it IS; only terms specific to this domain (not general programming concepts); group under subheadings when clusters emerge. Multiple contexts → a root `CONTEXT-MAP.md` listing each context, where it lives, and how they relate (e.g. "Ordering emits OrderPlaced; Fulfillment consumes it").

**ADRs (Architecture Decision Records)** - offer one only when all three hold: (1) hard to reverse, (2) surprising without context, (3) the result of a real trade-off. Location `docs/adr/0001-slug.md`, numbered sequentially. Template: a title plus 1-3 sentences - the context, the decision, and why. Optional only when they add value: Status (proposed / accepted / deprecated / superseded by ADR-NNNN), Considered Options, Consequences.
Worth recording: architectural shape; integration patterns between contexts (events vs synchronous calls); technology choices with lock-in (database, message bus, auth provider); ownership/boundary decisions (including explicit "no"s); deliberate deviations from the obvious path (e.g. raw SQL instead of an ORM because X); constraints invisible in code (compliance, latency contracts); non-obvious rejected alternatives.

---

## 10. API & Interface Design

**Hyrum's Law:** with enough users, every observable behaviour - undocumented quirks, error text, timing, ordering - becomes a contract. Expose deliberately, don't leak internals, plan deprecation at design time. Contract tests alone won't save you.
**One-version rule:** don't make consumers choose between versions; extend rather than fork.

1. **Contract first.** Define typed inputs and outputs (and their error behaviour) before implementing. The types are the documentation. E.g. create → returns the created resource with server fields; list → paginated; get → resource or not-found error; update → partial; delete → idempotent (succeeds if already deleted).
2. **One error strategy everywhere.** Same body shape on every error: `{"error": {"code": "VALIDATION_ERROR", "message": "...", "details": {...}}}`. Status codes: 400 bad input · 401 not authenticated · 403 not authorized · 404 not found · 409 conflict (duplicate, version mismatch) · 422 semantically invalid · 500 server error with no internal details. Don't mix throwing, returning null and returning error objects.
3. **Validate at boundaries, trust inside.** Validate: request handlers, external API responses (always untrusted - shape and content), env/config loading. Don't re-validate between internal functions that share types, in utilities called by validated code, or on data just read from your own DB. After validation, downstream code uses only the parsed, typed value.
4. **Prefer addition over modification.** New fields optional; never change a field's type or remove it in place.
5. **Predictable naming:** plural nouns, no verbs in URLs (`GET /api/tasks`, not `/api/getTasks`); one casing convention for params and fields; booleans `is/has/can`; enum values UPPER_SNAKE.
6. **Resources:** `GET /tasks` (list, filters as query params, e.g. `?status=in_progress&createdAfter=2025-01-01`) · `POST /tasks` · `GET /tasks/{id}` · `PATCH /tasks/{id}` (partial - only provided fields change; PUT needs the whole object) · `DELETE /tasks/{id}` · sub-resources `GET /tasks/{id}/comments`.
7. **Paginate every list endpoint from day one:** request `?page=1&pageSize=20&sortBy=createdAt&sortOrder=desc`; response `{"data": [...], "pagination": {"page", "pageSize", "totalItems", "totalPages"}}` (cursor-based for large or changing data).
8. **Type patterns:** explicit variants (tagged/discriminated unions) instead of optional-field soup; separate input types from output types (outputs include server-generated fields); distinct ID types so a UserId can't be passed where a TaskId is expected.

**Idempotency - honouring the key is where money is lost.** A key you accept but handle carelessly is worse than none: the client now believes retrying is safe.
- **Derive the key from the intent, not the attempt:** stable across retries, different across distinct intents. ✗ new random UUID per attempt (every retry is a new charge) · ✗ `user:amount` (two legitimate $50 charges collapse) · ✗ `order:timestamp`. ✓ client-generated `Idempotency-Key` header reused on retry · ✓ derived from an immutable identifier (`charge:v1:<orderId>`). Never generated by the layer doing the retrying.
- **Claim atomically.** "Check exists, then act, then insert" is a race (two retries both see "not seen"). Insert `{key, state: in_progress, request_hash}` and let a **unique constraint** pick the winner; on unique violation → replay or reject. A store that can't enforce uniqueness in one operation can't back this.
- **Guard the payload:** same key + different body → fail loudly (422 `IDEMPOTENCY_KEY_REUSED`), never replay the first response.
- **In-flight duplicate - choose deliberately:** 409 Conflict (simplest, safest), bounded wait for the result, or 202 + status URL for long work. Never let the second through because the first "seems stuck".
- **Three outcomes, not two:** success, failure, *unknown*. A timeout says nothing about whether the effect applied. Record the intent *before* calling out so a crash leaves evidence to resolve.
- **Retention from the longest retry chain:** keys must outlive every re-delivery path (a DLQ replayed a week later, provider dispute windows). A 24-hour key TTL behind a 7-day DLQ is a duplicate waiting to happen.
- **Queues are at-least-once.** No broker gives exactly-once across a consumer crash. Make processing idempotent. Duplicates spike exactly when a dependency is degraded.

**Red flags:** different response shapes by condition · inconsistent error formats · validation scattered inside instead of at boundaries · breaking field changes · list endpoints without pagination · verbs in URLs · unvalidated third-party responses · SELECT-then-INSERT idempotency · per-attempt keys · same key + different body silently replayed · key retention shorter than the retry path.

**Verification:** typed input/output for every endpoint · single error format · validation at boundaries only · pagination · additive, optional new fields · consistent naming · docs/types committed with the code · state-changing endpoints honour an idempotency key or are documented unsafe to retry · atomic claim with a unique constraint · reused key with different payload fails loudly · deliberate in-flight response · retention outlives the longest retry path.

---

## 11. Security

Treat every external input as hostile, every secret as sacred, every authorization check as mandatory.

### Threat model first (5 minutes)
1. **Map trust boundaries:** HTTP requests, form fields, uploads, webhooks, third-party APIs, message queues, **LLM output** - and "internal-looking" values written by processes you don't control (another process's command line or env, filenames on a shared volume, a path in a job payload). Trust follows who *wrote* a value, not which channel delivered it.
2. **Name the assets:** credentials, PII, payment/financial data, admin actions, money movement.
3. **STRIDE per boundary:** Spoofing (authn, signature verification) · Tampering (integrity checks, parameterized queries, HTTPS) · Repudiation (audit logs of security events) · Information disclosure (encryption, field allowlists, generic errors) · Denial of service (rate limits, input size caps, timeouts) · Elevation of privilege (authorization checks, least privilege).
4. **Write abuse cases next to use cases** - "how would I misuse this?" becomes the first test.
Can't name the trust boundaries → not ready to secure it (OWASP A06 Insecure Design).

### Three tiers
- **Always:** validate external input at the boundary · parameterize every query · encode output (framework auto-escaping) · HTTPS everywhere · hash passwords (bcrypt ≥12 rounds, scrypt, argon2) · security headers · httpOnly + secure + sameSite session cookies · run the package manager's audit against the committed lockfile before every release.
- **Ask a human first:** new or changed auth flows · new categories of sensitive data · new external integrations · CORS changes · upload handlers · rate-limit changes · granting elevated permissions.
- **Never:** commit secrets · log passwords, tokens or full card/account numbers · trust client-side validation · disable security headers for convenience · `eval` or raw-HTML-render user data · store auth tokens in client-accessible storage · expose stack traces or internals to users.

### Controls
- **Injection / XSS / access control:** parameterize every SQL, NoSQL and shell command - never build them from input strings. Encode output; if raw HTML is unavoidable, sanitize with an allowlist sanitizer. **Check authorization on every request for the specific resource** (load it → 404 if missing → 403 if the caller doesn't own/may not act on it), not just authentication (IDOR, OWASP A01).
- **Auth and sessions:** session secret from the environment (fail at startup if missing); cookies httpOnly, secure, sameSite lax/strict, bounded max-age; login rate-limited (~10 attempts / 15 min); password-reset tokens time-limited (≤1 h) and single-use; JWTs validated (signature, expiry, issuer); API keys scoped to least privilege; optional lockout with notification; MFA for sensitive operations.
- **Headers:** `Content-Security-Policy: default-src 'self'` (tighten, never loosen) · `Strict-Transport-Security: max-age=31536000; includeSubDomains` · `X-Content-Type-Options: nosniff` · `X-Frame-Options: DENY` · `Referrer-Policy: strict-origin-when-cross-origin` · `Permissions-Policy` minimal. **CORS:** explicit origin list from config; never `*` with credentials.
- **Responses and errors:** strip sensitive fields (password hashes, reset tokens) before returning; error bodies generic (`{"error": {"code": "INTERNAL_ERROR", "message": "Something went wrong"}}`) - never error messages, stack traces or SQL in responses; internals go to server logs. Fail closed; handle every error path.
- **Input validation:** schema at the boundary - allowlisted shape, lengths, numeric ranges, enums, formats validated with proper libraries; reject with 422 + structured details. Allowlists, not denylists. Validate redirect URLs (open redirects).
- **Uploads:** allowlist MIME types, cap size, verify content (magic bytes) when it matters - the extension proves nothing.
- **SSRF** (webhooks, import-from-URL, proxies, link previews): allowlist scheme (https) and host; resolve **all** DNS records and reject any private/reserved address (loopback, link-local incl. cloud metadata 169.254.169.254, private, unique-local; IPv4 and IPv6); disable redirects. Pre-validation still leaves a DNS-rebinding gap: for high-risk surfaces, connect only to the validated IP (keeping the original hostname for Host/TLS SNI/cert checks) or use a filtering egress proxy.
- **Destructive operations on derived paths** (delete/move/overwrite where the target comes from data, config, a payload or another process): require all three before the call - (1) resolve symlinks first, then check the target is under an **allowlisted root**; (2) it is at least one level **below** that root; (3) **ownership evidence** read before the operation. On refusal, log and stop - never fall back to a broader default path. Limits: an ownership marker inside the tree is self-attestation (the expected owner must come from authenticated state and the marker needs integrity protection); checking a path then acting on the name is a race where untrusted processes can swap an ancestor - operate on descriptors / no-follow, or ensure the hierarchy can't change.
- **Rate limiting:** limit the API generally and auth endpoints strictly. With more than one process, in-memory counters become `limit × instances` (or never fire on serverless) - back the limiter with a shared store (e.g. Redis).
- **Secrets:** from the environment or a secret manager; commit only a placeholder example file; gitignore real env files and key material (`.env`, `.env.local`, `*.pem`, `*.key`). Before committing, scan the staged diff for secret-looking names without printing values: `git diff --cached -i -G'password|secret|api_key|token' --name-only`. **A secret that reaches a remote is compromised: rotate it first, then purge history.**

### Dependencies and supply chain
1. Find the installation boundary (the root that owns the lockfile) and confirm one package manager and one authoritative lockfile there.
2. Block dependency install scripts before their first execution; inspect and approve only the minimum; commit that policy; verify with a clean frozen install (e.g. `npm ci`, `pnpm install --frozen-lockfile`, `yarn install --immutable`).
3. Run the native audit (`npm audit`, `pip-audit`, etc.) against the committed lockfile before every release. Never auto-apply forced fixes; preview, read changelogs, test each upgrade.
4. Audits only match *known* advisories - they don't catch a new malicious or typosquatted package. Review new dependencies, lockfile diffs and script-policy changes for ownership, maintenance, release age, provenance and transitive graph; verify registry signatures where supported.

**Audit triage:** critical/high + reachable in runtime, build, test or deploy paths → fix immediately (update, patch, replace); not reachable (confirmed) → fix soon, not a blocker; no fix available → workaround, replace, or allowlist with a review date. Moderate → next release if reachable in production, backlog if dev-only. Low → regular updates. Document every deferral with a reason and review date.

### Personal data and privacy
- Classify fields as you add them: **non-personal** (aggregates, anonymized counts) - normal handling; **PII** (name, email, IP, device/user IDs) - minimize, access-control, include in export/delete; **sensitive** (health, finance, location, biometrics, government IDs, minors) - stronger basis to collect, stricter access, often encryption + audit logging.
- Collect only against a stated purpose ("might be useful later" is breach scope). Keep PII out of telemetry.
- Set retention up front and actually delete - including backups, caches, search indexes and analytics copies.
- Support data-subject rights where required (export, correct, delete); design schemas so a person's data is findable and erasable. Encrypt PII at rest where regulation requires; encrypt backups.
- Consent gates collection and third-party sharing (analytics, ad or LLM vendors need a data-processing agreement). Make data region a configurable policy.

### AI / LLM features
- Model output is untrusted input: never into `eval`, SQL, a shell, raw HTML or a file path. Parse defensively, validate against a schema, then encode; act only through an allowlist of actions.
- Prompt injection is assumed: text in the context (user messages, fetched pages, documents) can carry instructions; the system prompt is not a security boundary - enforce permissions in code.
- Keep secrets, other tenants' data and the full system prompt out of the context; scope tool permissions; validate every tool argument; confirm destructive actions; cap tokens, request rate and recursion depth; partition RAG embeddings per tenant and validate documents before indexing.

### OWASP Top 10 (2025)
A01 Broken Access Control (incl. SSRF) - authz on every endpoint and resource, allowlist outbound fetches · A02 Security Misconfiguration - headers, minimal permissions, secure defaults · A03 Software Supply Chain Failures - audits, minimal deps, review new packages and install scripts · A04 Cryptographic Failures - HTTPS, strong hashing, no secrets in code · A05 Injection - parameterized queries, validation · A06 Insecure Design - threat modeling · A07 Authentication Failures - rate limiting, session management · A08 Software/Data Integrity Failures - verify updates, signed artifacts, no deserialization of untrusted data · A09 Security Logging and Alerting Failures - log and alert on security events, never log secrets · A10 Mishandling of Exceptional Conditions - fail closed, generic error bodies.

**OWASP LLM Top 10:** LLM01 prompt injection · LLM02 sensitive information disclosure · LLM03 supply chain (vet models, datasets, plugins) · LLM04 data/model poisoning · LLM05 improper output handling · LLM06 excessive agency · LLM07 system prompt leakage · LLM08 vector/embedding weaknesses · LLM09 misinformation (ground with citations, human in the loop) · LLM10 unbounded consumption.

**Rationalizations to reject:** "internal tool, security doesn't matter" · "we'll add security later" (10× harder) · "no one would exploit this" (scanners will) · "the framework handles it" · "it's just a prototype" · "it's only LLM text" · "the audit passed, so it's safe" · "collect it now, might need it" · "we'll handle deletion manually" · "compliance is legal's problem".

**Verification:** no unmitigated reachable critical/high audit findings; lockfile preserved in CI; install scripts gated · no secrets in code or history · input validated at boundaries · destructive path operations resolve symlinks then check root, depth and ownership · authn and authz on every protected endpoint · security headers present · error responses leak nothing · auth rate limiting backed by a shared store · server-side fetches allowlisted · LLM output validated and encoded · personal data classified, minimized, with retention · deletion and export work end-to-end.

---

## 12. Observability

Code you can't observe is code you can't operate. Instrument as you build, like tests.

1. **Define "working" first:** write 2-4 questions on-call will ask (e.g. "What fraction of payments succeed first time vs after retry?", "When a payment fails permanently, why?", "Is the provider slower than usual?"). Every signal must answer one. No questions → you'll log everything and learn nothing.
2. **Pick the signal:** metrics say **that** something is wrong (how often/how fast, cheap, fixed per series) · traces say **where** (time across services, per request, sampled) · logs say **why** (what happened in this case, grows with traffic).
3. **Structured logs:** events, not prose - JSON with a stable event name and machine-readable fields (`{"event": "payment_failed", "payment_id": ..., "provider": "stripe", "error_code": ..., "attempt": 3}`), never string interpolation.
   - Levels: `error` = invariant broken, someone may need to act · `warn` = degraded but handled (retry succeeded, fallback used) · `info` = significant business event · `debug` = diagnostic, off in production.
   - **Correlation ID mandatory:** generate or accept a request ID at the boundary, attach it to every log line, span and outbound call (headers, queue metadata), echo it in the response.
   - **Name the entry point** when several triggers (scheduler, replay endpoint, manual CLI run) write to one log: stamp an `entry_point` field where the run starts and propagate it with the correlation ID - don't infer it downstream.
   - Never log secrets, tokens, passwords or full PII. Allowlist fields; no whole request/response bodies or auth headers. External calls logged with metadata only: endpoint, status, latency, attempt, sanitized IDs.
4. **Metrics:** **RED** (Rate, Errors, Duration) for every endpoint and external dependency; **USE** (Utilization, Saturation, Errors) for resources - queues, pools, hosts; queue depth and processing time for every worker. Latency as a histogram with p50/p95/p99 - never an average. **Cardinality is the failure mode:** labels from small fixed sets only (route template, status class `5xx` not `503`, provider). Never user IDs, tenant IDs, emails, raw URLs, request IDs or error text as labels - those belong in logs and traces. Prefer the vendor-neutral OpenTelemetry API.
5. **Tracing:** OpenTelemetry, initialized at startup before other imports; auto-instrument HTTP, gRPC and DB clients; manual spans only around meaningful units of work, with attributes on-call will filter by; propagate context (W3C `traceparent`) across every HTTP call and queue message; no secrets/PII in span attributes; low head-based sampling by default, keep 100% of errors if tail sampling is available.
6. **Alerting - on symptoms users feel, not causes:** page on error rate > 1% for 5 min, p99 > 2 s, queue age > 10 min; CPU, disk, a pod restart → dashboards, not pages. Every alert: actionable (if "ignore it, it self-heals" → delete it) · links to a runbook · threshold and duration justified by an SLO or history · two severities only: **page** (act now) and **ticket** (this week).
7. **Runbooks** (`docs/runbooks/<alert-name>.md`): at minimum three lines - **Means:** likely causes · **First check:** the first query/command to run · **Escalate to:** who. Add steps only when the first check can't decide. Update the runbook when closing every incident that used it.
8. **Dashboards:** service health (error rate, p99, traffic, saturation), dependency health panel, built to answer the on-call questions; default range 1-6 h.
9. **Verify the telemetry itself:** force an error in staging and find it by correlation ID (fields structured, not `[object Object]`); send test traffic and see metric series with sane labels; follow one request end to end with no broken spans; fire each new alert once (lower the threshold temporarily) and check it reaches the right channel and the runbook link works; diagnose one induced failure from telemetry alone.

**Pre-launch gate:** structured logs flowing to the aggregator · RED metrics on dashboards for every new endpoint and dependency · at least one symptom alert with runbook, test-fired · a request traceable across every service · on-call knows where runbooks are.

**Red flags:** PR adding retries, queues or external calls with no new telemetry · interpolated log strings · no correlation ID · shared log stream with no entry-point field · high-cardinality labels · averages without percentiles · alerts acknowledged daily without action · cause alerts paging while user-facing error rate is unmonitored · secrets or full bodies in logs · "works on my machine" as the only evidence.

**Data jobs:** also emit run ID, window processed, rows in/out/rejected, duration and data freshness (max event time loaded); alert on freshness and volume anomalies.

---

## 13. Backend Performance

**Measure → find the bottleneck → fix one thing → re-measure → keep or revert.** No optimization without a baseline number. Keep only a clear win with tests green; within noise, worse, or a test had to change → revert. One change per measurement; log every attempt (including reverted ones) with before/after numbers.

**Database:**
- No N+1 queries (eager load / join / batch). Bulk operations instead of loops of single calls.
- Every list query paginated with a LIMIT and stable order - never unbounded.
- **Query plans:** capture `EXPLAIN ANALYZE` (or the warehouse profile) *before* the fix as the baseline. Understand any sequential/full scan on a large table (index missing, unusable, or not worth it). Estimated vs actual rows off by >10× → refresh statistics before touching indexes. A Sort node a composite index could absorb is a candidate. Re-check the plan after; an index that didn't change the plan gets reverted.
- **Index strategy:** composite index columns equality first, then range/sort; cover the query shape (filter + sort), not one column; covering indexes for hot reads; don't index low-selectivity columns for their dominant value - a partial index serves the rare value (`WHERE status = 'failed'`); expression index when the query applies a function (`lower(email)`); full-text/trigram for leading-wildcard search; measure write cost on write-heavy tables; drop unused and duplicate indexes.
- **Connection pooling:** one pool per process (not per request/module); `instances × pool max` < database `max_connections`; set a connection timeout so exhaustion fails fast; diagnose exhaustion before resizing (long transactions, leaked or un-awaited clients); serverless/autoscaling → a pooling proxy (pgbouncer, RDS Proxy), not a bigger pool.
- Slow-query logging enabled.

**API:** p95 < 200 ms as a default target; no heavy synchronous computation in request handlers; response compression; health-check endpoint.

**Caching:**
- Cache only what was measured as expensive *and* is re-read far more than written; nothing whose staleness is a correctness bug (balances, permissions, inventory at checkout).
- Patterns: **cache-aside** (default; misses hit origin - needs stampede protection) · **read-through** (load path in one place) · **write-through** (no stale reads after writes; adds write latency) · **write-behind** (write-heavy; data-loss window if the cache dies).
- Cache key includes **every** input the response varies on: tenant, viewer, locale, permissions, feature flags. Never per-user data under a key that doesn't identify the user.
- One invalidation strategy (TTL, event/tag, or versioned keys); staleness window written down.
- **Stampede protection** on hot keys: coalesce concurrent misses into one load (single-flight), a distributed lock, or stale-while-revalidate.
- **Negative caching:** cache "not found" with a shorter TTL; never cache origin *errors*.
- Eviction policy and memory ceiling (an unbounded cache is a memory leak); monitor hit rate.

**Common anti-patterns:** N+1 · unbounded queries · missing indexes · indexing without reading the plan · redundant indexes · pool per request · cache key missing the viewer · unbounded cache · stampede on a hot key · memory leaks (unreleased listeners, refs, intervals). CPU spikes → heavy sync work, regex backtracking. Memory growth → leaked references, unbounded caches, huge payloads.

---

## 14. SQL

### Writing rules
- Select only needed columns - no `SELECT *` in production code or on pay-per-scan warehouses.
- Filter on partition/cluster/sort keys (usually a date) so the engine prunes.
- Qualify every column with a table alias in joins.
- CTEs named for what they contain: base population → entity-level metrics → summary.
- Know each join's grain (1:1, 1:many, many:many) before aggregating; compare row counts before and after joins; use `COUNT(DISTINCT id)` when counting entities through joins.
- NULLs: `NULL = NULL` is not true; `NOT IN (subquery containing NULL)` returns nothing - prefer `NOT EXISTS`; `COUNT(col)` skips NULLs, `COUNT(*)` doesn't; handle NULL join keys explicitly.
- Division: `x / NULLIF(y, 0)` (BigQuery: `SAFE_DIVIDE`).
- Cast explicitly when comparing types; standardize timestamps to one timezone (UTC) before date logic.
- Non-sargable predicates (a function on an indexed/partition column like `WHERE DATE(ts) = ...`, leading-wildcard `LIKE`) defeat indexes and pruning - rewrite as ranges.
- `EXISTS` over `IN` for correlated checks; `UNION ALL` unless you need deduplication.
- Never build SQL by concatenating user input.

### Patterns
```sql
-- Ranking / dedup (add a deterministic tiebreaker to ORDER BY)
ROW_NUMBER() OVER (PARTITION BY entity_id ORDER BY updated_at DESC) AS rn   -- keep rn = 1
RANK() OVER (PARTITION BY category ORDER BY revenue DESC)
DENSE_RANK() OVER (ORDER BY score DESC)
-- Running total / moving average
SUM(revenue) OVER (ORDER BY d ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
AVG(revenue) OVER (ORDER BY d ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)      -- 7-day
-- Previous / next row
LAG(value, 1) OVER (PARTITION BY entity ORDER BY d)
LEAD(value, 1) OVER (PARTITION BY entity ORDER BY d)
-- First / last value (needs the full frame)
FIRST_VALUE(status) OVER (PARTITION BY user_id ORDER BY created_at
  ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING)
-- Share of total
revenue / SUM(revenue) OVER ()                       -- of everything
revenue / SUM(revenue) OVER (PARTITION BY category)  -- of its category
```
- **Cohort retention:** CTE of user → cohort month (`DATE_TRUNC('month', first_activity)`), CTE of user → activity month, LEFT JOIN, then `COUNT(DISTINCT CASE WHEN activity_month = cohort_month + INTERVAL 'N month' THEN user_id END)` per offset, grouped by cohort.
- **Funnel:** per user `MAX(CASE WHEN event = 'step_x' THEN 1 ELSE 0 END)` for each step over a window; then sums per step and conversions `ROUND(100.0 * SUM(step2) / NULLIF(SUM(step1), 0), 1)`.
- **Upsert (Delta/Spark, also Snowflake/BigQuery):** `MERGE INTO target USING source ON target.id = source.id WHEN MATCHED THEN UPDATE SET ... WHEN NOT MATCHED THEN INSERT ...`.

### Dialect cheat sheet
| | Date math | Truncate / extract | Strings & semi-structured | Performance |
|---|---|---|---|---|
| **PostgreSQL** | `d + INTERVAL '7 days'` | `DATE_TRUNC('month', ts)`, `EXTRACT(DOW FROM ts)` (0=Sun), `TO_CHAR(ts,'YYYY-MM-DD')` | `ILIKE`, `~` regex, `SPLIT_PART`; JSON `data->>'key'`, `data#>>'{a,b}'`; arrays `ARRAY_AGG`, `@>` | `EXPLAIN ANALYZE`; indexes on filter/join columns; partial indexes; connection pooling |
| **Snowflake** | `DATEADD(day, 7, d)`, `DATEDIFF(day, a, b)` | `DATE_TRUNC('month', ts)`, `YEAR(ts)`, `DAYOFWEEK(ts)` | `ILIKE`, `REGEXP_LIKE`; VARIANT `data:customer:name::STRING`, `LATERAL FLATTEN(input => col)` | clustering keys (no indexes) and filter on them; right-size the warehouse; `RESULT_SCAN(LAST_QUERY_ID())`; transient tables for staging |
| **BigQuery** | `DATE_ADD(d, INTERVAL 7 DAY)`, `DATE_DIFF(b, a, DAY)`, `TIMESTAMP_DIFF` | `DATE_TRUNC(d, MONTH)`, `TIMESTAMP_TRUNC`, `EXTRACT(DAYOFWEEK ...)` (1=Sun), `FORMAT_DATE` | no `ILIKE` → `LOWER(c) LIKE`; `REGEXP_CONTAINS`; `UNNEST(arr)`, `struct.field`; `SAFE_DIVIDE` | always filter the partition column; clustering; no `SELECT *` (billed per byte); `APPROX_COUNT_DISTINCT`; dry-run cost first; `DECLARE`/`SET` |
| **Redshift** | `DATEADD`, `DATEDIFF`, `GETDATE()` | `DATE_TRUNC`, `DATE_PART('dow', ts)` | `ILIKE`, `SPLIT_PART`, `LISTAGG(c, ', ') WITHIN GROUP (ORDER BY c)` | DISTKEY for co-located joins, SORTKEY for filters; watch DS_BCAST/DS_DIST in `EXPLAIN`; `ANALYZE`/`VACUUM`; late-binding views |
| **Databricks / Spark SQL** | `DATE_ADD(d, 7)`, `DATEDIFF(b, a)`, `ADD_MONTHS` | `DATE_TRUNC('MONTH', ts)`, `TRUNC(d, 'MM')` | Delta time travel `TIMESTAMP AS OF` / `VERSION AS OF`, `DESCRIBE HISTORY`, `MERGE` | `OPTIMIZE` + `ZORDER`; Photon; `CACHE TABLE`; partition by low-cardinality date; avoid small files; broadcast only small tables |

### When a query fails
1. Syntax → dialect differences (`ILIKE` missing in BigQuery; `SAFE_DIVIDE` only in BigQuery).
2. Column not found → check the schema, typos, case sensitivity (quoted identifiers in Postgres).
3. Type mismatch → explicit `CAST(col AS DATE)` / `col::DATE`.
4. Division by zero → `NULLIF(denominator, 0)`.
5. Ambiguous column → qualify with table aliases.
6. GROUP BY error → every non-aggregated column in GROUP BY.

---

## 15. Data Validation (before sharing numbers)

### Workflow
1. **Methodology:** right question (could it be read differently)? right tables and time range? population correctly defined, no unintended exclusions? metrics defined the way stakeholders understand them? fair comparison (same period length, comparable cohorts and contexts)?
2. **Run the QA checklist** below.
3. **Check the pitfalls** below.
4. **Spot-check calculations:** recalculate key numbers independently; subtotals sum to totals; percentages sum to ~100% where expected; YoY/MoM use the right base periods; filters applied consistently across metrics.
5. **Visualizations:** bar charts start at zero; consistent scales across compared charts; titles describe what's shown; no truncated axes, uneven intervals or 3D distortion; could a quick reader be misled?
6. **Narrative:** conclusions supported by the data shown; alternative explanations acknowledged; uncertainty stated; recommendations follow from findings; confidence matches the evidence.
7. **Suggest improvements:** extra analyses, caveats, better framing, missing context.
8. **Verdict:** **Ready to share** · **Share with caveats** (list them) · **Needs revision** (list required changes in priority order).

Report format: overall assessment → methodology review → issues found (High/Medium/Low + impact) → calculation spot-checks (verified / discrepancy) → visualization review → suggested improvements → required caveats for stakeholders.

### QA checklist
- **Data quality:** right sources confirmed · freshness ("as of" date noted) · completeness (no unexpected gaps) · null rates checked and handled (excluded, imputed or flagged) · no double counting from joins or duplicate records · WHERE clauses correct, no unintended exclusions.
- **Calculations:** GROUP BY matches the analysis grain · correct, non-zero denominators · same-length periods, partial periods excluded or noted · correct JOIN types, no many-to-many inflation · metric definitions match stakeholders' · parts sum to the whole (or the overlap is explained).
- **Reasonableness:** plausible magnitudes (no negative revenue, rates within 0-100%) · no unexplained jumps · cross-referenced with known sources (dashboards, finance, prior reports) · right order of magnitude · edge cases (empty segments, zero-activity periods, new entities).
- **Presentation:** charts accurate and labeled · consistent number formatting and precision · titles state the insight and the date range · limitations and assumptions explicit · reproducible by someone else.

### Pitfalls
- **Join explosion:** a many-to-many join multiplies rows. Detect: `SELECT COUNT(*)` before vs after the join (1,000 → 3,500 = problem). Prevent: check counts after every join; confirm the relationship; `COUNT(DISTINCT a.id)` for entities.
- **Survivorship bias:** analysing only what exists today (current users, surviving customers). Ask "who is NOT in this dataset?"
- **Incomplete period comparison:** a partial month/week vs a full one. Compare complete periods or same-number-of-days.
- **Denominator shifting:** the definition of "eligible" or "active" changed between periods. Keep definitions consistent; note any change.
- **Average of averages:** group A 100 users @ $50, group B 10 users @ $200 → not $125 but (100×50 + 10×200)/110 = **$63.64**. Always aggregate from raw data.
- **Timezone mismatches:** UTC events vs local-time dates; different daily cutoffs. Standardize (UTC) and document it.
- **Selection bias in segments:** segments defined by the outcome ("users who completed onboarding retain better"). Define segments by pre-treatment characteristics.
- **Other traps:** Simpson's paradox (trend reverses when aggregated) · correlation presented as causation · small samples · outliers dragging averages (use medians?) · multiple testing / cherry-picking · look-ahead bias (using future information) · cherry-picked time ranges.

### Sanity checks
- Magnitude: user counts vs known MAU/DAU; revenue vs known ARR; conversion between 0 and 100% and matching dashboards; 50%+ MoM growth → suspect data; averages plausible for the distribution; segment percentages sum to ~100%.
- Cross-validate: compute the same metric two ways · trace a few individual records by hand · compare to published benchmarks · reverse-engineer (per-user × users ≈ total) · boundary checks (one day, one user, one category).
- Red flags: >50% period-over-period change with no obvious cause · exact round numbers (filter/default bug) · rates of exactly 0% or 100% · results that perfectly confirm the hypothesis · identical values across periods or segments (query ignoring a dimension).

### Documentation for reproducibility
Every non-trivial analysis records: the question · data sources with table names and "as of" dates · exact definitions of metrics, segments, time period and timezone · methodology steps · assumptions and limitations · key findings with evidence · all SQL with comments · caveats. Reusable code gets a header: purpose, sources, assumptions (e.g. what "active" means, excluded test accounts, UTC), output shape, last validated date and against what. Keep queries in version control; note the data snapshot date; when re-run, document what changed.

---

## 16. Data Pipelines

*(Not in the source skills - general data-engineering practice added for this playbook.)*

- **Idempotent by design:** re-running a job for the same window gives the same result. Use partition overwrite or MERGE/upsert on a business key - never blind append. Test it: run twice, compare.
- **Deterministic windows:** process explicit `[start, end)` intervals passed in as parameters, not "now minus 1 day" computed inside the job. This makes backfills and reruns safe.
- **Late and out-of-order data:** choose the policy explicitly (watermark + allowed lateness, reprocess the last N partitions, or a correction feed). Distinguish event time from processing time.
- **Duplicates:** assume at-least-once input; dedupe on a stable key with a deterministic tiebreaker.
- **Schema drift:** validate the input schema at ingestion; fail loudly on breaking changes (type change, removed column); handle additive columns deliberately; treat your output schema as an API contract (section 10).
- **Quality gates before publishing:** row counts within bounds vs history, null rate on key columns, primary-key uniqueness, referential integrity, accepted values/ranges, freshness. Failing records go to a quarantine table with a reason, not silently dropped.
- **Backfills:** bounded chunks, write to staging and publish atomically, throttle so production jobs aren't starved, reconcile totals against the source afterwards.
- **Atomic publish:** consumers never see half-written output (write → validate → swap/commit).
- **Retries:** safe only because the job is idempotent; retry transient failures with backoff, fail fast on data errors.
- **Tests:** transformations on small fixed fixtures including nulls, duplicates, late rows, empty input and boundary timestamps; one end-to-end run on a sample; an idempotency test.

---

## 17. Deploy, Migrate, Incidents

*(Severity levels and incident tips come from Anthropic's engineering plugin; the rest is general practice added for this playbook.)*

**Deploy checklist:**
- [ ] All changes reviewed and merged; CI green on the exact artifact being deployed.
- [ ] Config and secrets present in the target environment.
- [ ] Database migrations backward compatible with the running code (expand → migrate → contract); rollback tested.
- [ ] Feature flags in the intended state.
- [ ] Consumers notified of any contract change.
- [ ] **Rollback triggers decided before deploying** (e.g. error rate > X% or p99 > Y ms for Z minutes) and rollback steps written down.
- [ ] Dashboards open; watch error rate, latency and job freshness after deploy.

**Breaking changes and migrations:** expand/contract - add the new thing → dual-write or backfill → move readers → verify → remove the old thing in a later release. Deprecate with a timeline, migration guide and usage telemetry; remove only when usage is zero or owners have accepted it. Never change the meaning of an existing column or field in place.

**Incidents:**
- Severity: **SEV1** service down, all users (immediate, all hands) · **SEV2** major feature degraded, many users (within 15 min) · **SEV3** minor feature, some users (within 1 h) · **SEV4** cosmetic/low impact (next business day).
- Mitigate first (rollback, flag off, fail over); root cause second.
- Start writing updates immediately and keep them factual: what we know, what we've done, what's next, when the next update is. No speculation.
- Keep a timeline as you go.
- Blameless postmortem: impact, timeline, root cause (section 4 discipline), what went well/badly, action items with owners and dates. Update the runbook before closing.

**Git hygiene:** small atomic commits whose messages say *why*; one concern per PR; never commit secrets or generated junk.

---

## Credits

Condensed and adapted from these open-source skill collections (keep this notice when copying):

- **superpowers** (systematic-debugging, test-driven-development, verification-before-completion, writing-plans, receiving-code-review) - © 2025 Jesse Vincent - MIT License
- **agent-skills** (code-review-and-quality, api-and-interface-design, security-and-hardening, observability-and-instrumentation) - © 2025 Addy Osmani - MIT License
- **skills-for-real-engineers** (diagnosing-bugs, code-review, domain-modeling, codebase-design) - © 2026 Matt Pocock - MIT License
- **ponytail** - © 2026 DietrichGebert - MIT License
- **knowledge-work-plugins** (data: sql-queries, validate-data; engineering: incident-response, deploy-checklist, testing-strategy) - Anthropic - Apache License 2.0

The MIT License permits use, copying, modification, merging and distribution provided the copyright and permission notices are included; the software is provided "as is", without warranty of any kind.
