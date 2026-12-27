# Validation checklist

Run every check against the written runbook before handoff. Fix failures; do not hand off with a known failure.

## Scope and tier

- [ ] Tier is one of Quick, Feature, Program, Product, with a 1–3 sentence rationale tied to coordination surface.
- [ ] Modifiers are applied (deadline/evidence, greenfield/brownfield, high-risk, fog, existing specs, open source, solo/team) and reflected in the runbook.
- [ ] The runbook does not inflate ceremony: Quick has no file unless requested; Feature stays short; Program/Product length comes from concrete slices, gates, and controls.
- [ ] Scope comes from the user's docs or answers; out-of-scope is explicit; no market research, discovery, GTM, legal, or compliance work was added unless it is in scope.
- [ ] Clear PRD or spec is treated as settled scope: slices come from it and any grill is limited to gaps that block slicing.
- [ ] Repo-less start works: a named or attached PRD is read as the source of truth; with no repo yet, the runbook opens with Step 0 bootstrap in the agreed folder and states where the runbook lives.
- [ ] With only a vague idea or open product decisions, the first work item is `/wayfinder`, `/grill-me` (no repo) or `/grill-with-docs` (repo) and proposed slices are marked provisional; scope is not invented.
- [ ] When the stack is still undecided, the runbook names the step that decides it and derives real commands from the created repo instead of inventing commands or leaving placeholders.
- [ ] Update mode reads the existing runbook and repo state; version/changelog records the changes; completed work, evidence, and history are preserved; tier is re-checked; only changed sections are rewritten; the live SPRINT board is not overwritten silently.

## Skills and sources

- [ ] Both meta skills were read fresh this run (ask-matt and poteto-help) and library routes follow them, including any skill newly added or renamed by the libraries; a missing meta skill is reported.
- [ ] Every skill/command named exists in this runtime; invocation syntax matches the maps/runtime; missing prerequisites are listed as setup actions.
- [ ] Each skill used has its own SKILL.md read before its prompts/rules were written; prompts match its real inputs.
- [ ] Selected skills are the minimal set; maps are not copied wholesale into the runbook.
- [ ] Any optional guide or quality-bar skill named (from `skill-routing.md`) is installed and in scope; otherwise the requirement is expressed through the control plan and gates.
- [ ] Guidance from optional guides is adapted to the repo's stack and real commands; gates come from `control-plane.md`, not from a copied full pipeline.

## Control plane

- [ ] A control plan is present and sized to tier and risk: baseline plus risk-specific controls; no uniform checklist. When baseline controls are missing, a foundation/guardrails phase exists before feature slices with the minimum from `control-plane.md` (compact for Feature).
- [ ] The hierarchy and promotion rule are applied: repeated errors become controls; agent-judgment rules exist only where no tool fits, stay short in `CONSTRAINTS.md` if used, and have 3–5 evaluation cases.
- [ ] Every control names a real path/config, the project's actual command or check (not a generic phrase like "run tests"), its gate, and its evidence.
- [ ] Tests and CI are hermetic (no network, no real credentials); fixtures are synthetic or licensed OSS; no real client data in evals or replay; any sealed hold-out stays outside the repo with manifest/hash only.
- [ ] Evals are gated where AI/LLM behavior or prompt/skill/model changes exist (labelled positives and negatives, sealed hold-out, threshold, revert rule); agent-rule evals use 3–5 saved cases.
- [ ] Formal verification covers concrete high-value invariants (1–3) with create/maintain steps and failure meaning, or is omitted with a reason.
- [ ] Runtime, observability and release controls match risk: fail-closed boundaries, allowlisted logs/metrics without raw payloads/code/diffs/prompts/secrets/PII; flags off by default with canary/allowlist, kill switch and spend/usage caps tested with a fake provider; rollback, restore drill and secret rotation where those surfaces exist; no new SaaS/subprocessor without ADR and trust/privacy update.
- [ ] For open-source repositories, public-repo controls are present (fork-safe CI, dependency and secret hygiene, branch/owner review, release integrity, private vulnerability reporting); hosted-service controls are added only if a hosted service or user data exists.
- [ ] Every gate requires control evidence and sanitized artifacts; no control is a slogan without a command or evidence path.
- [ ] Update mode adds a foundation/guardrails phase before affected slices when baseline controls are missing, preserves historical evidence, and does not claim retroactive compliance.

## Steps, prompts, and artifacts

- [ ] Every operational step states chat mode (new chat / same chat), exact prompt(s) in code blocks, artifact paths, and a checkable "done when".
- [ ] No unresolved placeholders (`<...>`, `{...}`, "completar") remain anywhere in the runbook.
- [ ] Paths are real (`.scratch/<slug>/spec.md`, `architecture.md`, `issues/...`, control/CI paths, verification paths, tracker paths), or explicitly created by Step 0 when there is no repo yet, and consistent across sections.
- [ ] Control commands, prompts and gates use the project's real commands (package scripts, Makefile, CI config); generic phrases such as "run tests" are replaced.
- [ ] No prompt relies on prior chat history; each is self-contained with pointers.
- [ ] Full prompts exist once; no duplicated copies that could drift.
- [ ] Architecture names types, boundaries, invariants and the control plan; each ticket carries its guardrail/test and evidence command; behavior or risk prompts require their control and evidence.

## Session and workflow rules

- [ ] Planning chain (grill/discovery → to-spec → architect → to-tickets) is one unbroken chat; build is a fresh chat; `/compact` is not used to switch into build.
- [ ] `/architect` output has an explicit saved path; that path is included in tickets and in every build prompt (implement-spec does not auto-read it).
- [ ] Drivers match risk: `/implement-spec` for normal slices; `/poteto-mode` per ticket for high-risk; `/tdd` and `/code-review` included as applicable.
- [ ] High-risk sequence is right: flag off → merge → `/interrogate` with explicit diff range → fix blockers → enable in staging → `verify` → production only after the gate and canary/allowlist first; kill switch and usage/spend caps tested with a fake provider; rollback path defined.
- [ ] Interrogate prompts include range, intent, out-of-scope, attack surfaces, and "only proven findings / no fixes"; used only where justified.
- [ ] Verification lifecycle is complete: create once when runnable/deployable; maintain per behavior change; run against staging; evidence path given.
- [ ] Formal verification appears only for concrete invariants, with when to create and when to maintain; omitted if none.
- [ ] `/wayfinder` appears only for real fog; `/grill-with-docs` only when decisions are open, not per slice by default.
- [ ] Deadlines and gates are consistent with the chosen mode; gates are binary/evidence-based with red responses.
- [ ] Promotion loops are present where relevant: `/retro`, `/correct`, `/no-prose`, `/improve-codebase-architecture`; no repeated error is answered only with more prose.

## Output and handoff

- [ ] Runbook written in the user's language; file path new or explicitly approved; existing workflow was not overwritten without permission.
- [ ] Optional starter files (`AGENTS.md` pointer, `.scratch/SPRINT.md`) only if approved; no other files touched.
- [ ] No secrets or credentials in the runbook or repo; wizard instructions route secrets to `.env.local`/secrets.
- [ ] In a repo, `git status` confirms only the intended files changed; nothing committed.
- [ ] Handoff gives tier and why, control-plan summary, files written, assumptions, and the next three actions including the first prompt to use in a new chat.
