# Skill routing and combination rules

Read the **ask-matt** and **poteto-help** maps before choosing. Rows marked *when installed* are optional guides from outside those two libraries: name them only when they exist in the runtime and their dimension is in scope; when absent, express the requirement through `control-plane.md` and the runbook gates. This file is the default when building a runbook; when a map and this file seem to disagree about a skill's behavior, the skill's own `SKILL.md` wins. Read the SKILL.md of every skill whose prompt or rule you write into the runbook.

## Route by need

### Clarify, decide, design

| Need | Skills | When to include / avoid |
|---|---|---|
| One-time repo setup: tracker, labels, glossary/ADR layout | `/setup-matt-pocock-skills`; `/setup-pstack` only if pstack is not configured | Once per repo, before the first engineering flow |
| Clarify an idea or plan; record durable terms and decisions | `/grill-with-docs` in a repo (writes `GLOSSARY.md` and ADRs) or `/grill-me` with no repo | When real decisions are open. Once per effort by default, not per slice. With an existing PRD/spec set, skip it unless a gap blocks slicing; if needed, limit it to that gap |
| Chart a genuinely foggy, large effort | `/wayfinder` | Only when the route is not visible; it produces decisions and hands off to `/to-spec`, never deliverables directly |
| Answer a design question that needs a runnable answer | `/prototype` + `/handoff` | When conversation cannot settle state, logic, or UI; keep the prototype as a primary source on a `prototype/<name>` branch and reference it from the spec/issue |
| Gather external facts with citations | `/research` | API constraints, library behavior, platform limits |
| Turn settled decisions into a spec | `/to-spec` | After grilling/discovery; confirms test seams before publishing; writes `.scratch/<slug>/spec.md` and records the slice's control plan |
| Split a spec into tracer-bullet tickets | `/to-tickets` | After the spec; each ticket vertical, session-sized, with explicit `Blocked by` edges and its own guardrail/test plus evidence command |
| Settle module shape and interfaces before code | `/architect`; `/codebase-design` for deep-module vocabulary; `/blast-radius` for impact | When types, boundaries, or a new seam are at stake; ask for two alternatives, chosen one, and an explicit saved file (for example `.scratch/<slug>/architecture.md`). Architecture must also name invariants, failure modes, and the controls covering them |
| Compare several designs | `/arena` | Only for a consequential design decision with real alternatives |

### Build and review

| Need | Skills | When to include / avoid |
|---|---|---|
| Build one ticket in the current context | `/implement` | Small work where spec/ticket already exists and one session suffices |
| Build a whole spec | `/implement-spec` | Normal well-specified Feature/Program slices; runs tickets as a task graph on an integration branch, each implementer uses TDD, then `/code-review` over the branch |
| Build a sensitive or risky slice ticket by ticket | `/poteto-mode` | High-risk slices (auth, money, write paths, migrations, untrusted input, external side effects), one fresh chat per ticket; pass spec, architecture, and ticket paths |
| Build behavior test-first | `/tdd` | Every behavior change; essential in Quick tier |
| Build or change user-facing UI | `frontend-ui-engineering` (when installed) | When the slice adds or changes a web UI; read its SKILL.md and adapt to the repo's framework; pair with accessibility checks and the project's verification skill; skip for backend or CLI-only work |
| Review a branch/diff for standards and spec fit | `/code-review` | After implementation; `/implement` and `/implement-spec` already run it, so do not duplicate unless reviewing a new diff |
| Adversarial diff review with proven findings | `/interrogate` | High-risk diffs, or every slice when the quality bar calls for it. Give an explicit diff range, intent, and attack surfaces. It reports findings only; it never fixes. Not a replacement for `/code-review` |
| Prepare a PR description | `/pr` | When work goes up as a PR |

### Verify and prove

| Need | Skills | When to include / avoid |
|---|---|---|
| Scripted end-to-end verification of the running app | `/create-verification-skill` | Once the first user-visible flow is deployable/runnable; the skill writes `.claude/skills/verify/` and its feature map |
| Keep verification in step with new behavior | `/maintain-verification-skill` | Every slice that adds or changes a user surface; then run `verify` against staging and keep evidence under `verification/evidence/<slug>/` |
| Prove an invariant that tests rarely reach | `/create-formal-verification-skill`, then `/maintain-formal-verification-skill` | Only for concrete invariants of real value (idempotency, money/quota ledgers, authorization, write-path limits, state machines). Record when it is created and when it must be re-run; omit when no such invariant exists |

### Setup, operations, health

| Need | Skills | When to include / avoid |
|---|---|---|
| Human-only setup: accounts, permissions, credentials, dashboards | `/wizard` | When the workflow depends on manual account/credential steps; the script opens URLs, captures values, writes `.env.local`/secrets, never prints secrets in chat |
| Set up or change CI/CD and the quality-gate pipeline | `ci-cd-and-automation` (when installed) | In the foundation/guardrails phase or when a slice changes CI, deployment or pipeline speed; read its SKILL.md and adapt examples to the repo's stack and real commands; take the applicable gates from `control-plane.md` (its full pipeline is a catalogue, not a uniform checklist) |
| Prepare launch, staged rollout or rollback | `shipping-and-launch` (when installed) | When a Product, launch or public rollout is in scope; pair with the flags/rollback rows of `control-plane.md` and the pre-production checklist; skip for slices with no release step |
| Learn from a finished slice/session | `/retro` | At slice close and after a failure; changes environment/checks, not just code |
| Keep architecture healthy | `/improve-codebase-architecture` | Periodically between slices or after a concrete pain point; outputs deepening candidates, not a rewrite |
| Diagnose a hard bug | `/diagnosing-bugs` | Bug that resists a first look or an intermittent regression; it establishes a tight red repro first, then fixes with a regression test |
| Handle raw incoming issues | `/triage` | Only for issues the user did not create; never re-triage tickets produced by `/to-tickets` |
| Understand or explain the code | `/teach`, `/how`, `/why`, `/in-your-own-words` | When the human needs to understand a module, a choice, or check the agent's understanding; `/show-me-your-work` for a decision trail on long runs |
| Define the project's quality bar as enforceable constraints | `constraint-driven-development` (when installed; writes `CONSTRAINTS.md` and encodes limits in CI) | When the project needs a written quality bar or non-automatable rules; keep `CONSTRAINTS.md` short and tool-first (see `control-plane.md`) |
| Instrument runtime behavior safely | `observability-and-instrumentation` (when installed) | When the slice adds logs/metrics/traces/alerts or an operational surface; combine with fail-closed boundaries and allowlisted fields |
| Harden untrusted input and sensitive surfaces | `security-and-hardening` (when installed) | When auth, sessions, secrets, untrusted input or external writes are in scope; make the checks concrete and testable |
| Meet accessibility or performance requirements | `accessibility-engineering`, `performance-optimization` (when installed) | Only when the scope or a real regression sets that bar; name the measurable check |
| Close the loop on repeated errors or growing agent prose | `/correct`, `/no-prose` (pstack) | When an error or correction repeats, or agent-facing rules/prose accumulate; promote into type/lint/test/CI/runtime, or evaluate a short `CONSTRAINTS.md` rule with 3–5 cases and remove it if it does not improve results |

## Combination rules

1. **Planning chain stays in one context.** Grill/discovery → `/to-spec` → `/architect` → `/to-tickets` happen in one unbroken chat. Commit the artifacts, then close or `/clear`. Start the build in a new chat. Use `/compact` only at a phase boundary inside a long planning session, never as a way to switch into build. The planning artifacts carry the control plan: spec/architecture name invariants and controls, and tickets carry their guardrail/test plus evidence command.
2. **Files are the shared memory.** A fresh chat gets explicit paths: spec, architecture, tickets, `GLOSSARY.md`, `docs/adr/`, `CONSTRAINTS.md` when present. Never rely on "as we discussed".
3. **Architecture is explicitly saved and passed.** `/architect` has no fixed output path: name `.scratch/<slug>/architecture.md` in the prompt. `/implement-spec` does not automatically read it, so put its path in the build prompt and in the tickets. Architecture names types, boundaries, invariants and the controls covering each failure mode. If a build must deviate from it, the agent reports before changing it.
4. **Pick the right driver.** Well-specified normal slice → `/implement-spec`. High-risk or sensitive slice → `/poteto-mode` per ticket in fresh chats, each ticket merged only when its check is green. One ticket → `/implement`. Small known change → Quick recipe.
5. **Flags and sensitive behavior.** Risky behavior ships off by default. Order: merge with the flag off → `/interrogate` on an explicit diff → fix blockers and re-run → enable in staging → run `verify` → production only after the gate, starting with a canary/allowlist repo or account. Include a kill switch and test usage/spend caps with a fake provider.
6. **Verification lifecycle.** Create the verification skill when the first deployable user flow exists. Every slice that changes behavior gets `/maintain-verification-skill` and a `verify` run against staging. Save evidence. "Works locally" and "tests pass" are not staging evidence.
7. **Interrogation needs a concrete target.** Because its default scope is a branch diff against the base, after a merge give it an explicit range such as `git diff <tag>-start..HEAD` or `main...<branch>`. State the intent, what is out of scope, and the attack surfaces. It returns verified findings only; no findings is valid. Fix blockers in a fresh chat, then re-run.
8. **Formal verification is targeted.** Create it only after the code and the invariant exist, and name where it must be maintained. Keep to 1–3 high-value invariants whose failure is costly and tests reach poorly: for example one open fix PR per original PR, write path restricted to an allowed directory/refs, webhook idempotency, quota/entitlement accounting, subscription/trial states. Record the maintenance trigger and what a failure means.
9. **Wayfinder is for fog, not routine planning.** A clear PRD or spec means go to `/to-spec`. Use `/wayfinder` only when the route itself needs decisions charted.
10. **No ceremony for its own sake.** Quick has no spec/tickets; well-scoped work skips wayfinder; a single grill serves the whole effort unless a new decision genuinely opens. Size controls to tier and risk: the smallest set that catches the expensive failure modes, never a uniform checklist. Do not add market research, discovery, legal, or GTM work unless the scope requires it.
11. **The human owns product decisions and gates.** Agents gather facts, design, build, and prove. A green compile is not proof; demand command output, stored values, flow evidence, or video.
12. **Verify availability before naming a skill.** Discover skills through the host's own catalog or documented skill paths; never assume another host's directories or syntax. Use only skills and commands the host can actually load in this session; if a map lists a skill not installed, record it as a prerequisite or offer a fallback. Optional guides in the tables above are skills, not slash commands; use the invocation syntax the runtime exposes.
13. **Prompt shape.** State goal and intent, inputs with paths, scope boundaries, done check, and real constraints; let each skill run its own internal process. Prompts that trigger skills must use the exact invocation syntax the runtime exposes. When a step changes behavior or risk, require the guardrail/test and its evidence command.
14. **Self-governing codebase.** Apply `control-plane.md` at the size tier and risk earn: prefer types, static checks, tests, formal methods, runtime guards, CI and evals to prose rules; every control names its path/config, actual command or check, gate and evidence; a repeated error becomes the strongest control that prevents it. Keep tests hermetic and fixtures synthetic or licensed OSS; new SaaS/subprocessors need an ADR and trust/privacy update.
15. **Open source is a modifier, not a hosted service.** Every public repo gets the Open-source row in `control-plane.md`; hosted-service controls apply only when the project also runs a hosted service or stores user data.
