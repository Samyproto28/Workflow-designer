# Runbook template

The runbook is the single operational document for the effort; write it in the user's language. Length follows tier: Quick is a chat recipe (no file unless requested); Feature is compact by structure (one slice block, no appendices, only its slice's rows, §7/§9/§11/§13 trimmed); Program and Product carry full detail because slices, prompts and gates are concrete. Do not pad.

Designer notes (not copied into the runbook): choose controls with `control-plane.md`. Each section is a shape to fill with real project content.

## Required sections

All sections 1–16 are required for Program and Product. Feature uses all except optional §16, with §7, §9, §11, §13 and §14 compact and one slice block. Quick uses only the Quick recipe at the end.

## Section contents

### 1. Header and authority

- Title, version, date, workspace root (repo root or agreed project folder if no repo), PRD/spec path if any, one-paragraph scope.
- Authoritative sources in precedence (PRD/spec over notes; runbook over chat summaries).
- Delivery mode: Deadline-driven (dates are targets; evidence decides gates) or Evidence-driven (dates optional).
- Open decisions: use the listed default and record an ADR; agents never invent scope.
- Note any pointer added to `AGENTS.md` or `CLAUDE.md`.

### 2. How to use and session protocol

- Fresh-chat reading order: this runbook → source-of-truth docs → `GLOSSARY.md`/ADRs → current slice artifacts.
- Files are the memory; every new chat gets its exact prompt, never "continue what we were doing".
- Sessions: planning chain in one chat; build in a new chat; `/clear` after a committed gate; `/compact` only at a phase boundary inside long planning, never to switch to build.
- How progress is tracked (for example `.scratch/SPRINT.md`) and when updated; optional one-sentence pointer for a fresh chat.

### 3. Scope, success, non-goals, assumptions

- In scope as observable outcomes; out of scope including tempting PRD exclusions; whole-effort done definition; assumptions and open decisions with defaults.
- Deadline-driven: feasibility check (effort vs capacity), uncertainty, buffer and fallback.

### 4. Roles, skills, prerequisites

- **User:** owner, decision-maker, tester-as-user, gate. **Agents:** design, build, test, review, evidence. Team only if applicable.
- Skills table: exact name or command in host syntax, purpose, where used, global (user-level) or project-local install. Verified installed skills only; note verified meta skills (`ask-matt`, `poteto-help`). Optional guides follow `skill-routing.md` include/skip rules; if absent or out of scope, turn the requirement into a control-plan gate, not a label; `CONSTRAINTS.md` keeps only the non-automatable remainder.
- Tracker layout and config (`docs/agents/...`), setup prerequisites (CLI auth, runtime tools), existing verify skill; missing skill or prerequisite listed as a setup action.

### 5. Non-negotiable rules

Tailor 8–12 rules. Typical set:

- Evidence over claims: every gate names the check, expected result and evidence artifact; "compiles" is not done.
- Prefer deterministic controls: types, validators, static checks, tests, formal models, runtime guards, CI, evals. Repeated errors become controls; judgment covers what tools cannot decide.
- Size controls to tier and risk; never a uniform checklist.
- Secrets stay out of chat and git; values go only to the project env file (`.env` default; wizard `ENV_FILE` overrides) or secrets storage through wizard or terminal. Fixtures, evals and replays use synthetic or licensed OSS data only.
- No scope outside spec or PRD; new scope becomes a new spec.
- Specs, architecture and tickets drive implementation; report deviations first. Architecture carries types, invariants and control plan; tickets carry guardrail/test and evidence command.
- Behavior changes start with a failing test; never delete tests to get green; tests and CI stay hermetic.
- High-risk behavior follows §9.6: off by default, canary or allowlist before rollout, kill switch tested, spend caps tested where money, quotas or metered usage exist.
- `/code-review` clean of serious findings with its fixed point named; normal slices verify green on the verification target before merge or gate; High-risk follows §9.6. Attach planned control evidence before closing a slice.
- No silent overwrite of architecture or ADRs; one home per decision. `CONSTRAINTS.md` carries the quality bar with `constraint-driven-development` (floor plus numeric thresholds and `Checked by` commands) or short non-automatable rules; delete dead code and legacy APIs in the replacing change.

### 6. Artifacts and paths

Table of artifact, path, produced by, when; use repo conventions and real paths and commands for the controls this runbook uses. Typical entries:

- `GLOSSARY.md`, `docs/adr/NNNN-*.md`.
- Spec, architecture and tickets per `docs/agents/issue-tracker.md`. Local markdown: `.scratch/<slug>/spec.md`, `.scratch/<slug>/architecture.md` (types, invariants, control plan), `.scratch/<slug>/issues/NN-slug.md` (guardrail/test and evidence command).
- **Published references (external tracker):** spec row plus one row per ticket; the planning chat records issue number or URL right after `/to-spec` and `/to-tickets` publish, before closing. Prompts use these links or point here in words until filled; local markdown uses the deterministic paths.
- `.scratch/SPRINT.md` or the configured tracker.
- Verify skill at the host project-skill path with its features map (for example `.claude/skills/verify/` on Claude Code, `.agents/skills/verify/` on Codex or Antigravity); `verification/evidence/<slug>/`.
- CI config (for example `.github/workflows/ci.yml`), lint, type, import-boundary and dead-code config, `scripts/checks/`.
- Open-source files when applicable: `SECURITY.md`, dependency-update config, release, signing or provenance config.
- `CONSTRAINTS.md` when using `constraint-driven-development` (floor plus numeric thresholds and commands, mirrored in control plan and CI) or for short non-automatable rules.
- `evals/` for AI/LLM behavior or eval-gated rules; hold-out in a separate private store with manifest or hash only.
- Threat model (`docs/security/threat-model.md` or repo path), `docs/runbooks/`, `docs/checklists/pre-production.md` when in scope.
- This workflow file. One home per fact: link ADRs or specs instead of copying decisions.

### 7. Setup and current state

- Verified current state, including no repo or project folder yet.
- Control baseline audit (CI, typecheck, lint, tests, secret scan, evals or formal); if missing, schedule a foundation/guardrails phase before feature slices.
- Greenfield Step 0 (agreed folder if none exists): create the folder, `git init`, `.gitignore` (env, dependencies, build, secrets), run `/setup-matt-pocock-skills` (tracker, repo docs), commit setup files. Runbook lives at the agreed path (next to the PRD or in that folder).
- `/setup-matt-pocock-skills` prompt if repo setup is missing.
- **Project commands:** table `Purpose | Command | Where defined` for install, typecheck, lint, tests, build, secret scan, run and risk-specific checks. With stack decided and repo present, fill it with real commands from scripts, Makefile or CI. With stack undecided, this block alone may defer, naming the stack-decision step and the filling phase; later controls, gates and prompts reference it; no stack-specific commands appear elsewhere.
- **Verification target:** staging or preview URL if the product deploys, otherwise the launch the verify skill defines (local CLI, library, app). If it does not exist, name the foundation phase or first deployable slice that creates it. With no runnable surface, say so in one line instead.
- If `ci-cd-and-automation` is installed, it guides the CI/deploy baseline prompt; take required checks from `control-plane.md`.
- `/wizard` prompt with exact accounts and secrets, where values go, never show secrets in chat.
- Verify-skill creation prompt once the first deployable flow exists; "Before the first slice" checklist.

### 8. Work map (slices and phases)

- Table: slug, observable outcome, blocked by, risk, driver, status, controls; Team adds Owner.
- Vertical slices (not layer-only), ordered by risk and dependency. No repo yet: Step 0 (project folder, `git init`, `.gitignore`, `/setup-matt-pocock-skills`) precedes stack choice if undecided, foundation/guardrails, slices. Put foundation/guardrails ahead when baseline controls are missing (`control-plane.md`) or when threat model, architecture, constraints or spikes unblock.
- Clear PRD: synthesize slices, invent no detail. Foggy or idea only: Step 0 first if no repo, then discovery in that folder (`/wayfinder` or `/grill-with-docs`; `/grill-me` only with no working directory); slices provisional. A Foggy work map stops at discovery and `/to-spec`: no §10 slice blocks. Include only the chart-only prompt and the reusable per-ticket pattern (one decision ticket per fresh session, using the map URL or number the chart returns); `/to-spec` after no decision tickets remain. After `/to-spec`, re-run `workflow-designer` in Update mode for real slices, controls and gates before the first build.

### 9. Standard slice cycle

State what applies at this tier:

1. **Planning chat (one chat):** tag the base `git tag <slug>-start`. Read sources → `/to-spec` (confirm seams; publish to tracker with risk → control map and test seams, no paths) → `/architect` if needed (`.scratch/<slug>/architecture.md`: types, invariants, paths/configs, commands) → `/to-tickets` (approve list; tickets carry guardrail/test and evidence command; publish) → record external refs in §6 and board → commit local artifacts → close or clear.
2. **Build chat (new):** `/implement-spec` for a normal slice or `/poteto-mode` per ticket for High-risk. Pass spec and tickets (or §6 refs), architecture, glossary, ADRs, rules and `CONSTRAINTS.md` if present. Implement each ticket's guardrail/test with its behavior. Report closed tickets, `/code-review`, commands and results for planned controls (CI, typecheck, lint, tests, evals, formal, mutation), flag and kill-switch state, and deploy route.
3. **Review:** `/code-review` clean with fixed point named (slice-start tag, base or SHA); `/interrogate` with explicit range and attack surfaces if High-risk or quality bar; fix blockers, re-run. Repeated errors become a control (`/correct`) or a short evaluated rule.
4. **Verification:** create the verify skill if this is the first deployable flow and none exists; if the surface changed, update only touched feature files or harness and run `verify` on the §7 target, saving evidence under `verification/evidence/<slug>/`. Before the first deployable flow the gate is CI plus planned controls. Inspect control-plan evidence. Run or update the project's formal skill when covered code changes; `/maintain-formal-verification-skill` only after a skipped change, merge or drift. `/maintain-verification-skill` is a periodic full-map pass, not per slice.
5. **Gate and close:** evidence-backed binary gate checklist; flags off by default; update board; commit; `/retro` in this session (at least one concrete environment or control change when a lesson exists); then `/clear`.
6. **Flag sequence (High-risk, canonical):** flag-off merge → `/interrogate` with explicit range → fix blockers → enable in staging → `verify` on the verification target → production after the gate, canary or allowlist first. Test the kill switch and, where money, quotas or metered usage exist, caps with a fake provider. Write the rollback path. §5 and §10 point here; state no other order.

### 10. Slice/phase detail

Repeat a block per slice (Feature may use one block for its full cycle). In a Foggy runbook with provisional slices, write only the Step 0 and discovery/chart phase block (exact prompts from §8), omit slice blocks, and end with the Update re-baseline after `/to-spec`:

- Heading: number, slug, short title, status; outcome, in and out of scope, blocked by, risk and driver.
- **Control plan:** controls selected for this slice's risk (from `control-plane.md`) with file or config, command, gate evidence and agent judgment; one line for any risky dimension without a control.
- **Brownfield impact (existing contract change or data/schema migration):** exact `/blast-radius {change}` prompt before `/to-spec` or `/architect`; feed proven risks into scope and control plan.
- **Slice-start tag:** `git tag <slug>-start` on the base commit before the slice; single fixed point for `/code-review`; start of the post-merge `/interrogate` range (`git diff <slug>-start..HEAD`); pre-merge interrogate uses `git diff <base>...<branch>`.
- **Planning chat:** exact prompts for `/to-spec`, optional `/architect`, `/to-tickets`; artifact references; control plan and guardrail/test requirements; after publishing, record spec and ticket refs in §6 (external tracker) before closing.
- **Build:** exact prompt for `/implement-spec` or each per-ticket `/poteto-mode`; spec and ticket refs or paths, architecture path, glossary and ADR paths; report commands and results for planned controls and flag state. State the architecture path in the `/implement-spec` prompt. UI slices name `frontend-ui-engineering` when installed.
- **Review/interrogate:** exact `/code-review` prompt with one fixed-point ref (slice-start tag, base or SHA); exact `/interrogate` prompt with range, intent, out-of-scope and attack surfaces when applicable. Timing: normal slices review before merge; High-risk merges behind the flag off, then interrogates before enabling staging (§9.6). High-risk asks what control should have caught each proven finding.
- **Verify:** exact prompt or instruction for the slice verify update (or first creation) and `verify` on the §7 target; journeys; evidence path; inspect control evidence; formal run, update or full maintenance per §9.4.
- **Flags/rollback:** flag name, default off, activation, kill switch, rollback, and per §9.6 caps where money, quotas or metered usage exist.
- **Gate:** verifiable checkboxes, evidence reference per planned control, red response. **After:** update board, commit, `/retro` in this session, then clear.

Every prompt is copy-paste ready with real project strings; a Foggy per-ticket pattern may refer in words to the map reference the chart returns.

### 11. Controls, risks, flags, formal invariants

State the control hierarchy and promotion rule once in the runbook's language; then write only this project's selected controls:

- **Control plan table:** risk surface → failure mode → control(s) and where (file or config) → actual command or check → gate and evidence → agent rule if any. Real path and command per control; omit unearned controls with a one-line reason. While the stack is undecided, stack-dependent paths and commands point to the §7 Project commands block.
- **Tests and evals:** only what applies and where; hermetic tests; synthetic or licensed OSS fixtures only.
- **Formal invariants:** property, why tests miss it, when `/create-formal-verification-skill` runs, how the project formal skill runs in-slice on covered changes, when full `/maintain-formal-verification-skill` runs (skipped change, merge, drift, maintenance pass), and failure meaning (drift or bug). Keep the few costly invariants; one line if none.
- **Runtime, observability and runbooks:** fail-closed boundary validation, invariants, safe logs, metrics and alerts with allowlisted fields and opaque IDs, no raw payloads, code, diffs, prompts, secrets or PII. Runbooks, on-call or recovery only for operational surfaces in scope.
- **Threat model (High-risk):** path, date, review owner, threats and controls per surface; link to gates.
- **Flags table:** name, default off, activation, staging and production conditions, canary or allowlist, kill switch, rollback, applicable usage or spend caps.
- **Agent rules:** short rules no type, lint, test, CI or runtime guard decides and how each is evaluated; point to `CONSTRAINTS.md`. With `constraint-driven-development`, it also carries floor plus numeric thresholds with `Checked by` commands, mirrored in the control table.

### 12. Gates and evidence

- Gate table: name, checkable criteria, evidence location or command, red response; Team adds Owner.
- Typical gates: required CI green (typecheck, lint, tests, build/package, secret scan, import boundaries or dead code where present); slice control-plan evidence (tests, evals, formal, mutation where planned); flags off by default with kill switch and applicable caps tested per §9.6; `verify` evidence from the §7 target; no dead code or legacy API left when replaced; `CONSTRAINTS.md` updated when the quality bar changes or for non-automatable rules.
- Gates are evidence-based; deadline mode adds target dates and buffer, never overrides a red gate. Progress: update board or tracker, commit, `/clear`.
- Whole-effort checklist: baseline controls and in-scope hardening or rollout (expanded evals, mutation, formal maintenance, restore, rotation, canary, kill switch); sanitized evidence (no secrets, real client data, raw prompts, code or diffs).
- If `shipping-and-launch` is installed and launch is in scope, use it for the pre-launch checklist paired with flags and rollback gates from `control-plane.md`.

### 13. Routine, git, tracking

- Daily start and end with the sprint board; branch, merge and PR rules; tags for diff ranges and slicing; commits after planning and gates; tracker specifics for the configured tracker.
- Close lessons: `/retro` after a slice; `/correct` on repeated errors; `/no-prose` when agent instructions grow; `/improve-codebase-architecture` after structural debt; delete dead code and legacy APIs in the replacing change.
- **Sprint board template (starter `.scratch/SPRINT.md`, when approved):** project name, version, date, current phase or slice; table `slug | status | gate | evidence | blocker | next action`; a `Migration notes` section. Update it at each gate and phase change. Update mode keeps existing rows and evidence, adds a short migration note, applies the new columns, and never silently overwrites the live board.

### 14. Troubleshooting

A symptom → response table with concrete responses; include only the rows that apply, for example:

- `/code-review` serious finding → fix in a fresh chat, rerun review.
- `verify` red → stop, fix, rerun; never skip.
- `/interrogate` blocker → fix with the proven repro, rerun interrogate.
- Architecture or spec challenge → owner decides, update the artifact or reject; no silent drift.
- Context near limit → `/compact` at a phase boundary with an explicit preserve list, or a fresh chat if artifacts exist.
- Missing skill or command → install or check the runtime; never invent slash commands.
- Wizard or script failure → rerun from Git Bash or WSL, or have the agent fix the generated script.
- Deadline slip → use the buffer or flag at risk; never cut scope or verification; notify the board.
- Scope creep → reject; write a new spec or ticket.
- Stale verify skill → update touched features or run `/maintain-verification-skill`; rerun `verify`.
- Unclear question → ask the one-sentence user-visible effect, recommended option and tradeoff.
- Repeated agent error or correction → `/correct`; promote to type, lint, test, CI, runtime assertion or eval; fallback is one short `CONSTRAINTS.md` rule with 3–5 evaluation cases; drop it if results do not improve.
- Growing agent-facing prose or rules → `/no-prose`; convert rules into controls and delete prose that changes no decision.
- Tests or CI need network or real credentials → make them hermetic with fakes or local services; split fast pre-merge checks from slower gate suites.
- Eval or formal check fails → keep the flag, class or change off; fix the code or model; update formal for covered code changes; revert prompt or rule changes that make evals worse.
- Flag or control incident → turn the kill switch off, roll back, verify the kill switch and applicable caps, add the missing control or test.

### 15. Prohibitions

Concise, project-relevant anti-patterns paired with the preferred alternative. Pick only those that apply and that section 5 does not already state:

- Merging with open review or interrogation blockers → fix and re-run the review or interrogation.
- Using `/compact` to start a build → open a fresh chat.
- Blind find or replace on repo-wide changes → AST codemod.
- Adding a new SaaS or subprocessor without an ADR and trust or privacy update → record the decision first.
- Copying hosted-service controls into an open-source library, or skipping public-repo supply-chain controls → apply only the risk rows that match.

### 16. Appendices (Program/Product; optional for Feature)

- A. Full completion checklist for the effort. B. Command cheatsheet with exact syntax verified in this runtime. C. Source documents and glossary references.
- A control cheat sheet lists exact commands and config paths once and links their section. Do not duplicate full prompts already embedded in slice sections; keep one source of truth.

## Update/re-baseline variant

In Update mode, the existing runbook keeps its authority and is amended, not replaced with a blank template:

- New version header, date and changelog naming what changed and why (scope, architecture, coverage, quality bar, controls, re-baseline).
- Current state first: completed slices, gates and evidence stay historical where superseded; open work comes first. The proposal records tier re-classification if scope grew, what is preserved or rewritten, and gates moved to the re-baseline.
- Rewrite only changed sections and prompts; keep unaffected prompts, paths and completed evidence links intact.
- A quality or rigor upgrade (foundations, verification, formal invariants, interrogation, flags, guardrails, controls) becomes the next phase or gate before the affected slices, never a retroactive claim.
- Missing baseline controls: add a foundation/guardrails phase with the minimum baseline before the affected slices and note it in the changelog. New controls apply to new work unless the gate is explicitly re-run and recorded.
- Sprint board changes follow §13 (short migration note, never overwrite the live `.scratch/SPRINT.md`). Put a short "what changed from the previous version" list at the top; older versions and dates stay historical references, not gates.

## Quick recipe format (in chat, no file unless requested)

- Tier: Quick, with a one-sentence reason.
- Steps: exact commands and prompts: tag the base `git tag quick-start`, `/tdd` (failing repro or test → minimal fix), applicable typecheck, lint and tests, `/code-review quick-start`, then `verify` if the project has it, on its verification target.
- Done when: red → green test output, checks green, review from `quick-start` clean, verify evidence if available.
- Controls: the few that apply (types, lint, repro test, review, verify). No formal, evals or flags unless the risk is real; then use Feature with the High-risk modifier instead.
- If the user asks for a file, write a short `.scratch/<slug>/WORKFLOW.md` with the same content.

## Content rules for every runbook

- No unresolved placeholders such as `<complete here>`; only §7 Project commands rows may name the step filling them while the stack is undecided.
- Every operational step names chat mode, exact prompts, artifact paths or tracker references, and a checkable done criterion.
- Every prompt follows `poteto-help`'s `prompting.md` as adapted in `prompt-recipes.md` and its consistency check against spec, architecture, tickets, controls, gates and other prompts: no ambiguity, incongruence or gap.
- Only installed skills and supported commands; only real controls and verified commands (stack undecided points to §7 Project commands). Use the user's language; one source per prompt; no invented market research, discovery, GTM, legal or compliance work.
- The runbook opens with the first action or a clear pointer; a fresh chat can start from it with no prior conversation.
