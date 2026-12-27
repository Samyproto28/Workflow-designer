# Runbook template

The runbook is the single operational document for the effort. Write it in the user's language. Length follows the tier: Quick is a chat recipe (no file unless requested); Feature is compact (about 1–2 pages); Program and Product carry full detail because each slice, prompt, and gate is concrete. Do not pad.

Designer notes (not part of the runbook): read `references/control-plane.md` to choose controls. The sections below are shapes to fill with the project's real content; never copy these notes into the generated runbook.

## Required sections by tier

| Section | Feature | Program | Product |
|---|---|---|---|
| 1 Header and authority | yes | yes | yes |
| 2 How to use and session protocol | yes | yes | yes |
| 3 Scope, success, non-goals, assumptions | yes | yes | yes |
| 4 Roles, skills, prerequisites | yes | yes | yes |
| 5 Non-negotiable rules | yes | yes | yes |
| 6 Artifacts and paths | yes | yes | yes |
| 7 Setup and current state | compact | yes | yes |
| 8 Work map (slices/phases) | single | yes | yes |
| 9 Standard slice cycle | compact | yes | yes |
| 10 Slice/phase detail | yes | yes | yes |
| 11 Controls, risks, flags, formal invariants | compact | yes | yes |
| 12 Gates and evidence | yes | yes | yes |
| 13 Routine, git, tracking | compact | yes | yes |
| 14 Troubleshooting | compact | yes | yes |
| 15 Prohibitions | yes | yes | yes |
| 16 Appendices | optional | yes | yes |

## Section contents

### 1. Header and authority

- Title, version and date, workspace root (the repo root or its WSL path; when there is no repo yet, the agreed project folder), the path of the PRD/spec when one was provided, and the scope in one paragraph.
- Authoritative sources in precedence order (PRD/spec over notes; this workflow over chat summaries).
- Delivery mode: Deadline-driven (target dates; dates are targets and evidence still decides gates) or Evidence-driven (dates optional/reference only).
- Rule for open decisions: use the listed default and record an ADR; do not ask an agent to invent scope.
- If a pointer was added to `AGENTS.md`/`CLAUDE.md`, note it.

### 2. How to use and session protocol

- Reading order for a fresh chat: this runbook → source-of-truth docs → `GLOSSARY.md`/ADRs → the current slice's artifacts.
- Files are the memory. Every new chat gets the exact prompt from the section, not "continue what we were doing".
- Session rules: planning chain in the same chat; build in a new chat; `/clear` after a committed gate; `/compact` only at a phase boundary inside a long planning session, never to switch into build.
- How progress is tracked (for example `.scratch/SPRINT.md`) and when it is updated.
- Optional: one sentence the user can type in any new chat to point the agent at this file and a section.

### 3. Scope, success, non-goals, assumptions

- In scope, as outcomes the user can observe.
- Out of scope, including the tempting expansions the PRD or the user excluded.
- Whole-effort done definition.
- Assumptions, open decisions already given defaults.
- For deadline-driven work: feasibility check (rough effort range vs available capacity), uncertainty, buffer and fallback.

### 4. Roles, skills, prerequisites

- **User:** owner, decision-maker, tester-as-user, gate. **Agents:** design, build, test, review, evidence. Team only if applicable.
- Selected skills table: exact name/command, purpose, where it is used, and whether it is installed globally (user-level) or project-local so another machine or host knows the prerequisite. Include only verified installed skills. Note that `ask-matt` and `poteto-help` remain available for choosing skills when in doubt. Add a quality-bar or domain guide from `skill-routing.md` only when its dimension is in scope and the skill is installed; otherwise express the requirement through `CONSTRAINTS.md` or a control instead of a label.
- Tracker layout and config files (`docs/agents/...`), setup prerequisites (CLI auth, runtime tools), existing verification skill if present.
- Missing skill or prerequisite: state it here as a setup action, not silently.

### 5. Non-negotiable rules

Tailor 8–12 rules. Typical set:

- Evidence over claims: every gate names the command or check, the result it needs, and the evidence artifact (CI/check output, eval/formal report, verify evidence). "Compiles" is not done.
- Prefer a deterministic control to a prose rule: types, validators, static checks, tests, formal models, runtime guards, CI and evals. A repeated error becomes a control; agent judgment stays for what tools cannot decide.
- Size controls to tier and risk: the smallest set that catches the expensive failure modes; never a uniform checklist.
- Secrets stay out of chat and git; values go only to `.env.local`/secrets by the wizard or terminal. Tests, fixtures, evals and replays use synthetic or licensed OSS data only, never real client data.
- No scope outside the spec/PRD; new scope becomes a new spec, not an improvisation.
- Specs, architecture, and tickets drive implementation; deviations are reported before making them. The architecture carries types, invariants and the control plan; each ticket carries its guardrail/test and evidence command.
- Behavior changes start with a failing test (TDD); tests are not deleted to get green. Keep tests and CI hermetic (no network, no real credentials).
- Risky behavior ships behind a flag off by default; enable in staging after gates, canary/allowlist before general rollout; test the kill switch and usage/spend caps with a fake provider.
- `/code-review` clean of serious findings, `verify` green against staging, then merge/gate. Run the planned controls and attach their evidence before closing a slice.
- No silent overwrite of architecture/ADRs; record decisions in one home. Update `CONSTRAINTS.md` only for short non-automatable rules; delete dead code and legacy APIs in the change that replaces them.

### 6. Artifacts and paths

Table of artifact, path, produced by, when. Use the repo's real conventions. Include the controls this runbook actually uses and their real paths/commands. Typical entries:

- `GLOSSARY.md`, `docs/adr/NNNN-*.md`
- `.scratch/<slug>/spec.md`, `architecture.md` (includes types, invariants, control plan), `issues/NN-slug.md` (includes guardrail/test + evidence command)
- `.scratch/SPRINT.md` or the configured tracker
- `.claude/skills/verify/` and its features map
- `verification/evidence/<slug>/`
- CI config (for example `.github/workflows/ci.yml` or the repo's CI), lint/type/import-boundary/dead-code config, `scripts/checks/` or equivalent
- for open-source repositories, public-repo files when applicable: `SECURITY.md`, dependency-update config, release/signing/provenance config
- `CONSTRAINTS.md` only when the project keeps non-automatable agent rules; keep it short and tool-first
- `evals/` (runner, labelled synthetic/licensed fixtures, splits) when the project has AI/LLM behavior or eval-gated rules; hold-out sets stay in a separate private store with only manifest/hash in the repo
- threat model (`docs/security/threat-model.md` or repo path), runbooks (`docs/runbooks/`) and pre-production checklist (`docs/checklists/pre-production.md`) when those surfaces are in scope
- this workflow file
- One home per fact: link to ADRs/specs for decisions and limits instead of copying rules into the workflow.

### 7. Setup and current state

- Verified current state: what exists and what does not, including whether there is no repo or project folder yet.
- Audit the control baseline (CI, typecheck, lint, tests, secret scan, existing evals/formal) and record what is missing; if missing, schedule a foundation/guardrails phase before feature slices.
- Greenfield Step 0 commands (in the agreed project folder when none exists yet): `git init`, `.gitignore` (env files, dependencies, build, secrets), initial commit, tracker setup. The runbook lives at the agreed path (next to the PRD or in that folder).
- If the stack is still undecided, name the step that chooses it; derive the real commands from the created repo once it exists, before fixing command-bearing controls.
- `/setup-matt-pocock-skills` prompt if repo setup is missing.
- If `ci-cd-and-automation` is installed, use it as the guide for the CI/deploy baseline prompt; adapt its examples to the repo's stack and take the required checks from `control-plane.md`.
- `/wizard` prompt with exact accounts/secrets to set up, where values go, and "never show secrets in chat".
- Verification skill creation prompt once the first deployable flow exists.
- "Before the first slice" checklist.

### 8. Work map (slices and phases)

- Table: slug, observable outcome, blocked by, risk, driver, status, controls.
- Proposed slices are vertical; avoid layer-only (all DB / all UI) slices. Order by risk and dependency. When there is no repo yet, start with Step 0 bootstrap (and stack choice if undecided) before the foundation/guardrails phase and slices. Put a foundation/guardrails phase ahead of slices when the threat model/architecture/constraints/spikes genuinely unblock them, or when the repo lacks baseline controls (CI, typecheck, lint/tests, secret scan).
- With a clear PRD, synthesize the slices from it; do not invent detail it does not contain. If scope is foggy or only an idea exists, the first work item is `/wayfinder`/`/grill-me`/`/grill-with-docs` rather than invented slices, with slices marked provisional.

### 9. Standard slice cycle

State what applies at this tier:

1. **Planning chat (one chat):** read sources → `/to-spec` (confirm seams; write spec path; include the control plan) → `/architect` if needed (write architecture path with types, invariants and controls) → `/to-tickets` (approve list; each ticket carries guardrail/test and evidence command; publish to issues path) → commit specs/tickets → close/clear.
2. **Build chat (new chat):** `/implement-spec` for a normal slice, or `/poteto-mode` per ticket for a high-risk slice. Pass spec, architecture, tickets, glossary, ADRs, rules and `CONSTRAINTS.md` when present. Implement each ticket's guardrail/test with its behavior. Report closed tickets, `/code-review`, commands and results for the planned controls (CI/typecheck/lint/tests/evals/formal/mutation where applicable), flag/kill-switch state, and the deployment route.
3. **Review:** `/code-review` clean; `/interrogate` with explicit range and attack surfaces if high-risk or chosen as quality bar; fix blockers, re-run. For repeated errors, promote the fix into a control (`/correct`) or a short evaluated rule.
4. **Verification:** update the verification skill if the surface changed (`/maintain-verification-skill`), run `verify` against staging, save evidence; inspect the control-plan evidence; update any formal model if covered code changed (`/maintain-formal-verification-skill`).
5. **Gate and close:** binary gate checklist backed by evidence; flags off by default; update sprint board; commit; `/clear`; `/retro` with at least one concrete environment/control change when a lesson exists.
6. **Flag sequence:** merge behind a flag off → interrogate → fix → enable in staging → verify → production only after the gate, canary/allowlist first; test the kill switch and usage/spend caps with a fake provider; write the rollback path.

### 10. Slice/phase detail

Repeat a block for every slice (Feature may have one block covering its full cycle):

- Heading: number, slug, short title, status.
- Outcome; in scope; out of scope; blocked by; risk/driver.
- **Control plan:** controls selected for this slice's risk (types/static checks/seam tests/golden/property/fuzz/model-based/contract/differential/targeted mutation/evals/formal/runtime invariants/flags) with file/config, command, gate evidence, and what stays with agent judgment; one line for any risky dimension with no control.
- Tag/range setup if interrogation uses a diff: exact `git tag` time and command.
- **Planning chat:** exact copy-paste prompts for `/to-spec`, optional `/architect`, `/to-tickets`; artifact paths; control plan and guardrail/test requirements included.
- **Build:** exact prompt for `/implement-spec` or every per-ticket `/poteto-mode` prompt; spec, architecture, ticket, glossary/ADR paths included; report commands and results for the planned controls and flag state. For `/implement-spec`, explicitly note the architecture path is in the prompt. For a UI slice, name `frontend-ui-engineering` (when installed) as the implementation guide.
- **Review/interrogate:** exact prompt with explicit range, intent, out-of-scope, attack surfaces. State when it runs (before merge/flag). If high-risk, ask what control should have caught each proven finding.
- **Verify:** exact `/maintain-verification-skill` and `verify` request or instruction; journeys; evidence path; inspect control evidence and update formal verification when covered code changed.
- **Flags/rollback:** flag name, default off, activation, kill switch, usage/spend caps tested with a fake provider, rollback.
- **Gate:** checkboxes that can be verified, evidence reference for every planned control, red response.
- **After:** update board, commit, clear, `/retro`.

Every prompt must be copy-paste ready with the project's real strings.

### 11. Controls, risks, flags, formal invariants

State the control hierarchy and promotion rule once in the runbook in the project's language. Then write only the controls this project selected:

- **Control plan table:** risk surface → failure mode → control(s) and where (file/config) → actual command or check → gate/evidence → agent rule if any. Each control names a real path and the project's command; controls not earned by the risk are omitted with one line why.
- **Chosen tests and evals:** list only what applies and where it runs. Keep tests hermetic; fixtures synthetic or licensed OSS only.
- **Formal invariants:** state each property, why tests do not cover it, when `/create-formal-verification-skill` runs, when `/maintain-formal-verification-skill` runs, and what a failure means (model drift vs code bug). Keep to the few invariants whose failure is costly; say in one line if none exists.
- **Runtime, observability and runbooks:** fail-closed boundary validation, invariants, safe logs/metrics/alerts with allowlisted fields and opaque IDs, no raw payloads/code/diffs/prompts/secrets/PII. Add runbooks/on-call/recovery only for operational surfaces in scope.
- **Flags table:** name, default off, activation steps, staging/production conditions, canary/allowlist, kill switch, usage/spend caps tested with a fake provider, rollback.
- **Agent rules:** if `CONSTRAINTS.md` is used, list the short rules that no type/lint/test/CI/runtime guard can decide and how each is evaluated. Keep it short; anything automatable belongs in a control above.

### 12. Gates and evidence

- Gate table: gate name, checkable criteria, evidence location/command, red response.
- Typical gate items: required CI green (typecheck, lint, tests, build/package, secret scan, import boundaries/dead code where present); the slice's control-plan evidence (tests/evals/formal/mutation where planned); flags off by default and kill switch/caps tested with a fake provider where applicable; `verify` evidence from staging; no dead code/legacy API left when replaced; `CONSTRAINTS.md` updated only for non-automatable rules.
- Gates are evidence-based. In deadline mode add target dates and buffer; a date never overrides a red gate.
- Progress update convention (`.scratch/SPRINT.md` or tracker), commit, `/clear`.
- Whole-effort completion checklist includes the baseline controls and the hardening/rollout items in scope (expanded evals, mutation, formal maintenance, restore/rotation, canary/kill switch); evidence is sanitized (no secrets, real client data, raw prompts/code/diffs).
- If `shipping-and-launch` is installed and launch is in scope, use it to build the pre-launch checklist; pair it with the flags/rollback gates from `control-plane.md`.

### 13. Routine, git, tracking

- Daily start/end routine with the sprint board.
- Branch, merge, PR rules; tags used for diff ranges and slicing; commits after planning and after gates.
- Tracker specifics for the repo's configured tracker.
- Close lessons into the environment: `/retro` after a slice; `/correct` when an error repeats; `/no-prose` when agent-facing instructions grow; `/improve-codebase-architecture` after a slice that leaves real structural debt. Remove dead code and legacy APIs in the change that replaces them.

### 14. Troubleshooting

A symptom → response table with concrete responses, covering at least:

- `/code-review` serious finding → fix in fresh chat, rerun review.
- `verify` red → stop, fix, rerun; no skipping.
- `/interrogate` blocker → fix with the proven repro, rerun interrogate.
- Agent challenges architecture/spec → decide as owner, update artifact or reject, never silently drift.
- Session near context limit → `/compact` at phase boundary with explicit preserve list, or fresh chat if artifacts exist.
- Missing skill/command → install/check runtime; never invent slash commands.
- Wizard/script failure → rerun from Git Bash/WSL or have agent fix the generated script.
- Deadline slip → use buffer/flag at risk; do not cut scope or verification; notify board.
- Scope creep → reject, write new spec/ticket.
- Stale verification skill → `/maintain-verification-skill`, rerun.
- Unclear question → ask for a one-sentence user-visible effect, recommended option, tradeoff.
- Repeated agent error or correction → `/correct`; promote to type/lint/test/CI/runtime assertion/eval; if none fits, one short `CONSTRAINTS.md` rule evaluated with 3–5 cases; remove it if it does not improve results.
- Agent-facing prose or rules keep growing → `/no-prose`; convert rules into controls and delete prose that does not change a decision.
- Missing control baseline (no CI/typecheck/tests/secret scan) → add a foundation/guardrails phase before the next feature slice; never claim controls retroactively.
- Tests or CI need real credentials or network → make them hermetic with fakes/local services; separate fast pre-merge checks from slower gate suites.
- Eval or formal check fails → keep the flag/class/change off; fix the code or model; update formal when covered code changes; revert prompt/rule changes that make evals worse.
- Flag or control incident → turn the kill switch off, roll back, verify the kill switch and usage/spend caps with a fake provider, add the missing control or test.

### 15. Prohibitions

Concise, project-relevant anti-patterns paired with the preferred alternative. Pick the ones that apply and keep it short, without repeating section 5:

- Implementing outside the spec → write a new spec or ticket.
- Secrets in chat or git → the wizard writes `.env.local`; secret scanning runs in CI.
- Merging with open blockers → fix and re-run review or interrogation.
- Declaring done from a build → attach control and gate evidence.
- Skipping staging verification → run `verify`.
- Using `/compact` to start a build → open a fresh chat.
- Adding scope → ask the owner.
- Writing a prose rule where a type/lint/test/CI/runtime guard can decide → encode the control.
- Using real client data in fixtures, evals or replay → synthetic or licensed OSS fixtures.
- Blind find/replace on repo-wide changes → AST codemod.
- Adding a new SaaS/subprocessor without an ADR and trust/privacy update → record the decision first.
- Skipping CI, eval, formal or verify evidence to hit a date → use the buffer or re-baseline.
- Copying hosted-service controls into an open-source library, or skipping public-repo supply-chain controls → apply only the risk rows that match.

### 16. Appendices (Program/Product; optional for Feature)

- A. Full completion checklist for the effort.
- B. Command cheatsheet with exact syntax verified in this runtime.
- C. Source documents and glossary references.
- If a control cheat sheet is useful, list exact control commands/config paths once and link the section instead of duplicating them.
- Do not duplicate full prompts already embedded in slice sections; keep one source of truth.

## Update/re-baseline variant

In Update mode, the existing runbook keeps its authority and is amended, not replaced with a blank template:

- New version header, date, and changelog naming what changed and why (scope, architecture, coverage, quality bar, controls, re-baseline).
- Current-state section updated first: completed slices/gates and their evidence stay marked as historical where superseded; open work comes first.
- Proposal records tier re-classification if scope grew, what is preserved, what is rewritten, and any gates moved to the re-baseline.
- Rewrite only the changed sections and prompts; keep unaffected prompts, paths, and completed evidence links intact.
- For a quality/rigor upgrade (foundations, verification, formal invariants, interrogation, flags, guardrails, controls), add it as the next phase or gate before the affected slices, not as retroactive claims.
- When baseline controls (CI, typecheck, lint/tests, secret scan) are missing, add a foundation/guardrails phase with the minimum baseline before the affected slices and note it in the changelog. New controls apply to new work unless the gate is explicitly re-run and recorded.
- Sprint template changes include a short migration note; never overwrite the live `.scratch/SPRINT.md` silently.
- Include a short "what changed from the previous version" list at the top; older version numbers and dates remain historical references, not gates.

## Quick recipe format (in chat, no file unless requested)

- Tier: Quick — one-sentence reason.
- Steps: exact commands/prompts, usually `/tdd` (failing repro/test → minimal fix), the applicable typecheck/lint/tests, `/code-review`, then `verify` if the project has it.
- Done when: red→green test output, checks green, review clean, verify evidence if available.
- Controls: name the few that apply (types/lint/repro test/review/verify). No formal, evals or flags unless the risk is real; then use Feature with the High-risk modifier instead.
- If the user asks for a file, write a short `.scratch/<slug>/WORKFLOW.md` with the same content.

## Content rules for every runbook

- No unresolved placeholders such as `<complete here>`; replace all with real names, paths, scopes, intents.
- Every operational step names its chat mode, exact prompt(s), artifact paths, and checkable done criterion.
- Only skills installed in the runtime; only commands the maps and SKILL.md files support.
- Name only real controls and the project's actual commands verified in the repo or runtime (not generic phrases such as "run tests"); every control has a path/config, command, gate and evidence.
- Use the control plan at the size the risk earns; no real client data in fixtures/evals/replay; keep agent rules short and evaluated.
- Use the user's language; prompts in that language.
- Keep a single source of truth for each prompt; no duplicated blocks that can drift.
- The runbook must open with what to do first or point to it clearly; a fresh chat can start from it with no prior conversation.
- Do not invent market research, discovery, GTM, legal, or compliance work; include only what the scope requires.
