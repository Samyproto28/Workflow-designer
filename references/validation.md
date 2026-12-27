# Validation checklist

Run every check against the runbook (or Quick chat recipe) and the design session. Mark N/A when the tier or input does not need a check. Fix failures. Quick checks only tier, scope, recipe steps and prompts, applicable controls, done evidence and handoff.

## Scope and tier

- [ ] Tier is Quick, Feature, Program or Product with a 1–3 sentence coordination-surface rationale.
- [ ] Modifiers (`tiers.md`) applied: Team owners, High-risk threat model, Brownfield `/blast-radius`, Open source baseline, Foggy no invented slices.
- [ ] No ceremony inflation: Quick no file unless requested; Feature one slice block, no appendices, applicable rows only, §7/§9/§11/§13 trimmed; Program/Product detail from real slices, gates and controls.
- [ ] Scope from the user's docs or answers; out-of-scope explicit; no added discovery, market research, GTM, legal or compliance work.
- [ ] A clear PRD or spec is settled scope; any grill covers only gaps that block slicing.
- [ ] Repo-less: the PRD is the source of truth; Step 0 bootstrap runs in the agreed folder; the runbook path is stated.
- [ ] Vague idea or open decisions: Step 0 first if no repo, then discovery there (`/wayfinder`, `/grill-with-docs`; `/grill-me` only with no working directory); slices provisional, scope not invented. Foggy: concrete Step 0 and discovery/chart prompts, no slice blocks, Update re-baseline after `/to-spec`.
- [ ] Stack undecided: §7 Project commands names the stack-decision step and the phase that fills it; later controls, gates and prompts point there; no invented commands or placeholders.
- [ ] Update reads runbook and repo; version and changelog; preserves completed work, evidence and history; re-checks tier; rewrites only changed sections; never silently overwrites the live SPRINT board.

## Skills and sources

- [ ] Both meta skills read fresh; library routes follow them, including new or renamed skills; a missing meta skill is reported.
- [ ] Named skills and commands exist in this runtime; invocations and session commands use host syntax (`prompt-recipes.md` Host syntax), not recipe shorthand; missing prerequisites are listed as setup actions.
- [ ] Each used skill's `SKILL.md` was read; prompts match its real inputs.
- [ ] Selected skills are the minimal set; maps are not copied wholesale.
- [ ] Any optional guide named from `skill-routing.md` is installed and in scope; an absent guide becomes a requirement in the control plan and gates.
- [ ] Guide guidance is adapted to the stack and real commands; gates come from `control-plane.md`, not a copied pipeline.

## Control plane

- [ ] Control plan sized to tier/risk (baseline plus risk-specific, no uniform checklist); a missing baseline adds a foundation/guardrails phase before feature slices for Feature/Program/Product (compact Feature); Quick only applicable checks in place.
- [ ] Repeated errors become controls; judgment rules only where no tool fits, short, with 3–5 eval cases. `CONSTRAINTS.md` is the quality bar with `constraint-driven-development` (floor + numeric thresholds and `Checked by` commands, mirrored in the control plan), else only judgment rules.
- [ ] Every control names a real path or config, actual command or check (not "run tests"), gate and evidence; with stack undecided, stack-dependent path/config and command cells point to §7 Project commands.
- [ ] Tests and CI are hermetic; fixtures are synthetic or licensed OSS; no real client data; sealed hold-out stays outside the repo with manifest or hash only.
- [ ] Evals gate AI/LLM behavior and prompt, skill or model changes (labelled positives and negatives, sealed hold-out, threshold, revert rule); agent-rule evals use 3–5 cases.
- [ ] Formal verification covers 1–3 concrete invariants with create and maintain steps and failure meaning, or is omitted with a reason.
- [ ] Risk controls match: fail-closed boundaries; allowlisted logs/metrics with no raw payloads, code, diffs, prompts, secrets or PII; flags off with canary/allowlist and kill switch; caps only for money, quotas or metered usage with §9.6 test evidence; rollback, restore drill and rotation where surfaces exist; new SaaS only with ADR and trust/privacy update.
- [ ] Open-source repos have public-repo controls; hosted-service controls only when a hosted service or user data exists.
- [ ] Gates require control evidence and sanitized artifacts; no control is a slogan without a command or evidence path.
- [ ] Update adds a foundation/guardrails phase before affected slices when baseline controls are missing; preserves history; no retroactive compliance claim.

## Steps, prompts and artifacts

- [ ] Every operational step has chat mode, exact prompts, artifact paths or tracker references, and a checkable done criterion. Foggy: Step 0 and discovery/chart are exact; slices come after `/to-spec` via Update re-baseline; the per-ticket pattern may name the chart's map reference in words.
- [ ] No placeholders (`<...>`, `{...}`, "completar") remain, except §7 Project commands rows filled later; a Foggy per-ticket pattern may say "the map URL or number the chart returns".
- [ ] Spec, ticket and architecture refs follow `docs/agents/issue-tracker.md`: local paths deterministic; external real published links or §6 Published references slots filled at publication, never invented numbers; control, CI and verification paths real or created by Step 0 or the foundation phase; consistent. Foggy names the Update re-baseline for slices, spec and tickets.
- [ ] Commands, prompts and gates use real project commands (scripts, Makefile, CI), never "run tests"; with stack undecided they point to §7 Project commands.
- [ ] No prompt relies on prior chat history; each is self-contained with pointers.
- [ ] Full prompts exist once; no drifting copies.
- [ ] Prompts follow `prompting.md` as adapted in `prompt-recipes.md` and pass its consistency check against spec, architecture, tickets, control plan, gates and other prompts: no ambiguity, contradiction or missing path, boundary, command or evidence.
- [ ] Spec has risk → control map and test seams, no paths or snippets; architecture has types, boundaries, invariants, paths and configs, real commands and gate evidence; tickets have guardrail/test and evidence command, no paths; behavior or risk prompts require control and evidence.

## Session and workflow rules

- [ ] Planning chain (grill or discovery → to-spec → architect → to-tickets) is one chat; build is fresh; `/compact` never switches to build.
- [ ] `/architect` output has an explicit saved path, appears in every build prompt (`implement-spec` does not auto-read it), and is not inside tickets.
- [ ] Drivers: `/implement-spec` for normal slices; `/poteto-mode` per ticket for High-risk; `/tdd` and `/code-review` as applicable.
- [ ] Every `/code-review` prompt uses one fixed-point ref (slice-start tag, base or SHA), never a range; the tag exists before the slice; `/interrogate` ranges match timing (pre-merge `base...branch`, post-merge `<slug>-start..HEAD`).
- [ ] High-risk order matches §9.6 (flag-off merge → interrogate range → fix → staging → verify on target → production after gate with canary or allowlist); §5 and §10 do not invert it; kill switch and applicable caps have test evidence; rollback defined.
- [ ] Interrogate prompts include a valid timing range, intent, out-of-scope, attack surfaces, and "only proven findings / no fixes"; used only where justified.
- [ ] Verification lifecycle matches §9.4: created once at first deployable flow; slice updates touch only changed features/harness then run `verify` on §7 target; full maintain periodic; evidence under `verification/evidence/<slug>/`; formal skill in-slice, full maintain only after skipped changes, merges or drift.
- [ ] Formal verification appears only for concrete invariants with create and maintain triggers; omitted if none.
- [ ] Wayfinder only for real fog; chart prompt separate from reusable per-ticket pattern (one decision ticket per fresh session); `/to-spec` after no decision tickets remain; no ticket enumeration before the chart; `/grill-with-docs` only when decisions are open, not default per slice.
- [ ] Deadlines and gates match the mode; gates are binary, evidence-based and have a red response.
- [ ] Promotion loops where relevant: `/retro` in the session before `/clear`, `/correct`, `/no-prose`, `/improve-codebase-architecture`; repeated errors not answered with prose only.

## Output and handoff

- [ ] Runbook is in the user's language (Quick: the chat recipe); path is new or approved; existing workflow was not overwritten without permission.
- [ ] Optional starters (`AGENTS.md` pointer, `.scratch/SPRINT.md`) only if approved; no other files touched; SPRINT follows the §13 shape, with the Update migration note when the template changed.
- [ ] No secrets in the runbook or repo; wizard routes values to the env file (`.env` default or `ENV_FILE`) and secrets storage; `.gitignore` covers it.
- [ ] In a repo, `git status` shows only intended files changed; nothing committed.
- [ ] Handoff gives tier and why, control-plan summary, files written, assumptions, and the next three actions including the first prompt for a new chat.
