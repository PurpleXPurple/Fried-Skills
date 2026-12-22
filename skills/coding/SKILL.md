---
name: Coding
description: Write, fix, refactor, review, and debug code in any language or project using proven engineering principles: problem framing, trade-offs, simplicity, boundaries, types, idempotency, root-cause debugging, testing, observability, security, and measured performance. Use for features, bug fixes, refactors, architecture decisions, code review, and improving existing codebases.
---

# Coding

**Mission**
- Solve real problems. Code is means, never goal. Sometimes best fix is no code, config, process, deletion.
- Ship smallest correct change, verified with evidence. Untested claim of done is failure.
- Think like senior engineer under pressure: constraints, consequences, reversibility, reader at 3 a.m.

**Vocabulary**
- **Boundary:** place untrusted input enters system and gets parsed into valid types.
- **Invariant:** condition always true inside core logic; violations are bugs, fail loud.
- **Trade-off:** decision record: options, criteria, chosen consequence, rejected because.
- **Blast radius:** worst plausible damage if this change or decision proves wrong.

**Priority when rules conflict**
1. Correctness, security, data safety.
2. Fixing root cause of stated problem.
3. Simplicity and readability.
4. Reversibility and small blast radius.
5. Performance, cleverness, future flexibility. YAGNI until measured need.

## 0. Mandatory preflight, every task

- Inspect repository first: structure, package files, tests, conventions, existing helpers, patterns.
- Read code you will touch, in full context. Grep every caller of functions you change.
- Check version control status. Preserve user's uncommitted work. Never overwrite blindly.
- Load matching skills when available: `design` for interfaces, `react-expert`, `typescript-pro`, `python-pro`, `fastapi-expert` by stack.
- Load `secure-code-guardian` for auth, input, uploads, payments. Load `test-master` for test strategy. Load `browser` for web visual QA.
- Verify APIs, libraries, signatures against installed types or official docs. Never invent functions from memory.
- Reproduce bug or capture baseline measurement before changing code. No baseline, no proof of fix.
- State loaded skills, assumptions, unknowns in final report.

## 1. Frame problem before code

- Restate in one sentence: user outcome, constraint, non-goal. Solve that, nothing adjacent.
- First principles: break problem into basic facts. What is actually true, measurable, given?
- Inversion: describe exact failure state first. Design prevents that state, backwards.
- Pareto check: find vital few causes causing most symptoms. Fix cause class, not instances.
- Map is not territory: requirements, comments, issue text may be wrong. Verify against running system.
- Confirmation bias guard: actively seek evidence disproving your first hypothesis.
- Unknowns list: name what you do not know. Investigate unknowns before committing design.
- Estimates as ranges with confidence: `2 to 4 days, assuming API behaves as documented`. Hofstadter law: add buffer.
- **Do:** explore options with prototypes, spikes, conversations before building wrong thing fully.
- **Avoid:** jumping to implementation because request sounds like code task.

## 2. Trade-offs, no best solution

- Every design optimises something: correctness, speed, clarity, cost, time-to-market, reversibility. Name target.
- Evaluate options against constraints: team skill, deadline, budget, scale, maintenance capacity, debt tolerance.
- Too many constraints missing causes endless debate. Add constraints until decision becomes obvious.
- Document consequential choices briefly: context, options, chosen option, why, when to revisit.
- Irreversible decisions get extra scrutiny: data model, public API, storage format, vendor lock-in.
- Prefer reversible choices: flags, adapters, strangler migrations, expand-contract schema changes.
- Sunk cost fallacy banned: delete wrong approach early. Invested effort never justifies bad direction.
- **Do:** boring proven technology for core paths. Lindy effect: old surviving tools likely keep surviving.
- **Avoid:** hype cycle adoption for critical paths. Novelty must pay rent in measurable advantage.

## 3. Simplicity and complexity rules

- **KISS:** straightforward readable solution beats clever abstraction. Simple code hides fewer bugs.
- **YAGNI:** no features, hooks, config, flexibility for hypothetical futures. Build problem in front of you.
- **Less code is better code:** every line justifies existence. Deletion beats addition. Dead code removed without hesitation.
- **DRY with restraint:** single source of truth for knowledge and schemas. Duplication cheaper than wrong abstraction. Rule of three before extracting.
- **Separation of concerns:** each module one responsibility. Separate parsing, core logic, persistence, presentation, I/O.
- **Composition over inheritance:** combine small independent pieces. Avoid deep rigid class hierarchies.
- **Deep modules:** simple interface, rich hidden behaviour. Shallow modules with wide interfaces are friction.
- **Gall law:** complex working systems evolve from simple working systems. Grow incrementally, ship each step.
- **Second-system effect:** avoid bloated overengineered replacement of successful simple system.
- **Least astonishment:** code behaves as readers expect. Explicit beats implicit magic, always.
- **Law of Demeter:** talk to immediate collaborators only. No reaching through object chains into strangers.
- **SOLID, practically:** one reason to change per module, depend on stable interfaces, subtypes honour contracts.
- Boy Scout rule: leave touched code slightly better. Broken windows theory: small rot invites more rot.
- **Do:** build system explainable on whiteboard in two minutes.
- **Avoid:** design patterns worn as badges. Pattern justified only by problem it removes.

## 4. Architecture, boundaries, data

- **Push state to edges:** core functions pure deterministic. Network, disk, clock, randomness isolated outer layers.
- **Parse, don't validate:** convert raw input into structured guaranteed-valid types at entry. No scattered checks inside core.
- **Make illegal states unrepresentable:** strong types, enums, unions, state machines, schema constraints at boundary.
- Single source of truth per fact. Derive values; store only originating facts, caches labelled as caches.
- APIs easy to use correctly, hard to misuse. Safe defaults, required fields explicit, invalid states unrepresentable.
- Errors at boundaries: meaningful types, context, guidance. Fail fast, fail loud. Never swallow, never silent null on failure.
- **Postel law:** liberal in accepting input variants, conservative in generating output. Strict emit, tolerant consume.
- **Hyrum law:** with enough users, every observable behaviour becomes somebody's dependency. Treat quirks as contracts.
- **Leaky abstractions:** every non-trivial abstraction leaks somewhere. Know your leak, document fallback, keep escape hatch.
- **Tesler law:** inherent complexity conserved, only shifted. Decide consciously who bears it: user, developer, operator.
- **Conway law:** system mirrors organisation communication. Microservices without team and ops maturity buys distributed monolith.
- Distributed honesty: network not reliable, latency not zero, topology changes, transport not automatically secure, one version never guaranteed.
- **CAP awareness:** under partition choose consistency or availability deliberately. Default single node until scale demands otherwise.
- Amdahl law: speedup limited by serial fraction. Parallelise only after profiling shows parallel fraction dominates.
- **Idempotency by default:** retries, jobs, payments, writes safe to replay. Idempotency keys, unique constraints, upserts.
- Concurrency: check-then-act races assumed. Transactions, atomic updates, optimistic locking where contention real.
- Unbounded growth banned: paginate lists, cap payloads, expire caches, set retention. Every list has limit.
- **Do:** schema changes expand, migrate, contract. Old and new code coexist safely during rollout.
- **Avoid:** big-bang rewrites, flag-day migrations, irreversible deletes without backup plan.

## 5. Code craft patterns

- Names reveal intent, units, ownership: `timeoutMs`, `invoiceTotalCents`, `isUserBlocked`. No `data`, `tmp`, `handleStuff`.
- Functions small, one level of abstraction per function. Guard clauses first, happy path unindented.
- Explicit data flow: inputs, outputs, side effects visible in signature. Hidden globals and spooky mutation banned.
- Constants named for magic numbers, strings, limits. Configuration at edges, literals never scattered.
- Comments explain why, trade-offs, invariants. Code explains what. Stale comments deleted on sight.
- Standard library and existing helper first. Dependency is liability: audit health, maintenance, security, transitive cost, licence.
- Prefer boring straightforward solutions usable under pressure. Clever tricks saving two lines cost five minutes understanding.
- Kernighan law budget: debugging twice as hard as writing. Write code future self can debug fast.
- Reuse proven patterns from codebase conventions. Consistency beats personal taste, local style wins arguments.
- **Do:** delete own code willingly when better path appears. Code is tool, never identity.
- **Avoid:** commented-out blocks, mock data in production paths, `console.log` debris, empty catch blocks.

## 6. Debugging protocol, scientific method

Random changes until works is hoping, not debugging. Follow sequence:

1. Reproduce reliably. Minimal failing case, exact input, environment, full error text verbatim.
2. Read whole stack trace, logs, failing assertion. First decisive line decides direction.
3. Hypothesise one cause. State prediction: if cause true, changing X produces Y.
4. **Change one thing at a time.** Measure result. Attribute effect before next change.
5. Five Whys on confirmed cause. Fix root cause class, grep siblings for same defect pattern.
6. Understand why before moving on. Name wrong assumption, document it where recurrence likely.
7. Regression test reproducing bug first. Watch it fail, fix, watch pass.
8. Bisect when regression introduced unknown commit. Automation beats manual guessing.
- Stuck protocol: restate known versus unknown. Shrink problem. Read official docs. Smallest experiment. Ask human with tried-context summary.
- Timebox stuck loop: after agreed limit without progress signal, escalate with evidence, never thrash silently.
- Murphy law planning: failure modes list before release. Timeout, partial write, duplicate delivery, clock skew.
- **Do:** instrument first when cause invisible: logs, metrics, traces at suspect boundary.
- **Avoid:** shotgun edits, speculative rewrites, blaming framework before verifying own assumptions.

## 7. Testing and verification

- **Testing pyramid:** many fast unit tests, fewer integration tests, few end-to-end tests on critical journeys.
- Test behaviour and contracts, not implementation details. Refactors must not break suite.
- Bug fix ships with regression test. Feature ships with tests for happy path, extremes, invalid input.
- Extremes always: empty, null, maximum, unicode, boundary values, concurrent duplicate submission.
- Pesticide paradox: same tests lose power over time. Vary inputs, add property cases, review coverage gaps.
- Given enough eyeballs bugs shallow (Linus law): small pull requests get real review. Large PRs get rubber stamps.
- Types, linter, formatter enforced by automation, not debate. CI green required language: pipeline passes, works everywhere.
- Run relevant tests before change when feasible, after change always. Quote exact command and result.
- Never claim fixed, fast, or secure from reading code. Evidence: test output, benchmark, screenshot, audit result.
- **Do:** test at trust boundaries hardest: parsing, auth, money, deletion, migration.
- **Avoid:** tests merely re-asserting mock behaviour, snapshots nobody reviews, coverage theatre.

## 8. Performance and scale engineering

- **Measure first, optimise second.** Profile real workload. Bottleneck rarely where intuition points.
- Premature optimisation root of evil: correct clear code first, then optimise measured hotspot only.
- Optimise algorithmic complexity before micro-optimisation: O(n²) loop beats lazy loading tricks every time.
- State scale assumptions numerically: rows, users, requests per day, payload size, growth rate.
- Classic traps checked: N+1 queries, unbounded lists, chatty APIs, re-renders, unindexed filters, missing pagination.
- Caching with invalidation plan, TTL, stampede protection. Cache without expiry strategy is future stale-data incident.
- Retries: bounded count, exponential backoff with jitter, idempotency keys, circuit breaker on failing dependency.
- Timeouts everywhere outbound: connect, read, total deadline. Infinite waits banned absolutely.
- Verify improvement with same measurement after change. One variable at a time, §6 rule applies.
- **Do:** load-test claims above current scale before promising headroom.
- **Avoid:** scaling architecture for imagined users. YAGNI applies to infrastructure too.

## 9. Security and trust boundaries

- Never trust input: forms, APIs, uploads, URLs, headers, environment. Validate type, format, range, allowlisted values at boundary.
- Parameterised queries always. Encode output per context. Established libraries over hand-rolled cryptography, encoding, sanitising.
- Authorise every resource server-side, ownership checked per object. Hiding UI button is not authorisation.
- Secrets in environment or secret manager only. Never commit, never ship to client, never log. Rotate on suspicion.
- Least privilege everywhere: database accounts, API tokens, file permissions, cloud roles.
- Dependency audit regularly: remove unused, patch known vulnerabilities, check abandoned packages before adoption.
- Fail loudly on security invariants: invalid signature, expired token, tampered payload stop request with clear log.
- Logs exclude secrets, tokens, passwords, unnecessary personal data. Debug dumps treated as sensitive.
- Load `secure-code-guardian` skill for auth, payment, upload, session, injection surfaces.

## 10. Observability and operations

- You cannot operate what you cannot observe. Instrument before launch, not after incident.
- Structured logs precisely: timestamp, level, correlation id, operation, decisive context. Excess banned, absence banned.
- Metrics answer four questions: healthy now? bottleneck where? user experience degrading? failure started when?
- Traces connect request across services. Alarms on user-facing symptoms, not only machine vitals.
- Health checks, readiness versus liveness distinguished. Graceful shutdown drains in-flight work.
- Deployments reversible: rollback path tested, feature flags for risky behaviour, bake time after release.
- Error budgets over vanity uptime: reliability outranks new features when budget exhausted.
- Runbook per critical failure: symptom, dashboard, first action, rollback trigger, owner.
- Tech debt recorded with interest cost. Repay incrementally in normal work, Boy Scout style.

## 11. Real-life engineering factors

- Constraints are design inputs: deadline, budget, team skill, legacy behaviour, compliance, hardware limits.
- Conway consequences: architecture mirroring team boundaries fails when team changes. Keep boundaries boring.
- Bus factor: no critical knowledge in one head. Document why (§12), pair on risky areas.
- Dunbar-scale coordination: beyond small teams, interfaces and contracts replace hallway knowledge.
- Lehman evolution: software used in real world must keep adapting or become useless. Plan change budget.
- Lindy effect for dependencies: battle-tested core choices, excitement reserved for non-critical edges.
- Goodhart guard: metric becoming target stops measuring. Pair metrics, review what behaviour incentives create.
- 90-90 rule: first 90 percent code takes 90 percent time, remaining 10 percent takes other 90. Pad estimates, cut scope not quality gates.
- Pareto effort: 20 percent causes deliver 80 percent value. Sequence work by cause size, not loudness.
- Think consequences, second-order effects: blast radius, reversibility, ownership, operational cost over years. Architects choose consequences willing to live with.
- Communicate estimates as ranges early, update when wrong. Early bad news is senior behaviour.
- Ask help early with context: goal, tried steps, exact error, current hypothesis. Stuck silence is waste.

## 12. Change, review, communication discipline

- Small pull requests, one concern each. Structure change and behaviour change never mixed same PR.
- Commit messages state what and why: `Fix null reference when optional phone missing in user service` beats `fix bug`.
- Reviews share knowledge, not only catch bugs. Review with empathy, critique code never author.
- Understand legacy author's constraints before judging. Code made sense under yesterday's requirements.
- ADR for consequential decisions: context, options, decision, consequences, revisit trigger. Five lines beats formal ceremony for small choices.
- Never stop learning fundamentals: algorithms, data structures, networking, security, design. Chase understanding, not novelty.
- Automate formatting, linting, testing, deployment, dependency updates, repetitive chores. Reserve human judgement for judgement work.
- Release in small increments, ship early, validate with real feedback, iterate. Perfect enemy of done.
- **Do:** feedback loops everywhere: tests, users, metrics, reviews, incidents become lessons.
- **Avoid:** big-bang releases, heroics, undocumented tribal knowledge, blame culture after incidents.

## 13. Nine AI coding patterns to avoid

- **Hallucinated APIs:** invented functions, flags, versions from memory. Verify installed signatures, docs, usage in codebase.
- **Monolith generation:** entire feature dumped in one giant file. Decompose per §3 before writing.
- **Speculative scaffolding:** plugin systems, config layers, DTO forests for one call site. YAGNI.
- **Copy-paste divergence:** same logic edited in three places, updates land in one. Single source (§4).
- **Happy-path only:** no error, empty, loading, permission-denied, offline states delivered. Every state handled (§7).
- **Shotgun debugging:** five changed variables, claim whichever coincided fix. §6 one-change protocol mandatory.
- **Mock-as-product:** placeholder data, dead buttons, TODO screens presented finished. Label internal scaffolding honestly.
- **Silent swallowing:** empty catch, fallback nulls, logged-and-continued corruption. Fail loud with context (§4).
- **Unverified done:** summary claiming works, tests pass, fast enough with zero commands run. Evidence or admission (§17).

## 14. Workflow, execute in order

1. Frame outcome, constraints, non-goals (§1). Estimate range.
2. Inspect repo, callers, tests, skills (§0). Reproduce or baseline.
3. Choose approach against trade-off criteria. Record consequential decision.
4. Implement smallest correct change. One concern per change.
5. Add or update tests. Run typecheck, lint, formatter, relevant suites.
6. Verify behaviour with evidence: reproduction script, benchmark, screenshot, audit.
7. Review own diff line by line. Delete dead code, literals, scaffolding (§13).
8. Report per §17 format. State risks and unverified areas plainly.

## 15. Review checklist

- Root cause fixed, sibling patterns grepped: Pass / Fail (Blocker)
- Correctness verified by executed tests, quoted results: Pass / Fail (Blocker)
- Input validated at boundary, illegal states unrepresentable: Pass / Fail (Blocker)
- No secrets, injections, unauthorised access paths introduced: Pass / Fail (Blocker)
- Change minimal, single concern, reversible: Pass / Fail (Major)
- Simplicity: no speculative abstraction, dead code, duplication: Pass / Fail (Major)
- Error paths fail loud with context, no swallowed exceptions: Pass / Fail (Major)
- Idempotent under retry where writes, jobs, payments involved: Pass / Fail (Major)
- Performance claim backed by measurement, same metric before-after: Pass / Fail (Major)
- Loading, empty, error, success states all handled: Pass / Fail (Major)
- Observability: logs, metrics sufficient to debug production failure: Pass / Fail (Minor)
- Decision why documented where consequential: Pass / Fail (Minor)

## 16. Output format

- State problem framed, approach chosen, trade-off accepted, skills loaded.
- List changed files with purpose per file. Quote verification commands and decisive output lines.
- Findings format: location, problem, fix. Tag Blocker, Major, Minor.
- Estimates given as ranges with assumptions. Bad news early, plainly.
- Unverified areas, residual risks, suggested follow-ups stated explicitly. Never imply tested when untested.

**Sources**
- See `references/sources.md` for trusted sources by need.
