---
name: workflow-designer
description: "Design a detailed, risk-sized agent development workflow and runbook from a repo, a PRD, or an idea, using Matt Pocock's and pstack's skill libraries plus installed optional guides."
disable-model-invocation: true
---

# Workflow Designer

Designs the delivery workflow for one project or feature, including the deterministic controls that let the codebase catch its own mistakes, sized to risk, and writes it as a **runbook** the user follows across fresh chats. The runbook is the deliverable; do not implement product code, decide product scope, or execute its phases.

Two modes:

- **Create** — no usable runbook exists; build one from the workspace or the user's documents (PRD, brief, spec, idea) and the two skill maps.
- **Update** — a runbook exists (for example `WORKFLOW.md` or `WORKFLOW-<PROJECT>.md`); revise, extend or re-baseline it as scope, architecture, risk or quality bar changes, without erasing completed work, history or evidence.

Inputs it handles (a repo is not a prerequisite):

- **Repo** — existing codebase or empty initialized repo.
- **PRD/spec only** — an attached or named document; there may be no repo or project folder yet.
- **Vague idea** — no document; scope is open, with or without a repo.

"Detailed workflow to develop my product" from a PRD is **Product + Existing specs** (add **Greenfield** when there is no repo yet); from an idea only it is **Foggy** (also **Greenfield** when no repo exists).

## 1. Read the ground

Inspect the workspace and inputs first; ask only what files and commands cannot answer. A git repo is not required.

- Attached or named inputs: read the PRD, brief, notes or spec first and record exact paths. They are authoritative for scope, constraints and stack decisions; a clear PRD replaces discovery.
- Git state: `git status`, branch, `git log --oneline -10`; note if git is not initialized or no repo or project folder exists.
- Existing context and plans: `AGENTS.md` or `CLAUDE.md`, `README*`, `docs/`, `docs/agents/issue-tracker.md`, `GLOSSARY.md`, `docs/adr/`, `.scratch/`, `WORKFLOW*.md`, PRD and specs, the project verification skill at the host's project-skill path (for example `.claude/skills/verify/` on Claude Code), `verification/`.
- Control baseline: CI config, lint, typecheck, import-boundary and dead-code setup, test and eval runners, `CONSTRAINTS.md`, flags and kill switches, observability config, scripts. Record what is enforced and what is missing.
- Runtime skills: use the host's skill catalog or loader first. Without a catalog, inspect the host's documented project and user skill directories and the pstack package or plugin or wherever ask-matt and pstack are installed; never assume another host's paths. Check that likely skills are present, including optional guides in `references/skill-routing.md`. Record the host's invocation syntax for skills and session commands (`/clear`, `/compact` and equivalents) from host docs and, when present, `poteto-mode`'s runtime mapping.

If a workflow file exists, read it end to end and record version and changelog, completed slices and gates, cited evidence, blockers, named controls, and drift against the repo (`git log`, `.scratch/SPRINT.md`, artifacts, verification evidence).

These meta skills own routing for their libraries. Read both fresh every run: new, renamed or removed skills enter through them, not through a local snapshot.

- **ask-matt** (`ask-matt/SKILL.md`): main flow, on-ramps, phase boundaries, standalone skills; read `PHASE-BOUNDARIES.md` when the runbook fixes session boundaries.
- **poteto-help** (`poteto-help/SKILL.md`): skill-selection map, playbooks, principles. Follow its reference links and the selected pstack skill's references only for the part in use: `prompting.md` when wording prompts, `recipes.md` when adapting one, and a skill's own references, playbooks or runtime notes only when the runbook uses that flow. Skip the rest.
- Treat both maps as orientation: read the `SKILL.md` of every skill you put in the runbook so prompts and rules match the real process, plus reference files that `SKILL.md` requires for the part used. Do not read every reference.
- If either meta skill is missing, tell the user what to install or enable; route with whichever map exists plus the optional guides in `references/skill-routing.md`, and name no uninstalled command.

Complete when recorded: workspace state (including no repo yet), source-of-truth doc paths, existing control baseline and gaps, installed skill set and which meta skills were read, host invocation syntax, and existing workflow drift (if any).

## 2. Intake in one round

Ask one numbered round, each question with a recommended answer; skip what the request, repo or docs already answer. This scopes the runbook, not a product grill.

1. **Outcome and scope:** what should exist when done; authoritative documents; explicit out-of-scope.
2. **Starting point:** no repo, empty repo or existing codebase; what is already built or planned; stack or constraints already decided (the PRD may answer).
3. **Size and time:** duration or effort range; independent pieces; real deadline or none; whether gates track dates or evidence.
4. **Risk and quality bar:** where a mistake is expensive (money, permissions, private data, external actions, users, availability); today's CI, tests and evals; accessibility, performance, compliance or open-source constraints; solo or team.
5. **Human-only setup and delivery:** accounts, credentials or dashboards needing `/wizard`; tracker convention; runbook language, filename and location (repo root when a repo exists; next to the PRD or planned folder when none does); whether to also create a starter `.scratch/SPRINT.md` and an `AGENTS.md` pointer.

A clear PRD or spec is settled scope, not an open decision: synthesize slices directly and send only gaps that block slicing to a targeted grill. When product decisions or slices are open, including a vague idea, do not settle them here: mark slices provisional and make discovery the first phase after Step 0 when no repo exists: `/wayfinder` for large fog, `/grill-with-docs` in the working directory (writes `GLOSSARY.md` and ADRs), `/grill-me` only when no working directory exists; then `/to-spec`. In Update mode, run a short targeted grill only for changed decisions; never rerun discovery on settled scope.

Complete when every answer that changes tier, driver, controls, gate or file layout is known or has a stated default.

## 3. Propose tier, slices, skills and controls

- Read `references/tiers.md`. Pick the tier (Quick, Feature, Program, Product) and every modifier the input and intake activate (deadline or evidence driven, greenfield or brownfield, high-risk, foggy, existing specs, open source, solo or team); give a 1–3 sentence reason.
- Read `references/control-plane.md` and size the control plan to tier and risk: baseline controls the project has or needs, risk-specific controls, and the few rules left to agent judgment. If baseline controls are missing or no repo exists, propose a **foundation/guardrails phase** before feature slices (Feature, Program, Product; Quick runs only applicable checks in place); its minimum is in `control-plane.md`. Route library skills from ask-matt and poteto-help; read `references/skill-routing.md` only for optional guides outside those libraries and designer combination rules. Select the minimal skill set and verify every skill and command against the installed runtime.
- Sketch the work map: phases and slices with slug, outcome, dependencies, risk, driver, gate and controls; these are proposed units for `/to-spec` to refine, not invented scope. With no repo, start with Step 0 bootstrap (project folder, `git init`, `.gitignore`, `/setup-matt-pocock-skills` setup); a stack choice, if undecided, comes before command-bearing controls. With only an idea, Step 0 runs first and discovery (`/wayfinder` or `/grill-with-docs` in that folder; `/grill-me` only when no working directory exists) is the first phase after it; mark slices provisional.
- Present one compact proposal: tier and why; scope sources and out-of-scope; work map; control plan (baseline, risk-specific controls, agent-judgment rules, foundation phase if needed); skill add-ons (verification, interrogation, formal, flags, wizard, constraints, evals); output paths (none for Quick unless a file is requested). Ask for approval. If the user already said to proceed directly, proceed and record assumptions.
- Update mode: state what stays, what changes, what becomes historical, the new version and changelog, and controls added or strengthened; re-check tier because expanded scope can raise it. If baseline controls are missing, propose a foundation/guardrails phase before affected slices. Never mark unverified gates done.

Complete when the user approves the proposal after amendments are incorporated and re-presented, or explicitly says to proceed.

## 4. Write the runbook

Read `references/workflow-template.md` and `references/prompt-recipes.md` and apply the control plan from step 3. For Quick, deliver the chat recipe from `workflow-template.md` in chat, write no file unless asked, and go to step 5. Otherwise write the runbook in the user's language at the agreed path; default `WORKFLOW.md` at repo root when none exists. With no repo yet, write it at the agreed path (next to the PRD or in the planned folder) and open the runbook with Step 0 bootstrap. Never overwrite an existing workflow without approval: offer to update it or write `WORKFLOW-<slug>.md`.

Fill every required section and follow the template's content rules and prompt recipes: copy-paste ready, with real names, paths, scope, commands, controls, gates and evidence; no unresolved placeholders (only §7 Project commands rows may name the step that fills them while the stack is undecided); every operational step names chat mode and a checkable done condition.

Update mode: follow the template's Update/re-baseline variant: new version header and changelog, preserve completed slices, prior decisions and historical evidence, rewrite only changed sections, keep old dates as historical references. When baseline controls are missing, add a foundation/guardrails phase (minimum in `control-plane.md`) before affected slices and record it in the changelog; never claim retroactive compliance.

With approval only: add a short pointer line to `AGENTS.md` (or `CLAUDE.md` if that is the repo's agent file; in the agreed folder when no repo exists); in Create mode create the starter `.scratch/SPRINT.md` using the board shape in `references/workflow-template.md` §13 (Update mode: keep existing rows and evidence, add the migration note from that section, never overwrite the live board silently). Leave all other files untouched. Do not commit.

Complete when the tier's deliverable exists: the Quick chat recipe, or the runbook file with every section required for its tier filled, including the control plan and gate evidence.

## 5. Validate and hand off

Run the checklist in `references/validation.md`; fix every failed check before finishing. Then report: tier and why, control-plan summary, file path or paths written (or none for Quick), assumptions, and the next three actions, including the first prompt to paste into a new chat. Tell the user to start the workflow in a fresh chat rather than continuing this planning chat.

Complete when every validation item passes and the handoff names the first action.
