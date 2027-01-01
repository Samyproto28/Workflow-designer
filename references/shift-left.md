# Shift-left guardrails

The mechanism every runbook above Quick embeds. **Shift-left is a property of the loop, not a location called "earlier in CI".** A guardrail is an error class with a proven enforcer at the earliest **station** where it can correct the agent, mirrored by a binding check the project trusts. Turn a correction into that control, prove it bites, register it, and keep the harness alive by measuring and retiring it.

This file is the single home for the mechanism. `control-plane.md` owns risk rows and control selection, `tiers.md` owns tiers and modifiers, `workflow-template.md` owns where the runbook carries each piece, `prompt-recipes.md` owns the prompts (R15, R29, R30, R35, R36, R37, R38, R39, R40), and `update-mode.md` owns the Update procedure that carries a rail through a change.

Build the rail in two stages and finish it when risk goes live:

- **Loop rail (R15)** makes self-correction real: canonical gate with fast, full and CI scopes, receipts, station budgets, tested hooks, the registry schema and one proven seed rule, protected paths and a minimal agent guide. It has no CI merge authority, dev-eval runner, risk blocks or close ceremony.
- **Trust rail (R38)** makes the result mergeable: required check bound to the SHA and branch protection where a remote exists, integrity and protected/test-change checks, workflow hardening, dev-eval runner for existing prose, this slice's pre-build risk blocks, re-verified hooks and, only when a runnable user-visible flow already exists at Trust, the behaviour harness.
- **Triggered blocks** are built by the slice that first makes their risk live; the runbook carries a due-block table (block, trigger, due slice, built by). Pre-build blocks come from a scoped R38 at that slice's planning→build boundary; blocks that need built code or evidence (formal via R25, product evals via R28, behaviour harness via R21) are built in the slice at the point that code or flow exists. A block that no in-scope slice triggers is not debt.

Quick has no rail and keeps the reflexes only (`tiers.md`). When the baseline already provides every Loop item, R15 is not placed and the recorded baseline reuse stands as the Loop exit evidence; R38 still runs, records what it reuses and builds only the missing Trust items. Feature builds Loop and a compact Trust (under Unattended, R36 runs right after R38 and before build); Program and Product build the full Trust, close the foundation rail at its slug, and close every slice with it. Brownfield audits existing controls and reuses them; only gaps are built. **The ladder says what catches the class; the loop says when the agent meets it. Change one axis at a time.**

## Promotion ladder

Prefer the highest-leverage control that fits and stop at the **first rung that catches the class**. A rung counts only when the check is deterministic, fails for the right reason, and the agent can run it alone.

| # | Rung | What it is | Proof it bites |
|---|---|---|---|
| 1 | **Eliminate the class** | Change architecture, API or domain types so the error cannot be expressed; delete the legacy API, dead code and workaround comments. | Negative type test or boundary check; the pattern cannot be written. |
| 2 | **Type / compiler** | Strict typecheck; discriminated unions with exhaustive switches; branded IDs; parse and validate external input once at each boundary. | Fixture that fails to compile (for example a negative type test kept outside the product build). |
| 3 | **Lint** | A project or standard lint rule at error severity; the diagnostic names the supported path; rules target path or type, not names. | Violation fixture red with the rule ID and expected message; allowed fixture green; one per claimed variant (alias, namespace, re-export). |
| 4 | **Guardrail script** | A check over files, dependency graph or diff that lint cannot express: import or architecture boundaries, protected paths, test tampering, registry sync, prose budgets, workflow lint. | Violation tree or diff red with the rule ID; allowed green; the script is the one the gate runs. |
| 5 | **Test** | Integration or E2E at seams, behavior, property or fuzz, contract, golden or approval, architecture, model-based with a fake clock, differential, negative or security test; targeted mutation on critical modules and changed lines. | Fails on the parent commit or a mutant without the fix, passes with it. |
| 6 | **Formal verification** | Model, harness and properties for a few costly invariants tests reach poorly: write paths, permissions, one-open-resource limits, idempotency, quota or ledger non-negativity, state machines with retries. | A broken-variant run makes the checker fail; maintenance run green; never weaken a property. |
| 7 | **Runtime assertion** | Fail-closed boundary validation, exhaustive variant checks, cheap domain invariants, kill switches and caps. | Negative test with fake or invalid input triggers the assertion; an assertion never seen failing in a test is dead code. |
| 8 | **Soft rule / judgment** | `CONSTRAINTS.md` (`C-NN`) or review, only for judgment no check can decide; last resort. | 3–5 saved dev-eval cases (R29); never counted as hard coverage. |

Ladder rules:

- **Stop at the first rung that works.** Remove lower-rung scaffolding the higher rung makes redundant. If a type eliminates the class, add no lint, test or prose.
- **The diagnostic is documentation:** name the rule ID (`GR-NNN`) and the supported path ("use the clock from `src/clock.ts`"), not just "forbidden".
- **Rules go by path or type, not by name.** Any claimed variant gets its own fixture.
- **No free inline disables:** one exception mechanism only.
- **A rule starts green on the whole repo.** Fix existing violations in the same change, or register a ratchet with owner and deadline; a rule ignored or mass-excluded on day one gets retired.
- **Hard vs soft is explicit.** Hard puts the gate or a required check red; soft depends on memory, is evaluated with dev evals, and is never reported as enforced.
- **Declare what a rule does not catch** in `notEnforced`.

## Stations and the inner-loop contract

The ladder chooses the kind of control; the **station** chooses when the agent meets it, who repairs it and how binding it is. One rung and one binding station; mirror the same enforcer earlier rather than changing the rung; change one axis at a time.

| Station | Fires and typical controls | Authority | Latency budget (proposed default) | Repair owner |
|---|---|---|---|---|
| **edit** | As a file changes (PostToolUse hook or IDE): type, lint, format, fast boundary check | Advisory to merge; agent fixes in-turn | ≤5 s per changed file | Agent |
| **turn** | Before the turn ends (Stop hook or end-of-task): `gate:fast` on changed scope, changed tests | Blocks the stop where the host supports fail-closed blocking; otherwise required pre-flight | ≤90 s | Agent, capped |
| **commit** | Pre-commit `gate:fast`; pre-push full `gate` | Auxiliary, human-bypassable; binding on the agent workflow, never merge authority | ≤90 s pre-commit; full-run budget pre-push | Agent |
| **pr** | PR CI `gate:ci --scope=changed\|full`; merge queue and main full run; required check bound to the SHA; integrity checks | Binding: required check bound to the SHA | ≤10 min p95 for the PR gate | Agent to the CI cap, then human |
| **live** | Runtime assertions, kill switches, caps, canary, SLOs | Binding on deploy; human on-call | Per operational SLO | Human on-call |
| **sweep** | Nightly or periodic: extended mutation, formal maintenance, drift, dependency and health scans, harness audit (R39) | Advisory unless a release gate names it | No PR budget | Human owner |

Placement rules:

- **One rung, earliest fitting station.** Choose the highest-leverage rung that catches the class, then place the enforcer at the earliest station where it is deterministic, fits the station budget and the agent can run it alone. Mirror the same enforcer earlier and at the binding station; no hook-only second implementation.
- **Authority does not move.** A hard rule's binding check is the required gate or live check named in `enforcedBy`. Hooks and agent-run commands shorten repair distance; they never replace the gate. A rule whose only enforcer is a bypassable local hook is not `enforced`.
- **Late-only placement is recorded; wrong placement is a finding.** If clean-checkout, branch protection or integrity forces `pr`, record why in R14 or close evidence. A rule firing only in CI when it could run at `turn` is misplaced; a check that fires constantly at `edit` has a diagnostic or guide problem. Station budgets live on the station and gate, never per rule. A check slower than its station budget is a stage bug: trim its scope or move it to a station with the budget for it.
- **Registry wiring is checked.** `enforced` and `ratchet` rows carry `station`; `enforcedBy` still names the binding phase or check. The registry check verifies that `edit`, `turn` and `commit` phases exist in `gate:fast`, a `live` rule has a negative test, and a `sweep` rule has a runner.

Inner-loop contract (must-have for Feature and above):

1. **One enforcer, many stations.** Hooks and pre-flight commands call the canonical gate's fast subcommand; no hook-local duplicate.
2. **Diagnostic contract.** A violation prints the rule ID (`GR-NNN`), file and line, a one-line class, the supported path or fix command, and at most one example. Deduplicate by rule and file; cap at the top 10 findings (proposed default) with the total count and a command for full output; no raw dumps. Rule text is generated from the registry; guides, skills and prompts whose wording changes agent behavior trigger R29.
3. **Three outcomes.** A phase ends `pass`, `violation` or `checker-error`. The phase adapter declares its violation signal (for example parsed diagnostics with known rule IDs). Unknown non-zero, missing binary, crash, timeout or unparsable report is `checker-error`, never pass or an ordinary violation. The top-level gate is red, prints `checker-error` separately and records it in the receipt; it dominates the result label.
4. **Hooks fail closed where the host allows; declare the limit where it does not.** Verify the host's actual semantics each run (for example Claude Code Stop blocks with exit 2 and feeds stderr to the model; exit 1 can finish the turn; use `onFailure: block` where supported). If the host cannot block, record the `notEnforced` limit and rely on `gate:fast` and `gate`; never call the hook enforced. A crash is never a pass.
5. **Bounded repair.** Proposed defaults: 3 repair attempts on the same failing rule signature per task, then release the stop with an explicit unresolved blocker report (rule IDs, attempts, evidence, next move) and a candidate row; 2 CI repair rounds after the first red, then stop pushing and escalate with evidence. Keep the counter gitignored. State the cap in the agent instruction; host caps are safety nets.
6. **Hooks are the loop, never authority.** Merge authority is the SHA-bound required hosted check, or the documented local gate plus human approval when there is no remote. Hook configs, agent settings, hook scripts, deny settings, sandbox settings and gate adapters are protected paths. Hooks are tested (item 7).
7. **Hooks and checkers are tested.** Hook self-tests cover block, allow, crash, timeout, missing tool and repair-cap release. Checker self-proof forces the enforcer to crash, time out or return malformed output and proves `checker-error` is red and fail-closed. R36 disables the hook config and confirms the gate still catches the violation.
8. **Irreversible actions.** Deny rules plus sandbox cover force-push, hard reset, publish, deleting data and reading `.env`; permission prompts are not safety controls.
9. **Guides vs checks.** Checks enforce; guides steer; only checks count as coverage. See "Guides, prose, exceptions, quarantine, pruning".
10. **Accountability.** Humans own constraints, sampling, audit and ownership; the agent owns the inner loop. Every gate, budget, exception and retirement has one named human owner. Evidence crosses the boundary; the agent never merges, approves its own protected change or holds admin credentials.

Review depth: docs and copy rely on checks plus spot checks; ordinary product changes get one accountable human; High-risk gets two where a team exists, and a solo project records the single-human limit in §11 (and in the threat model when R11 runs). Permission prompts are not controls.

## When to escalate

Escalate and promote the class up the ladder when:

- It happened **twice** (two changes, commits, review comments, reopened tickets or red verify runs; same pattern, not same symptom). Promote in the change that fixes the second, or open immediate debt with owner and due phase.
- It happened **once but cost or risk is high**: security, money or quotas, data loss, external writes, leaked data, or a broken formal guarantee. Do not wait for the second.
- Several agents or tickets make the same mistake, or the correction took several review rounds.
- A rule was already written (`CONSTRAINTS.md`, `AGENTS.md`, a skill, a review instruction) and it still happened: a **repeat**. Fix enforcement, not prose.
- An existing green check missed the bug: a **check bug**. Add the fixture that reproduces the escape and fix the check first; fix the code in the same change.
- The check is too slow for its station, or a rule fires only in CI when it could run at `turn`: a stage bug. Trim its scope or move it to a station with the budget for it; keep the budget on the station.

Route the correction before adding a rule: missing context → pointer, doc or skill; instruction gap → prompt or skill; workflow gap → playbook; failure class → check, or a measured guide beside a check. A new rule records `origin` as that incident, correction, review or ticket.

Do not escalate when:

- It is a low-impact one-off unlikely to repeat, or genuine judgment. Fix the change; leave a `candidate` row with its reason. If it returns, it is a confirmed class.
- The only signal is a low hit count. A rare high-severity rule may never fire and still be right; R39 asks about exposure, not hits.
- The higher rung costs more than the risk, the cause was missing context (fix the pointer or skill), or an existing check already covers it (improve its message or cite its ID).

**Trigger:** any correction to an agent — human review comment, code review, interrogation, red verify, red gate or CI, a bug, a chat correction. Record a `candidate` row with `source` and `errorClass`; if the registry is protected, propose the row in the change. Embed this request in the runbook: "Fix this and shift left: what would have caught it earlier? Add it and show me it fails without your fix."

## Proof: no check exists until seen failing

For every rule promoted to hard, in the same change:

1. **Violation fixture** reproducing the past mistake, minimal and synthetic (no secrets, no client data).
2. **Allowed fixtures:** at least one per variant the rule claims to catch, and one for the preferred fix; if the preferred fix fails, the rule is wrong.
3. **Meta-test with the real enforcer:** runs the rule as wired in the gate (never a copy) against the violation fixture (red with the rule ID and diagnostic), the allowed fixtures (green) and the clean tree (green). Anti-tautology: if the enforcer is unregistered from the gate, the registry check fails because the rule points to a phase that does not exist. **Checker self-proof:** a case forces the enforcer to crash, time out or return malformed output and asserts the phase is `checker-error` and the gate is red, never green and never an ordinary violation.
4. **Proof without the fix:** the check is red on the parent commit or a mutant that reverts the fix, and green with the fix; the output is saved.
5. **Whole-repo baseline:** green on the whole tree, or a ratchet with owner and deadline.
6. Only then mark the rule `enforced`, add its phase to the gate at its earliest station, record `station`, `retireWhen`, `origin` and `reviewBy`, and save the output under `{evidence_dir}/guardrails/` (R15 for the seed rule, R30 for later promotions, R37 for an in-place fix). A fixture that stays green means the check checks nothing or the fixture does not reproduce the error.

Also prove the harness, not only the rule:

- **Hook self-tests:** block, allow, crash, timeout, missing tool and repair-cap release; verify the host's real exit semantics each run; save the output under `{evidence_dir}/guardrails/hooks.md`. R36 disables the hook config and confirms the gate still catches the violation.
- **Two-sided evals:** every guard, rule and eval case has an allowed case and a violation case where behavior should and should not occur; one-sided evals are forbidden.
- **Mutation criterion:** targeted mutation on critical modules and changed lines; each surviving mutant on a changed critical line is killed or recorded with an owner as equivalent or untestable. No global mutation score. Coverage is not effectiveness.
- **Approved fixtures:** high-risk acceptance and property tests, and approval goldens, come from the spec in protected paths and are human-owned; the agent never regenerates them to get green.
- **Harness eval:** at a model or harness upgrade, and for contested controls at other R39 triggers, run the frozen set of 10–20 saved real failures at `evals/harness/failures/` (growing after incidents; R39 seeds it on first absence and adds new failures in its protected diff), before and after, removing one control at a time, to see what carries weight. Not every slice.
- **Behaviour evidence:** screenshots or video, logs, receipts and verify or formal output; a verified manual flow becomes a deterministic smoke or acceptance test.

## Registry and states

Single source: `guardrails/registry.json` (default path; the runbook names the project's real one) validated by a schema. The top level carries `schemaVersion: 2`. `GUARDRAILS.md` is generated from it, never hand-edited, and the registry check fails on drift. A registry without `schemaVersion` 2 is migrated by R40 in one human-approved protected diff, never silently rebuilt. Hard rule IDs are `GR-NNN`; soft rules are `C-NN`, each linked to a `not-enforced` row and to its line in `CONSTRAINTS.md`. `/correct` mines the `candidate` rows at every close.

`origin` is the incident, correction, review or ticket that caused the rule. `retireWhen` is the condition under which the rule should be re-examined or removed. `reviewBy` is the next human look; **an overdue `reviewBy` is registry-red**, like an expired exception. `station` is the required placement from the table above.

| State | Meaning | Minimum fields | Registry check validates |
|---|---|---|---|
| `candidate` | Correction observed, not a rule yet. | `source`, `errorClass`, `occurrences`, `reason`. | Source and class present. |
| `enforced` | Check wired into the gate with proof. | `id`, `title` (one line), `errorClass`, `rung` (1–8), `state`, `station`, `enforcedBy` (binding gate phase or command), `where`, `fixtures[]`, `proof` (commit or run plus evidence), `notEnforced`, `origin`, `owner`, `since`, `reviewBy`, `retireWhen`, `whyNotHigher`. | `schemaVersion` 2; station is valid and wired (edit/turn/commit in `gate:fast`, live has a negative test, sweep has a runner); fixtures exist; proof recorded; the enforcer is registered in the gate it names; `reviewBy` not overdue; `retireWhen` present. |
| `ratchet` | Versioned baseline that may only go down: fails if the count grows or a new occurrence appears in changed lines; at deadline it must be zero. | `enforced` fields plus `baseline`, `owner`, `deadline`. | Baseline in sync; not expired; station and `retireWhen` present. |
| `not-enforced` | Judgment rule no check can decide today. | `id` (`C-NN`), `whyNotCheck`, `evaluatesWith` (dev-eval case or review), `replacedBy` (the check that would replace it), `owner`, `reviewBy`, `retireWhen`. | Row exists; `reviewBy` not overdue; the matching `CONSTRAINTS.md` line and its evaluation exist. |
| `debt` | Check identified and not built. | `owner`, `duePhase` or `dueSlice`, `trigger`. | Overdue without recorded human approval fails. |
| `retired` | Rule no longer applies (class eliminated, covered by a higher rung, or measured no-effect ablation). | `retiredAt`, `retiredWhy` (audit or incident reference), `replacedBy` when applicable. | Check, fixtures, row and covered prose are deleted. |

The registry check (the §7 Purpose row `guardrails:check`) runs in the gate and validates: `schemaVersion` 2; schema and station wiring; generated doc in sync; fixtures, proof and `retireWhen` for every `enforced` and `ratchet` row; no expired or overdue exception, quarantine, ratchet, debt or **`reviewBy`**; prose budgets; every `C-NN` in `CONSTRAINTS.md` exists in the registry with an evaluation and a `retireWhen`. `guardrails:test` (the §7 Purpose row) runs the registry's fixture and meta-test suite without the full gate: the violation and allowed fixtures, the checker-error case and the hook self-tests. The gate summary prints the lines below and `guardrails:health` is the §7 Purpose row that reads the receipt window.

Gate summary lines (exact labels are the runbook's to localize; content is fixed):

- `gate: result=<pass|violation|checker-error> scope=<changed|full> sha=<sha> duration=<ms>`
- `rules: hard=<n>/<budget> soft=<n> withoutFixtures=<must be 0> guideLines=<n>/<budget>`
- `lifecycle: exceptions=<n> quarantine=<n> overdueReviews=<n> overdueDebt=<n>`
- `checkerErrors: <n>`
- `stations: edit=<ms>/<budget> turn=<ms>/<budget> commit=<ms>/<budget> pr=<ms>/<budget>`

Rule-count and latency overage is printed and triggers review (R30/R39 or retro), never a silent pass and never a merge block; prose over budget stays gate-red.

## Harness health

Receipts are the telemetry; no dashboard or service. Each phase records `status`, `durationMs` and optional `ruleHits: [{id, count}]`; top-level `result` adds `checker-error`. Enforcers map diagnostics to registry IDs and report counts; rules without telemetry are **unmeasured**, never assumed never-fired. No code or payloads. No committed health file is required: receipts are the source of truth.

`guardrails:health` (a §7 Purpose row command, created in R15) reads the local receipt window and CI artifacts and reports per rule: hits, last fired, unmeasured; exception use; durations against station budgets; active hard-rule count and prose bytes or lines; overdue reviews. Its default window is receipts since the last R39 audit or the last 20 receipts, whichever is shorter (proposed default approved in the spec). It writes no file and blocks no merge by itself; the registry check blocks on overdue `reviewBy`, expiry and prose budget.

Budgets are proposed defaults the project spec approves; the gate records them in the receipt or summary:

| Budget | Proposed default | When exceeded |
|---|---|---|
| `edit` station | ≤5 s per changed file | Stage bug: trim its scope or move it to a station with the budget for it; latency overage triggers review |
| `turn` station (`gate:fast`) | ≤90 s | Same |
| `commit` pre-commit (`gate:fast`) | ≤90 s | Same |
| `commit` pre-push (`gate`) | Full-run budget | Same |
| `pr` gate | ≤10 min p95 | Same |
| Active hard rules | 40 | Review at R30 or R39; not a merge block |
| `AGENTS.md` | ≤100 lines | Red at the registry check |
| `CONSTRAINTS.md` | Project budget approved in the spec | Red at the registry check |
| Diagnostics | Top 10 findings per run | Total count and full-output command shown |
| Repair attempts | 3 per failing rule signature per task | Release stop with unresolved report and candidate row |
| CI repair rounds | 2 after the first red | Stop pushing and escalate with evidence |
| Harness eval set | 10–20 saved real failures at `evals/harness/failures/`, growing | Full run at model or harness upgrades; contested controls at other R39 triggers |

**R39 — Harness health audit** runs at a model or agent-harness upgrade, hardening or release, an overdue-review cluster (proposed default: two or more overdue at a close, or any overdue at hardening or release), a budget overrun, a retro finding stale controls, and Update mode on a model or harness change. It reads the registry, exceptions, receipts and CI artifacts, and corrections; reports per rule hits, last fired, exception use, checker errors, cost, `retireWhen` status and disposition (`keep`, `tighten`, `widen`, `move earlier`, `retire`); separates **invariants** (correctness and security guards that stay regardless of model capability) from **scaffolds** (guides, workarounds and checks compensating for model behavior); and after an upgrade re-runs saved dev-eval cases (or records that the dev-eval runner is still deferred) and the frozen harness eval at `evals/harness/failures/`, re-earning every scaffold.

- **Never-fired is a question.** Check exposure, run a removal probe where affordable, or record the owner's rationale. A rare high-severity rule may stay with its rationale in `retireWhen`.
- **Frequent firing** points to a weak guide, diagnostic or architecture; fix that before adding exceptions.
- **Retire only** on class elimination, coverage by a higher rung, or measured no-effect ablation; never on low hits for a high-severity rare rule. `retired` removes the check, fixtures, row and covered prose; `retiredWhy` cites the audit or incident.
- R39 writes `{evidence_dir}/harness-audit.md`; registry, generated doc, check and prose changes are proposed as one protected diff for human approval. It reuses the R29 runner and eval cases when they are installed, records the deferral when they are not, and is not a per-slice step.

## Guides, prose, exceptions, quarantine, pruning

Checks enforce; guides steer; only checks count as coverage. A **guide** is agent-facing feedforward: `AGENTS.md`, path-scoped guides, skills, review prompts and diagnostics (diagnostics are generated from the registry and proven by the rule's fixtures and the diagnostic contract, not by R29). `C-NN` soft rules stay judgment guides in `CONSTRAINTS.md`, never coverage.

| Artifact | Holds | Never holds | Checked by |
|---|---|---|---|
| `AGENTS.md` | Exact non-discoverable commands, pointers (registry, generated doc, constraints, ADRs, verify skill), protected paths, the shift-left instruction, the candidate ledger, and a short guide beside a check only with its R29 comparison. Within the 100-line budget. | Rules a check already covers; long procedures (skills); architecture (ADRs); style lists; conditional context that belongs in a path-scoped guide. | Budget in the registry check; R35; dev eval cases on change. |
| Path-scoped guides (`AGENTS.md` in a subdirectory, host rule files) | Conditional context for one path or package, within the prose budget. | Anything a check covers; global rules. | Registry check; R35; R29 cases. |
| `CONSTRAINTS.md` | Soft `C-NN` rules (linked to their registry row, why not a check, how evaluated, owner, review date, `retireWhen`) and, with `constraint-driven-development`, the quality bar: floor rules and numeric thresholds, each with its `Checked by` command, mirrored in the control plan and gate; a prose budget approved in the spec. | Any other rule a type, lint, script, test, formal or runtime check covers. | Registry check; dev evals; pruned at close. |
| Skills and review procedures | Procedures and maps: how to run the gate, how to add a rule and fixture, how to verify. | Hard rules that must block. | Dev eval cases; human review. |
| Local hooks | Back-pressure: `pre-commit` runs the fast gate, `pre-push` the full gate, edit and stop hooks where the host supports them; all call the canonical gate; self-test evidence at `{evidence_dir}/guardrails/hooks.md`. | Authority, or a replacement for the gate and CI. | Protected and tested; the gate and CI are authority. |
| Review, interrogation, fresh reviewer | Judgment, standards, spec, `notEnforced`; asks for evidence. | What a deterministic check catches. | Never substitutes for the gate. |

- **Guide policy.** A line that restates a check and adds no measured first-pass benefit is deleted in the same change as the check. A short guide beside a check stays only when an R29 comparison of check-alone against check-plus-guide shows a first-pass or repair-count benefit within budget; the diagnostic is the first place for the fix. A repeated violation of a guide becomes a check. Path-scoped guides keep conditional context out of the tiny root `AGENTS.md`. Guides are re-audited on model or harness upgrades (R35 and R39).
- **Exceptions:** inline on the offending line only as `// guardrail-disable-next-line GR-NNN -- reason -- expires: YYYY-MM-DD -- approved-by: @handle`, or scoped in `guardrails/exceptions.json` (`rule`, `scope`, `reason`, `approvedBy`, `expiresAt`, `ticket`). The check fails on a missing field, an approver not in the approvers file, or expiry. Expired is red, never a warning. Renewal is a human-approved change, never automatic; a rule renewed twice is structural debt and is promoted or removed. No permanent exceptions.
- **Quarantine:** `guardrails/quarantine.json` with `testId`, reason, owner, ticket, opened date and expiry (the expiry length is a proposed default the spec approves). The check fails on a missing field or expiry; the test runs in a non-blocking lane meanwhile.
- **Debt:** visible in the generated doc and the gate summary; overdue without recorded human approval is red. A risk block due at a later slice is not debt yet; it belongs in the due-block table.
- **Pruning:** R35 (`/no-prose`) runs at a slice or foundation close when the close changed agent-facing prose, a guide, a skill, a prompt or a review rule, or when the prose budget is exceeded; it also runs at hardening or release and after a model or harness upgrade. It prunes by measured ablation with the R29 dev-eval runner, block removal probes and guide comparisons, and leaves `.scratch/{slug}/no-prose.md`. Otherwise the close records `no prose change` in that file and skips the ablation. R30 deletes a prose line that restates a new check and adds no measured benefit in the same change. Registry, generated-doc, prose, skill, case and CI changes are protected: prepare them as one proposed diff with proof for human approval, never self-approved. Comments that justify workarounds are debt: delete them or turn them into a diagnostic.

## Close at every slice

Before the slice gate, in the slice close step:

1. **R30 — shift-left correct.** `/correct` mines corrections, candidate rows, exceptions and `CONSTRAINTS.md`, promotes the most frequent class with proof, records the fields its state requires (`station`, `retireWhen`, `origin` and `reviewBy` for a hard rule; the `not-enforced` row fields for a soft `C-NN` rule), updates the registry and generated doc, and writes `.scratch/{slug}/correct.md`. When it promotes a rule, or during R39 or a retro, it reads the gate summary and `guardrails:health` and reports fired, unmeasured or never-fired rules, exception use, budget headroom, overdue reviews and checker errors; a quiet close with nothing to promote records `no corrections` and stays short. Proof output goes under `{evidence_dir}/guardrails/`.
2. **R35 — no-prose prune.** Runs at a slice or foundation close when the close changed agent-facing prose, a guide, a skill, a prompt or a review rule, or the prose budget is exceeded; it also runs at hardening or release and after a model or harness upgrade. It prunes agent-facing prose by measured ablation on the touched surface with the R29 dev-eval runner, keeps a guide beside a check only with its R29 comparison, updates the dev eval cases its pruning invalidates, and writes `.scratch/{slug}/no-prose.md`. Otherwise the close writes `no prose change` in `.scratch/{slug}/no-prose.md` and skips the ablation.

The gate is red on a red registry check, any expired exception, quarantine, ratchet or debt, an overdue `reviewBy`, prose over budget, or agent-facing prose, a guide, a skill, a prompt or a review rule changed after Trust without dev eval cases. Quick has no close step; R18's review, checks and reflexes cover it.

A Program or Product foundation closes at its slug in Trust: R36 sabotage, then R30 and, when triggered, R35 with `{fixed_point}` at the foundation slug's `{slug}-start` tag. Feature + Unattended runs R36 right after R38 and before the first slice build; a Feature compact Trust has no foundation close and closes with its first slice's R30 and, when triggered, R35. A later scoped Trust for a triggered block repeats no close unless it changes a rule or guide, in which case that slice's close covers it.

## Test strategy and determinism

- **Portfolio by risk surface:** unit or table, property or fuzz (parsers, invariants, round-trips), contract against versioned fakes for third parties, integration against a throwaway real local database, model-based with a fake clock (state machines, retries, billing), golden or approval (copy, rendered prompts), differential (two implementations agree), negative or security (forbidden targets, traversal, replay, cross-tenant), thin E2E at seams, targeted mutation on critical modules and changed lines, and dev evals for prose and guides. `control-plane.md` maps risks to rows; pick only what the risk earns.
- **Write the code→test map before editing:** the design contract or ticket lists the modules a change touches and the tests that cover them; the done check includes them.
- **Every test is justified** by a requirement, boundary, invariant, contract or reproduction; no decorative tests; prefer one property to many fixed examples when the property is clear.
- **Bug → reproducing test first:** write it, see it red for the right reason, then fix. If impossible, document why and give alternative proof.
- **Don't mock what you own:** real local database, real temporary filesystem, real worker with an injected clock. Mock only third parties, with versioned fakes in the testkit.
- **High-risk surfaces get acceptance or property tests** written from the spec in protected paths; the implementation makes them pass and never edits them.
- **Golden or approval outputs need human review;** regenerating a snapshot without human approval fails the integrity check.
- **Agent-written unit tests alone are not enough:** property, contract, negative, targeted mutation, protected acceptance, verify and fresh review compensate.
- **Trim at slice close:** collapse duplicates, delete tests without state assertions or with heavy mocks, quarantine flakes, review regenerated goldens.
- **Coverage is not effectiveness:** a targeted mutation on a changed critical line is killed or recorded with its owner as equivalent or untestable; no global mutation score.
- **Verified flow becomes a test:** a verified manual flow from the behaviour harness becomes a deterministic smoke or acceptance test in the gate.

Determinism (the testkit is dev-only):

- Injected clock; a lint rule bans direct wall-clock reads outside it.
- Seeded random with the seed printed on failure and fixable from the environment.
- Versioned fakes for third parties; a network guard in test setup fails any test that reaches the network outside a fake.
- Throwaway local database (local container or CI service, migrations applied) with a guard that rejects non-local URLs.
- Capturable logger with `assertNoSensitiveFields`; a temporary directory per test; fixed timezone and locale; condition-based waits, never sleeps.

Flakes:

- A flake is a bug in the test or the code. Local runs have no retries. CI allows at most one retry, only to classify, and every pass-on-retry is logged and counted as a flake.
- A test over the flake threshold (a proposed default the spec approves) is quarantined with owner, ticket and deadline; the blocking suite stays green because the stuck test is out.
- A flake in the blocking suite makes the gate red. Quarantine expiry is red until the test is fixed or replaced by a deterministic one.

## Control plane: the agent does not edit what judges it

Protected paths are the files that judge the agent's work. Protect at least: CI workflows; the gate script; guardrail scripts, fixtures, registry, generated doc, exceptions, ratchet, quarantine and approvers; lint, type and test configs; manifest scripts, lockfile and workspace config; `AGENTS.md`; `CONSTRAINTS.md`; security docs and threat model; `evals/**` (runner, corpus, cases, rubrics, splits); the verify skill; acceptance and property tests for high-risk surfaces; formal models, harness and properties; hook and agent-settings config, hook scripts, sandbox and deny settings, and gate adapters; and the protected-paths list itself.

The runbook names the project's list and enforcement:

- `CODEOWNERS` plus branch protection or a ruleset: the required gate check bound to the commit SHA, no direct push or force-push by the agent, human merge.
- A `protected-paths` check on the diff and a `test-change` check for deleted, skipped or commented tests, removed assertions or regenerated goldens. Labels `gate-change` (protected paths) and `test-change` (tests and goldens) are applied only by the human after review where a remote exists.
- `gate-integrity`: a read-only job that runs from the main branch (`pull_request_target` without checking out the change, `pull-requests: read` and `contents: read`), reads the list from main, and fails on a protected change without its label or on test tampering.
- Fallbacks: when reviewer ownership is unavailable on the plan, a documented equivalent (owner label or ruleset). In a single-human repo the control is the check plus explicit human approval, and that limit is recorded in §11 (and in the threat model when R11 runs). Where the host treats hook crashes or non-blocking exits as passing, record the limit as `notEnforced` and the wrapper workaround; never call the hook enforced. The agent holds no admin or owner credentials; if it does, labels are not a barrier and only manual review remains.
- No forge remote: no PR jobs or labels exist. The same list is enforced by human approval before any commit to the main branch and by the gate; §11 records the limit (and the threat model when R11 runs). A prompt that must change a protected path prepares the diff and its proof and stops; the human reviews it and records approval before any commit to the main branch (no label exists without a remote).
- **Declared limit (`notEnforced`):** the diff check cannot tell a rewritten test that still passes but checks less; targeted mutation, fresh review and this declaration cover it.
- **Accountability:** one named human owns each gate, budget, exception, retirement and residual risk; humans approve budgets, exceptions, retirements, protected changes and guides; the agent repairs, supplies evidence, never edits judges and never approves its own change. Evidence crosses the boundary. Review depth follows `shift-left.md`. Permission prompts are not controls; deny rules, sandbox and no admin credentials are. Hooks are installed and tested in R15 and re-verified in R38; they call the canonical gate's fast lane and never reimplement a rule.

Workflow hardening where CI exists:

- Minimal permissions per job (`contents: read` by default); no secrets in PR jobs; third-party actions pinned by commit SHA; hard `timeout-minutes`; cancel in-progress only on PRs; caches only from main and never for credentials, virtualenvs or test receipts; no `pull_request_target` with untrusted checkout except the read-only `gate-integrity` job.
- Workflow lint (`actionlint` and `zizmor --offline`, or the stack's equivalent) as a hard rule with a violation fixture.
- PR template with sections `Guardrail`, `Fails without fix`, `Not enforced`, `Exception`, `Debt`.
- `act` is not evidence.

## Canonical gate: local = CI

- One gate script (default `scripts/gate.*`; any stack) owns the phases. The §7 Purpose rows are `gate:fast` (inner loop, hooks and pre-commit), `gate` (full local run, same as PR CI) and `gate:ci --scope=changed|full` (hosted). CI YAML only invokes the gate and supplies runner and artifacts; a check that is not in the gate script does not exist. Hooks and pre-flight commands call `gate:fast` (or `gate` at pre-push) and never reimplement a phase.
- **Fail-closed scope:** `changed` may use paths or impact, but switches to `full` on root config, lockfile, workspace config, workflows, guardrails, the gate script, unknown paths or a missing diff. No native path filters on required checks. The scope selector has its own fail-closed tests for each of those cases. Main, and a merge queue when the host has one, always runs `full`.
- **Three outcomes:** every phase ends `pass`, `violation` or `checker-error`. A phase adapter declares its violation signal; an unknown non-zero, missing binary, crash, timeout or unparsable report is `checker-error`, gate-red and recorded separately, never a pass or an ordinary violation. `checker-error` dominates the top-level result.
- **Local first, hosted as independent evidence:** the agent iterates with `gate:fast`; CI is the arbiter and binds the required check to the SHA. Local and CI drift is a gate bug: fix the gate, not the YAML. `act` is not evidence.
- **Receipt:** every run writes JSON (SHA, scope, phases with `status`, `durationMs` and optional `ruleHits: [{id, count}]`, `result` adding `checker-error`, total duration, seeds; no code or payloads) to a gitignored receipt directory (default `.artifacts/gate/`) and, in CI, as an artifact. `guardrails:health` and the summary read this window.
- **Summary:** the gate prints the lines fixed in "Registry and states": result, hard and soft counts with budget, hard rules without fixtures (must be 0), guide lines against budget, active exceptions, quarantine, overdue reviews and debt, checker-error count, and station durations against budgets. Rule-count and latency overage triggers review; prose over budget is red.
- **Lanes:** fast (inner loop and hooks), PR (full), main or merge (full), nightly or labeled (`sweep`: mutation, extended evals, formal maintenance, non-blocking quarantine, R39 audit), verification target (verify E2E). No real provider or LLM calls, holdout evals or long E2E in PR jobs.
- **Numeric budgets** for station latency, active hard rules, prose length, prose rule counts, quarantine duration and flake thresholds are proposed defaults the project spec approves. Station budgets live on the station and gate, never per rule; a check slower than its station budget is a stage bug. They are development budgets, never product metrics or product thresholds.

## Dev evals for guides, skills and prompts

- **What needs cases:** every change to `AGENTS.md`, `CONSTRAINTS.md`, a path-scoped guide, a skill, an agent-facing prompt, a review rule, or a guide beside a check. Deterministic checks, registry-generated diagnostics and hook implementation are proven with red and green fixtures, the diagnostic contract and hook self-tests, never with LLM evals. Until the Trust rail or R29 installs `evals:dev`, a soft rule created in the Loop rail keeps its cases saved and its path in the row's `evaluatesWith`; the first run of those cases is part of that installation.
- **Cases:** 3–5 saved cases per change (up to 10 for a critical surface), synthetic inputs with neutral names that do not hint they are an eval, a rubric written before running, a binary pass per criterion, versioned. No client data or code. A guide beside a check adds a two-sided comparison on the same cases: check-alone against check-plus-guide. Keep the guide only if first-pass passes improve or repair attempts fall within budget; otherwise delete it.
- **Runner:** isolated temp directory or worktree, fakes or a pinned dev provider with synthetic data only. Results are recorded per case as `before` and `after`; revert if worse or not better. Its command is the §7 Purpose row `evals:dev`, with a runner, corpus and budget separate from product evals (R28) and tests. The Loop rail does not install the runner; a soft rule it creates keeps its saved cases and records their path in the row's `evaluatesWith`, and the first run of those cases is part of the installation. Program/Product Trust installs it for existing agent-facing prose, guides, skills, prompts and review rules and any soft rule recorded in R15; a Feature compact Trust installs it only when the first slice changes agent-facing prose, a guide, a skill, a prompt or a review rule, and otherwise records the deferral line and lets a scoped R38 or R29 install the runner, cases and row at the first such change.
- **Required check:** `evals-dev-required` (read-only, hardened like `gate-integrity`) fails when a change touches those files without adding or updating cases. Only the human's `evals-dev-waiver` label, with the justification recorded in the change, waives it; `gate-change` does not waive it. With no remote, the runner runs before the gate and the waiver is a recorded human note.
- **Soft rules:** every `C-NN` in `CONSTRAINTS.md` has at least one dev eval case and a `retireWhen`. A case that still passes after deleting the rule or line means the prose is a no-op and is pruned.
- **Existing prose:** the Loop rail's minimal `AGENTS.md` is existing prose — full Trust installs cases for it; a Feature compact Trust defers the runner until the first prose change after Trust, and that change then needs R29 cases and installs the runner if it is still missing. The gate's missing-cases check applies to prose changed after Trust.
- **Protected evals:** the runner, cases, gate wiring, CI and the §7 row are protected paths; R29 or R38 prepares those changes as a proposed diff with proof for human approval.

## Runtime and observability

When the risk calls for it (`control-plane.md` risk rows):

- Config is validated at startup, fail-closed, from a single module; no scattered environment reads.
- Flags are typed, default off in production with unknown flags denied, rolled out by canary or allowlist. Kill switches and spend caps are seams checked before the external call, tested with a fake provider and fake clock: cap reached makes no call; switch turns off live.
- Assertions are rung 7: a fail-closed boundary check or cheap domain invariant registered with a negative test that triggers it.
- One structured logger and metrics schema with an allowlisted set of fields, opaque correlation IDs, a safe error serializer (no payload, header or cause leakage), and no raw payloads, code, diffs, prompts, secrets or PII.
- A canary leak negative test plants marker values in code, diffs, prompts, tokens and PII and asserts zero leaks; it fails if the allowlist is loosened. Rung 7 rules sit at `live`; each has a negative test in the gate.

## Foundation rail: Loop, Trust, triggered blocks, sizing

The **foundation** is this rail work — Loop and Trust, built in two stages with an exit gate each, plus the foundation close where required — then trigger-driven blocks. Build no block whose trigger does not hold. No R10, spec or tickets are mandatory for rail work unless the rail change crosses a product boundary; R15 and R38 are direct build prompts, and threat modelling stays in R11 and feeds R38. Slices follow the §8 slice rules and §10 Slice contract in `workflow-template.md`: prefactors first, a wide refactor sequenced as expand–contract, and the first slice that creates a runnable user-visible flow is the walking skeleton — the thinnest end-to-end flow that boots and hosts R21's verify skill and harness.

| Stage | When | Contains | Exit evidence |
|---|---|---|---|
| **Loop rail (R15)** | After Step 0 and R08, before the first slice is planned, when a Loop item or baseline control is missing; otherwise record baseline reuse | Canonical gate with `gate:fast`, `gate`, `gate:ci --scope=changed\|full`, fail-closed scope and tests, receipts (SHA, scope, per-phase status, durationMs, optional ruleHits, result adds checker-error, duration, seeds), base checks each shown failing and blocking then green, station budgets, hooks at edit, turn and commit with self-tests, repair cap and checker-error, registry with schemaVersion 2, generated doc, check, meta-test and one proven seed rule, protected paths v1 including hook and agent-settings config, minimal `AGENTS.md` with commands, pointers, protected paths, shift-left instruction and candidate ledger, `guardrails:health` row, §7 gate rows real, names-only CI contract, one-command `run` from a clean worktree and hermetic smoke when a runnable surface exists | `{evidence_dir}/foundation/check.txt`; proofs under `{evidence_dir}/guardrails/` |
| **Trust rail (R38)** | In a fresh chat after the first slice's planning (R09–R14) and before its build; again scoped before the first slice that needs an unbuilt pre-build triggered block | Where a remote exists: CI workflows that only invoke the gate; required check bound to the SHA; branch protection or ruleset; read-only `gate-integrity` from main; `protected-paths` and `test-change` checks plus human-only `gate-change`/`test-change` labels; workflow hardening and workflow lint with violation fixture. Dev-eval runner, guide cases and `evals-dev-required` (or local record) for existing prose, guides, skills, prompts, review rules and guides beside checks (Feature compact: only when the first slice changes agent-facing prose, a guide, a skill, a prompt or a review rule; otherwise deferred to the first such change); testkit parts this slice needs; this slice's pre-build risk blocks; behaviour harness only when a runnable user-visible flow already exists at Trust (otherwise R21 moves to the slice that creates the first flow); re-verified hooks and tests | `{evidence_dir}/foundation/trust.txt` (or `trust-<triggering-slice-slug>.txt` when repeated); proofs under `{evidence_dir}/guardrails/`; `{evidence_dir}/foundation/sabotage.md` only when R36 runs at this close; `.scratch/{slug}/correct.md` and `.scratch/{slug}/no-prose.md` at a Program/Product foundation close |
| **Triggered blocks** | At the slice that first makes the risk live | Pre-build, from a scoped R38 at the slice's planning→build boundary: testkit additions, threat model, idempotency, backup and restore, flags and logger and canary. In-slice, once the code or flow exists: behaviour harness (R21: `run`, feature map, driver, evidence capture, smoke), product eval skeleton (R28), formal invariants (R25) | Block's negative proof; the slice's close and gate; `{evidence_dir}/foundation/trust-<triggering-slice-slug>.txt` when R38 repeats |

First-slice order, all tiers: Step 0 → R08 if the stack is undecided → **R15 Loop** → planning R09–R14 (R11 for High-risk) → **R38 Trust** (this slice's pre-build risk blocks; R21 when a runnable flow already exists) → R36 where required → build R16/R17 → review and verify → R30 and, when triggered, R35 close → gate. Feature compacts Trust; Program and Product run the full Trust and close the foundation with R36, then R30 and, when triggered, R35 at the foundation slug before building the first slice. No runbook promises a full rail before slices; it promises Loop before the first slice, Trust before its build, triggered blocks before first use.

Due blocks. Risk blocks are not front-loaded. The runbook carries a due-block table (block, trigger, due slice, built by) in §7 or §8 for every risk block a later slice will build. A block that no in-scope slice triggers is omitted with one line and is not `debt`; the risk does not exist yet. The slice gate is red if a risk goes live without its block. If no assurance block triggers at foundation, write: `Trust rail complete; no assurance block triggered; R36 and R39 run at their triggers.`

| Block | Installs | Trigger | Built by |
|---|---|---|---|
| Canonical gate and receipts | Gate script, fail-closed scope, receipts with three outcomes and ruleHits, base checks each shown failing and blocking, summary and `guardrails:health` row, station budgets | Every rail | R15 Loop |
| Registry and proof base | Registry schemaVersion 2, schema check, generated doc, check, fixtures and meta-test with checker-error case, one proven seed rule, `retireWhen` and `reviewBy` checks | Every rail | R15 Loop |
| Inner-loop hooks | Edit, turn and commit hooks calling the gate; hook self-tests; repair cap; fail-closed host semantics or recorded `notEnforced` limit; protected hook and settings config | Every rail | Hooks installed and tested in R15; re-verified in R38; never merge authority |
| Control plane | Protected-paths list v1 including hook and agent-settings config, sandbox and deny settings; approval rule; single-human and fallback limits | Every rail | List in R15; enforcement checks, labels, integrity job, PR template and branch protection in R38 |
| CI hardening and branch protection | Workflows that only invoke the gate; minimal permissions; pinned actions; timeouts; workflow lint with fixture; required check bound to SHA; ruleset | Remote exists: compact for Feature, full for Program/Product, reuse existing hardened baseline | R38 Trust |
| Dev evals | `evals:dev` runner, cases for existing agent-facing prose, guides, skills, prompts, review rules and guides beside checks; `evals-dev-required` where remote or local record; only human `evals-dev-waiver` waives | Program/Product: existing agent prose, guides, skills, prompts or review rules; Feature compact: the first slice changes one of them | Program/Product Trust; Feature compact Trust only on a first-slice change, otherwise scoped R38 before the first such change or R29 prepares the runner and row as a proposed protected diff in that change |
| Testkit | Clock, seeded random, versioned fakes, network guard, capturable logger, temp dirs, local-database guard | Tests need the part | R38 Trust, parts only |
| Behaviour harness | One-command `run` from a clean worktree on the verification target, R21 verify skill, feature map, reusable driver, evidence capture (screenshots, video, logs), local logs and metrics where an operational surface exists, one verified flow converted to a deterministic smoke or acceptance test | First runnable user-visible flow | R21 in the slice that creates the flow; at R38 Trust when a runnable flow already exists at Trust; R22/R24 maintain |
| Threat model and control map | Threat model with surface IDs, each mapped to its threat, failure mode, control (file or config, real command or §7 row), proving gate and enforcement status, plus the control-plane limits | High-risk (R11); Program/Product with sensitive surfaces | The slice's R11; R38 when the first slice is High-risk |
| Idempotency, retry, rate limits | One row per boundary (webhooks, jobs, tools, rate-limited routes) with key, lease, retries, backoff and limit, plus tests | Webhooks, jobs, queues or external writes exist | The slice that first makes the risk live |
| Backup and restore drill | Script that restores a dump into a clean local database with synthetic data, verifies schema, constraints, counts and a sample, fails on a truncated dump, runs twice | Persistent data exists; before live payments | The slice that first makes the risk live |
| Flags, logger, budgets | Single config module, typed flags default off, kill switches and caps tested with a fake provider, logger allowlist, canary leak test, budgets doc | Money, quotas, external writes, untrusted input, AI/LLM, PII or an operational surface | The slice that first makes the risk live |
| Product eval skeleton | Runner, schema, synthetic corpus, splits, sealed holdout outside the repo with manifest or hash, custody test, negative control and self-test, open numeric thresholds for approval | AI/LLM behavior | The slice that first enables AI/LLM behavior |
| Formal invariants | Model, harness, properties and maintenance run | Code and invariant exist | R25 at the slice |
| Sabotage and close | R36 break → red → revert → green matrix; R30 then R35 when triggered at the close slug | Program/Product Trust close; Feature + Unattended Trust close; hardening or release | R36 at the close; R30 then R35 when triggered at a Program/Product foundation slug (R30/R35 when triggered at the slice close for Feature) |

Feature Trust compact. For Feature, R38 builds only the Trust items whose trigger holds: required check bound to the SHA and branch protection or ruleset where a remote exists (or the documented local human-approval fallback), `protected-paths` and `test-change` checks and, where a remote exists, their human-applied labels, read-only integrity where remote, this slice's pre-build triggered risk blocks, re-verified hooks and tests, and workflow lint where CI is new or changed. Reuse any hardened CI and protection the baseline already has; do not repeat the full hardening ceremony. The dev-eval runner is included only when this first slice changes agent-facing prose, a guide, a skill, a prompt or a review rule (Program/Product installs it for existing prose); if not, record `dev-eval runner deferred: no agent-facing prose, guide, skill, prompt or review rule changes in this slice; trigger at the first such change.` in trust evidence and let a scoped R38 or R29 install it at that change. The behaviour harness is included only when a runnable user-visible flow already exists at Trust; otherwise R21 is placed in the slice that creates the first deployable flow. Testkit parts only when tests need them. Feature compact Trust has no R36 unless the Unattended modifier is active (then R36 runs right after R38 and before build), and closes with the first slice's R30 and, when triggered, R35.

Program and Product. Full Trust, then R36 sabotage at `{evidence_dir}/foundation/sabotage.md`, then R30 and, when triggered, R35 at the foundation slug, before building the first slice. No per-block prompt beyond R38 for pre-build blocks; a triggered block is listed in the due-block table and built at its slice with its negative proof — pre-build blocks by a scoped R38, blocks needing code or evidence by R25, R28 or R21 at that point in the slice. Later scoped Trust repeats no close unless a rule or guide changed.

Sizing:

- **Quick:** no rail. R18 keeps the reflexes: failing repro first, never weaken tests or goldens, a check counts only after it was seen failing, a `checker-error` is never green and is reported, stop at the repair cap, a repeated correction becomes the strongest control that prevents it or routes to Feature with High-risk.
- **Feature:** Loop rail, compact Trust, triggered blocks when live, R30 at every slice close and R35 when triggered. Unattended adds R36 at Trust close, after R38 and before build.
- **Program and Product:** Loop, full Trust, foundation close (R36, R30, R35 when triggered), per-slice close and hardening; omit a block no in-scope slice triggers with one line in the due-block table.
- **High-risk:** add protected acceptance and property tests written from the spec and listed in the protected paths, formal invariants where planned, runtime checks with logger, flags and caps, the canary leak test, two-human review where a team exists, `evals-dev-required` on every agent-facing prose, guide, skill, prompt or review-rule change (only a human `evals-dev-waiver` with recorded reason, never `gate-change`, waives it) and a protected control plane that covers the high-risk acceptance and property tests and formal properties; under Unattended, mechanical classes are caught no later than `pr`.
- **Unattended (modifier, `tiers.md`):** long runs without human turns, parallel agents, or faster than a human can review closely: Quick routes to Feature; Loop before the first slice; fail-closed Stop and pre-push hooks or host pre-flight; Trust before the first build; R36 at Trust close, after R38 and before build; fresh-context review and clean-checkout evidence, not builder self-report; sandbox and deny rules for irreversible actions; no merge authority; R39 at model upgrade.
- **Brownfield:** audit the baseline against Loop, Trust and triggered blocks; reuse what exists, record the gaps, build only the gaps.
- **Update mode (`update-mode.md`):** re-audit the rail against what exists; map missing items to Loop, Trust or the triggered block before the affected slices; never a retroactive claim; a completed gate stands only under the three-part test there, and superseded evidence stays historical at its old path. When a stack or tooling change invalidates commands, gate, hooks, testkit or enforcers, R15 and/or R38 run under a new rail slug before the first step that needs them: the existing `schemaVersion` 2 registry stays the single source (never rebuilt), surviving rules are kept, re-wired rules are re-proved at their rung with fresh proof, a rule whose enforcer the change removed becomes `debt` with an owner and due slice or `retired` only on class elimination, higher-rung coverage or measured ablation, and an unfinished old R15 re-baselines as R15 Loop → first step planning → R38 Trust. When the rail still runs unchanged, record the reuse and place no R15 or R38.
