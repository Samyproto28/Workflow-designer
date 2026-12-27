---
name: workflow-designer
description: "Design a detailed, risk-sized agent development workflow and runbook from a repo, a PRD, or an idea, using Matt Pocock's and pstack's skill libraries plus installed optional guides."
disable-model-invocation: true
---

# Workflow Designer

Designs the delivery workflow for one project or feature, including the deterministic controls that let the codebase catch its own mistakes, sized to the risk, and writes it as a **runbook** the user can follow across fresh chats. The runbook is the deliverable; do not implement product code, decide product scope, or execute the runbook's phases.

Two modes:

- **Create** — no usable runbook exists; build one from the workspace state or the user's documents (PRD, brief, spec, idea) and the two skill maps.
- **Update** — a runbook exists (for example `WORKFLOW.md` or `WORKFLOW-<PROJECT>.md`); revise, extend, or re-baseline it as scope, architecture, risk, or quality bar changes, without erasing completed work, history, or evidence.

Inputs it handles — a repo is not a prerequisite:

- **Repo** — existing codebase, or an empty initialized repo.
- **PRD/spec only** — a document the user attaches or names; there may be no repo or project folder yet.
- **Vague idea** — no document; scope is still open, with or without a repo.

A request for a "detailed workflow to develop my product" from an attached or named PRD is a normal **Product** + **Existing specs** case (add **Greenfield** when there is no repo yet); with only an idea in words it is **Foggy** (again **Greenfield** when no repo exists). Without a repo, the runbook starts with Step 0 bootstrap for a clear PRD, or with `/wayfinder` or `/grill-me` for an idea.

## 1. Read the ground

Inspect the workspace and inputs first; ask only what files and commands cannot answer. A git repo is not required.

- Attached or named inputs: read the PRD, brief, notes or spec the user provides first and record their exact paths. They are authoritative for scope, constraints and any stack decisions; a clear PRD replaces discovery.
- Git state: `git status`, branch, `git log --oneline -10`; note if git is not initialized or no repo/project folder exists yet.
- Existing context and plans: `AGENTS.md` / `CLAUDE.md`, `README*`, `docs/`, `docs/agents/issue-tracker.md`, `GLOSSARY.md`, `docs/adr/`, `.scratch/`, any `WORKFLOW*.md`, PRD/specs, `.claude/skills/verify/`, `verification/`.
- Existing control baseline: CI workflow/config, lint/typecheck/import-boundary/dead-code setup, test and eval runners, `CONSTRAINTS.md`, flag/kill-switch and observability config, scripts. Record what the project already enforces and what is missing.
- Runtime skills: use the host's own skill catalog or loader first (whatever lists the skills actually available in this session). If the host exposes no catalog, inspect the host's documented project and user skill directories, plus the pstack package/plugin or wherever ask-matt and pstack are installed in this environment. Do not assume another host's paths. Check whether the skills you are likely to name are present, including optional guides named in `references/skill-routing.md`.

If a workflow file already exists, read it end to end and record: version and changelog, completed slices/gates, evidence it cites, open blockers, the controls it names, and drift against the repo (`git log`, `.scratch/SPRINT.md`, artifacts, verification evidence).

These two meta skills own the routing for their libraries. Read both fresh on every run: they ship with the libraries, so new, renamed or removed skills enter the runbook through them, not through a local snapshot.

- Read **ask-matt** (`ask-matt/SKILL.md`): main flow, on-ramps, phase boundaries, standalone skills.
- Read **poteto-help** (`poteto-help/SKILL.md`): skill-selection map, playbooks, principles; read its `references/prompting.md` when wording prompts.
- Treat both maps as orientation only: read the `SKILL.md` of every skill you put in the runbook so its prompts and rules match the real process.
- If either meta skill is missing, tell the user what to install or enable; route with whichever map is present plus the optional guides in `references/skill-routing.md`, and name no command that is not installed.

Complete when you know the workspace's real state (including that no repo exists yet), the source-of-truth docs, the existing control baseline, and the installed skill set.

## 2. Intake in one round

Ask one numbered round of questions, each with a recommended answer; skip anything the request, repo, or docs already answer. This scopes the runbook; it is not a product grill.

1. **Outcome and scope**: what should exist when done; which documents are authoritative (attached or named PRD, brief, spec); what is explicitly out of scope.
2. **Starting point**: no repo yet, empty repo, or existing codebase; what is already built or planned; stack or constraints already decided (the PRD may answer this).
3. **Size and time**: expected duration or effort range; number of independent pieces; real deadline or none; whether gates track dates or evidence.
4. **Risk and quality bar**: where would a mistake be expensive (money, permissions, private data, external actions, users or availability)? What CI, tests or evals exist today? Any accessibility, performance, compliance or open-source constraints? Solo or team?
5. **Human-only setup and delivery**: accounts, credentials, or dashboards needing `/wizard`; tracker convention; language, filename and location for the runbook (repo root when a repo exists; next to the PRD or in the planned project folder when none does); whether to also create a starter `.scratch/SPRINT.md` and an `AGENTS.md` pointer.

A clear PRD or spec is settled scope, not an open decision: synthesize slices from it directly and send only gaps that block slicing to a targeted grill. When product decisions or slices are still open — including a vague idea with no document — do not settle them here: mark the slice map as provisional and make the first work item `/wayfinder` (large fog) or `/grill-me` (stateless / no repo; `/grill-with-docs` when a repo exists and writes `GLOSSARY.md` and ADRs), then `/to-spec`. In **Update** mode, run a short targeted grill only for changed decisions; never rerun discovery on already-settled scope.

Complete when every answer that changes tier, driver, controls, gate, or file layout is known or has a stated default.

## 3. Propose tier, slices, skills, and controls

- Read `references/tiers.md`. Pick the tier (**Quick**, **Feature**, **Program**, **Product**) and modifiers; state the reason in 1–3 sentences. Add modifiers from the input: **Greenfield** when there is no repo yet; **Existing specs** when an attached or named PRD/spec exists; **Foggy** when there is only an idea and no document.
- Read `references/control-plane.md` and size the **control plan** to tier and risk: baseline controls the project has or needs, risk-specific controls, and the few rules left to agent judgment. If baseline controls are missing (or no repo exists yet), propose a **foundation/guardrails phase** before feature slices; its minimum is in `control-plane.md`. Route the library skills from ask-matt and poteto-help; read `references/skill-routing.md` only for the optional guides outside those libraries and the designer's combination rules. Select the minimal skill set and verify every skill and command against the installed runtime.
- Sketch the work map: phases/slices with slug, outcome, dependencies, risk, driver, gate, and controls; they are proposed units for `/to-spec` to refine, not invented scope. With no repo yet, start with Step 0 bootstrap (project folder, `git init`, `.gitignore`, tracker/setup) and the stack choice if undecided, before any command-bearing control. With only an idea, make discovery (`/wayfinder` or `/grill-me`) the first work item and mark slices provisional.
- Present one compact proposal: tier + why; scope sources and out-of-scope; work map; control plan (baseline + risk-specific controls + agent-judgment rules + foundation phase if needed); skill add-ons (verification, interrogation, formal, flags, wizard, constraints, evals); output path(s). Ask for approval. If the user already said to proceed directly, proceed and record assumptions instead.
- In **Update** mode, the proposal also states what stays, what changes, what becomes historical, the new version/changelog, and which controls are added or strengthened; re-check the tier because expanded scope can move a workflow up a tier. If baseline controls are missing, propose a foundation/guardrails phase before the affected slices. Never mark unverified gates done.

Complete when the user approves or amends the proposal.

## 4. Write the runbook

Read `references/workflow-template.md` and `references/prompt-recipes.md`, and apply the control plan selected in step 3. Write the runbook in the user's language at the agreed path; default `WORKFLOW.md` at repo root when no workflow exists. When no repo exists yet, write it at the agreed path (next to the PRD or in the planned project folder) and open the runbook with Step 0 bootstrap. If a workflow file already exists, never overwrite it without approval: offer to update it or write `WORKFLOW-<slug>.md`.

Fill every required section and follow the template's content rules and prompt recipes: the runbook is copy-paste ready, with real names, paths, scope, commands, controls, gates, evidence, and no placeholders; every operational step names its chat mode and checkable done condition.

In **Update** mode, follow the template's Update/re-baseline variant: new version header and changelog, preserve completed slices, prior decisions, and historical evidence, rewrite only changed sections, and keep old dates as historical references. When baseline controls are missing, add a foundation/guardrails phase (minimum in `control-plane.md`) before the affected slices and record it in the changelog; never claim retroactive compliance.

With approval only: add a short pointer line to `AGENTS.md` (or `CLAUDE.md` if that is the repo's agent file; in the agreed project folder when no repo exists yet); in Create mode, create the starter `.scratch/SPRINT.md` (in Update mode, update its template and add the migration note as above). Leave all other files untouched. Do not commit.

Complete when the file exists and every section required for its tier is filled, including the control plan and its gate evidence.

## 5. Validate and hand off

Run the checklist in `references/validation.md`; fix every failed check before finishing. Then report: tier and why, control plan summary (what will catch the expensive mistakes), file path(s) written, assumptions, and the next three concrete actions, including the first prompt to paste into a new chat. Tell the user to start the workflow in a fresh chat rather than continuing this planning chat.

Complete when every validation item passes and the handoff names the first action.
