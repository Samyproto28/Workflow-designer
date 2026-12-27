# Workflow Designer

Workflow Designer is an agent skill that turns a repo, a PRD, or an idea into a delivery runbook. You describe the outcome and point at your documents. The skill chooses a delivery tier, cuts the work into slices, selects the skills and controls each slice needs, and writes one file new chats can follow from start to finish.

The runbook is the deliverable. The skill does not write product code. It does not decide scope or execute the runbook.

## How it works

Workflow Designer runs in two modes.

- **Create** builds a runbook when no usable one exists. It works from your repo state or from a PRD, brief, spec, or idea.
- **Update** revises an existing runbook, such as `WORKFLOW.md`, when scope, architecture, risk, or your quality bar changes. It keeps completed work, history, and evidence.

A repo is not required. The skill accepts an existing codebase, an empty repo, a PRD or spec with no repo yet, or a vague idea in words.

Each run follows five steps.

1. **Read the ground.** The skill inspects git state, existing docs and plans, current CI and test setup, and the skills installed in your runtime. It reads the `ask-matt` and `poteto-help` meta skills fresh on every run, so new, renamed, or removed library skills are visible, and finds the right skills for the job.
2. **Ask one round of questions.** Every question comes with a recommended answer. Questions your repo or documents already answer are skipped. The round covers outcome and scope, starting point, size and time, risk and quality bar, and human-only setup such as accounts and secrets.
3. **Propose the plan.** You get a compact proposal with the tier, modifiers, work map, control plan, selected skills, and output paths. Library skill routes come from `ask-matt` and `poteto-help`. Optional guides from outside both libraries enter only when installed and in scope. An update also lists what stays, what changes, and what becomes historical. You approve or amend it before any file is written. If you ask it to proceed directly, it records assumptions instead.
4. **Write the runbook.** The skill writes copy-paste prompts, real paths, real project commands, controls, gates, and evidence rules into the agreed file, in your language. With your approval it can also add a pointer to `AGENTS.md` or `CLAUDE.md` and a starter `.scratch/SPRINT.md`. It leaves every other file untouched and does not commit.
5. **Validate and hand off.** It runs a validation checklist and fixes failed checks. Then it reports the tier, the control plan, the files written, assumptions, and the first prompt to paste into a fresh chat.

## Tiers and modifiers

The tier follows the coordination surface, or how much coordination the work needs. Risk and context live in modifiers.

| Tier | When it fits | Deliverable |
|---|---|---|
| **Quick** | One sitting, one seam, a known change, cheap to revert | Recipe in chat, no file unless you ask |
| **Feature** | One coherent feature, about 1 to 5 tickets, days of work | Short `WORKFLOW.md` of 1 to 2 pages |
| **Program** | Several slices over weeks, shared architecture, migrations or staged rollout | Full `WORKFLOW.md` and tracker |
| **Product** | A greenfield app or full MVP/V1 through launch | Full `WORKFLOW.md` and appendices |

Modifiers adjust the runbook.

- **Deadline-driven** or **Evidence-driven** sets the gate style.
- **Greenfield** or **Brownfield** sets the starting point.
- **High-risk** adds a threat model, flags off by default, kill switches, and the matching risk controls.
- **Foggy** makes discovery the first step, using `/wayfinder`, `/grill-me`, or `/grill-with-docs`.
- **Existing specs** treats your PRD or spec as the source of truth and skips rediscovery.
- **Open source** adds public-repo controls such as fork-safe CI and secret scanning.
- **Solo** or **Team** sets roles and ownership.

Missing baseline controls such as CI, typecheck, lint, tests, and secret scanning become a foundation and guardrails phase before feature slices.

## Control plan

Every runbook gets a control plan sized to its tier and risk. The plan picks the highest-leverage deterministic control for each expensive failure mode. Agent-judgment rules stay only for decisions no tool can make.

The control hierarchy prefers types and domain models, static analysis, tests, formal methods, runtime guards, and CI or evals. A repeated error or correction is promoted into the strongest control that prevents it. Every control names its file or config, the real command, the gate, and the evidence it leaves.

## What the runbook contains

A Feature runbook fits in 1 to 2 pages. Program and Product runbooks add detail for every slice, prompt, and gate. Sections cover:

- Authority, scope, success criteria, non-goals, and assumptions
- Session protocol, including which chat plans and which chat builds
- Roles, selected skills with install scope, and prerequisites
- Non-negotiable rules and prohibitions
- Artifacts and paths, setup, and current state
- Work map of slices with dependencies, risk, driver, and controls
- Slice cycle and per-slice prompts with controls, gates, and evidence
- Risks, flags, formal invariants, evals, routine, tracking, and troubleshooting

Quick tier returns a chat recipe with steps and a done check instead of a file.

## Requirements

Install and set up both skill libraries before the first run. Workflow Designer routes the runbook through their skills and does not replace them.

- A runtime that loads Agent Skills. Setup below covers OpenCode 2 and Claude Code.
- The [pstack plugin](https://github.com/michael-denyer/pstack-claude), installed and configured. It provides the `poteto-help` meta skill, which routes the pstack library, and skills such as `poteto-mode`, `interrogate`, `arena`, `architect`, `correct`, `no-prose`, and the verification-skill builders.
- [Matt Pocock's skills](https://github.com/mattpocock/skills), installed and set up once per repo with `/setup-matt-pocock-skills`. They provide the `ask-matt` meta skill, which routes that library, and skills such as `to-spec`, `to-tickets`, `implement-spec`, `tdd`, `code-review`, `grill-with-docs`, `wayfinder`, and `retro`.

Workflow Designer discovers skills through your host's own skill catalog or documented skill directories, checks the installed set during step 1, and only names skills and commands your runtime can load. It reads `ask-matt` and `poteto-help` fresh on every run, so new, renamed, or removed library skills are picked up without updating this skill. If a meta skill is missing, it tells you what to install and routes with the map that is present. In OpenCode, pstack registers its skills with a `pstack-` prefix, such as `pstack-poteto-mode`, so the skill resolves each name against your runtime.

Optional guides from outside both libraries, such as `constraint-driven-development`, `ci-cd-and-automation`, `frontend-ui-engineering`, `shipping-and-launch`, `observability-and-instrumentation`, `security-and-hardening`, `accessibility-engineering`, and `performance-optimization`, are used only when they are installed and the scope needs them. Their guidance is adapted to the repo's stack and real commands, while gates still come from the control plan. When a guide is missing, the requirement is covered by controls and tasks. A personal or custom skill is used only when you name it.

## Install

### 1. Install the two skill libraries

Install pstack in OpenCode 2:

```shell
opencode plugin add 'github:michael-denyer/pstack-claude#main'
```

Install pstack in Claude Code:

```text
/plugin marketplace add michael-denyer/pstack-claude
/plugin install pstack@pstack-claude
```

Install Matt Pocock's skills for OpenCode:

```shell
npx skills@latest add mattpocock/skills -a opencode
```

Install Matt Pocock's skills for Claude Code:

```shell
claude plugin install mattpocock-skills@claude-plugins-official
```

Then run the `setup-pstack` skill once to configure pstack's models and routing. Run `/setup-matt-pocock-skills` once per repo to configure the issue tracker, labels, and docs layout.

### 2. Install Workflow Designer

Clone the repo into a skills directory your runtime reads. The global path loads the skill in every project.

OpenCode, global:

```shell
git clone https://github.com/Samyproto28/Workflow-designer.git "$HOME/.config/opencode/skills/workflow-designer"
```

OpenCode, one project:

```shell
git clone https://github.com/Samyproto28/Workflow-designer.git .opencode/skills/workflow-designer
```

Claude Code, global:

```shell
git clone https://github.com/Samyproto28/Workflow-designer.git "$HOME/.claude/skills/workflow-designer"
```

Claude Code, one project:

```shell
git clone https://github.com/Samyproto28/Workflow-designer.git .claude/skills/workflow-designer
```

To update the skill, run `git -C <install path> pull`.

The skill sets `disable-model-invocation: true`, so your runtime loads it only when you invoke it yourself.

### 3. Invoke the skill

- In OpenCode, mention it in a prompt with `@workflow-designer`.
- In Claude Code, run `/workflow-designer`.

Both libraries must be installed and set up before the first run. Workflow Designer reads both meta skills on every run to route the library skills.

## Usage

Start a prompt in the repo or folder the workflow is for. Attach or name a PRD when you have one.

Create a runbook from an existing repo:

```text
@workflow-designer Design a delivery workflow for this repo. I want to add CSV export to the dashboard.
```

Create one from a PRD with no repo yet:

```text
@workflow-designer Design a detailed workflow to build my product from this PRD: C:/work/prd.md. There is no repo or project folder yet.
```

Create one from a vague idea:

```text
@workflow-designer I have an idea for a B2B tool. Design the workflow I should follow to settle scope and build it.
```

Update an existing runbook:

```text
@workflow-designer Update WORKFLOW.md. Scope grew to include billing and team admin. Re-check the tier and add the controls those risks need.
```

Replace `@workflow-designer` with `/workflow-designer` in Claude Code.

The skill asks one round of intake questions, shows a proposal for approval, then writes the runbook. The default output is `WORKFLOW.md` at the repo root. With no repo yet, the skill writes the file where you agree, such as next to the PRD or in a planned project folder, and opens the runbook with Step 0 bootstrap. An existing workflow file is never overwritten without approval.

After handoff, open a fresh chat and paste the first prompt from the handoff. The runbook carries the paths, prompts, and evidence checks that chat needs.

## Repository layout

| Path | Purpose |
|---|---|
| `SKILL.md` | Main instructions: the two modes and the five steps |
| `references/tiers.md` | Tier and modifier rules with worked examples |
| `references/control-plane.md` | Control hierarchy, risk rows, and the foundation phase minimum |
| `references/skill-routing.md` | Optional guides outside the two libraries, and the designer's combination rules |
| `references/prompt-recipes.md` | Prompt shapes based on `poteto-help`'s prompting guide, with the prompt consistency check |
| `references/workflow-template.md` | Required runbook sections, content rules, and the Update variant |
| `references/validation.md` | Checklist the skill runs before handoff |
