# Update mode

Update mode revises a usable runbook in place. `SKILL.md` enters it whenever a runbook exists (`WORKFLOW.md`, `WORKFLOW-<PROJECT>.md`, or the agreed path); a project or feature with no usable runbook is a Create run. This file owns the Update procedure and case taxonomy. `workflow-template.md` owns the shape of the updated runbook (header, changelog, change record, prompt impact list, migration record, historical markers), `prompt-recipes.md` owns prompt rules and recipes, `validation.md` owns the Update checks, `tiers.md` owns tier and modifier rules, and `shift-left.md` and `control-plane.md` own the rail and the risk rows.

An update amends the runbook's authority without erasing what was true before: completed work, evidence, decisions and dates stay as historical record, and the new version states what changed and why. The designer writes the updated runbook and, with approval, the board note, the `AGENTS.md` pointer and a changed decision's new superseding ADR and `GLOSSARY.md` terms. It never commits, never edits evidence, the registry, protected paths or product code.

## 1. Route and size

Route before classifying:

- **No usable runbook** (no workflow file, or the file is not a runbook): go to Create — Brownfield when a repo or code exists, Greenfield when it does not — and record the requested change as an intake constraint. A requested architecture change on a project without a runbook is this case.
- **Quick chat recipe only** (no runbook file): a one-sitting change stays in R18; a Quick task that outgrew Quick or needs a durable runbook goes to Create (Existing specs or Brownfield). There is no runbook to update.
- **Fits inside one planned slice** (not yet built) and changes no contract, risk, tier, shared rule, architecture decision or other slice: not a runbook update. Name the slice whose R09 planning owns it and touch nothing.
- **Stale prompt whose inputs changed** (routine refresh): the step that resolved the changed input runs the refresh sweep, or the fresh-chat agent refreshes its own prompt at step start, from the recipe per the Prompt lifecycle in `prompt-recipes.md`; no Update mode run, version bump, changelog, change record or prompt impact list. If the refresh would change scope, contract, done condition or placement, it is an amendment or re-plan below.
- **Otherwise**: Update mode. Read first (§3), classify (§2), then continue.

No forge remote: the Create-mode local rules apply unchanged (local gate, human approval for protected paths, local dev-eval records); the update adds no PR, PR check or forge secret.

Size the update from its blast radius:

- **Amendment (light)** — when all hold: tier and modifiers unchanged; the slice graph unchanged (no slice added, removed, reordered, split, merged or re-scoped); no architecture decision changes; no completed gate or its evidence invalidated; every rewritten prompt keeps its scope, contract and done condition (tokens, commands, paths or wording only). A named prompt inserted for a settled trigger (R31, R32, R40), a date-only re-baseline or a repair inside the current plan is an amendment. Procedure: Step 1 read, a scoped Step 2 impact table (one row per touched item plus one `keep` row per untouched artifact class), apply the change, run the Update mode checks in `validation.md`, marking N/A the families the amendment does not touch. Amendments still carry the version header, changelog, change record and prompt impact list.
- **Re-plan (deep)** — when any hold: tier or modifier changes; a slice is added, removed, reordered, split, merged or re-scoped; an architecture decision changes; a completed gate or its evidence is invalidated; a placed prompt's scope, contract or done condition changes beyond tokens, commands or paths; a rail stage, block or control family enters before existing slices; a Foggy runbook becomes real. Procedure: Step 1 read, Step 2 impact table, Step 5 targeted grill for changed decisions, Step 6 proposal, Step 7 write, full Update validation. A compound update takes the highest size. When in doubt, re-plan.

## 2. Cases and classification

Three families, identified by what the request changes, not by the words the user uses:

| Case | Leading change | Sub-cases that set the procedure |
|---|---|---|
| **U1 Architecture or stack change** | stack, runtime or framework, schema or storage, module boundaries or contracts | **U1-pre**: no slice is `done` and nothing is live; in-flight unverified work has no gate to preserve. **U1-mid**: at least one slice is `done`, the system is not live, and remaining slices are planned or in flight. **U1-post**: the affected system is live or real data, users or external contracts already depend on it. |
| **U2 Scope addition** | product scope: a feature, subsystem or cross-cutting requirement, adding or cutting slices | **U2-add** (new slices beside unaffected ones), **U2-change** (changes a planned slice or shared contract), **U2-cut** (descoping; slices become `superseded`). Tier and modifiers are re-checked in every U2. |
| **U3 Runbook maintenance** | the runbook itself, no product scope | Action from the trigger table in §6.3: **Sync** (drift), **Amend** (dates, pure re-baseline, the tier check that confirms the current tier and modifiers), **Adopt** (settle a deferred trigger: `/wizard` deferral, Foggy after R09, R40), **Upgrade** (rigor, risk trigger, tier or modifier re-classification, tooling or host change, retro or R39 finding, model or harness upgrade), **Repair** (broken or contradictory sections). |

Decision rule, applied in order:

1. Usable runbook? No → Create.
2. A Quick-sized change → R18. Stays inside one planned slice and changes no contract, risk, tier, shared rule, architecture decision or other slice? → not a runbook update; hand it to that slice's R09 planning.
3. Changes the stack, runtime or framework, schema or storage, module boundaries or contracts? → **U1**; set the build state (U1-pre, U1-mid, U1-post) from evidence in the workspace, not from memory.
4. Adds or removes product scope? → **U2**.
5. Changes the runbook's facts, triggers, tier or modifiers, rigor, controls, dates, or repairs its text? → **U3**.
6. Record every family that matched. Compound updates run in the order **U3 → U1 → U2** inside one update: U3 makes the record true and settles pending prompts, U1 sequences the migration of what was built, U2 adds scope on the corrected, migrated base. Compute the impact table once over the union.

**Vague requests.** Read first, then ask one short round — each question with a recommended answer — only for what files and commands cannot answer: the target state (which architecture, stack or feature), what is built or live, what may be discarded, any deadline. Never ask what the runbook, repo, `git log`, board, registry or evidence already answers. When the request is "review or clean up the runbook" with no target, default to **U3 Sync**: audit against the workspace and propose only what the evidence shows. Invent no scope.

**Overlap.** A complex feature that forces an architecture change is **U1 + U2**: U1 migrates what exists, U2 adds the feature slices on the new base, and the feature's own slices may implement the migration steps. A maintenance action discovered while classifying U1 or U2 (a v1 registry, a settled wizard deferral, drift) joins the same update under U3 first.

## 3. Step 1 — Read the ground

Record what is true now; the old runbook is a claim to verify, not the state. Read-only commands only; never a mutating git command.

**The runbook, end to end:** version, date, changelog; first action; tier and modifiers; §4 skills table and rendered tokens; §6 artifact paths; §7 current state, Project commands, rail status and evidence, due-block table, verification target, wizard ledger or deferral; §8 work map and statuses; §9 cycle; §10 slice and phase blocks with every prompt block and its `{fixed_point}`, `{design_ref}`, spec and ticket refs; §11 controls, registry paths, flags, threat model; §12 gates and evidence map; §13 routine, tags, triggers, board; §14 troubleshooting.

**The workspace (read-only):**

- Git: `git status`, current branch, `git log --oneline -10`, `git tag -l`, branch list. Note the commit each gate evidence names.
- Board and plans: `.scratch/SPRINT.md` or the configured tracker; `.scratch/*/` specs, tickets, `architecture.md`, `correct.md`, `no-prose.md`.
- Every path the runbook cites in §6, §7, §10 and §12: exists? current? Evidence under `{evidence_dir}`: code review, tickets, verify, formal, evals, guardrails, foundation check and trust, sabotage, harness audit, receipts.
- Rail state: registry `schemaVersion`, row states, overdue `reviewBy`, expired exceptions, quarantine, ratchet and debt; generated doc in sync; `guardrails:health` output or the recorded summary when runnable; last `harness-audit.md`; dev-eval cases and results; verify and formal skills present; protected-paths list and enforcement.
- Controls: CI config, gate script, hooks config, test and eval runners, testkit, whatever §7 and §11 name.
- Host and skills: installed skill set and rendered tokens again (a runtime may have renamed or removed a skill since the runbook was written); optional guides; host session commands.

**Drift list.** For every status, gate result, evidence path, command, token, date and rail claim in the runbook: claimed, found, evidence (path or command), drift (`none`, `minor`, `contradiction`). A claim with no evidence is drift. A gate called done without its artifact is a contradiction.

Complete when the current-state table covers §1, §4, §6, §7, §8, §11, §12 and §13 and every completed or in-flight slice, every row carries a value found in the workspace, and every contradiction and gate without evidence is listed.

## 4. Step 2 — Impact analysis

Every item the delta can reach gets one **disposition**:

| Disposition | Meaning |
|---|---|
| `keep` | Untouched; prompt blocks stay byte-identical. |
| `historical` | Kept as record, labelled with what it proved and under which version or architecture; no longer a live gate or instruction. |
| `superseded` | Replaced by a named new item; the old record and its evidence stay linked. |
| `re-verify` | Still relevant, must be proven again under the new state; names the check, slice and new evidence path. |
| `rewrite` | Re-derived because its inputs changed; names the recipe or Update action that produces it. |
| `add` | New item; names its recipe (R-ID) and evidence path. |
| `retire` | Removed from live instructions; the reason is recorded in the change record. |

**Finding every affected item.** Two passes, both required:

1. **Literal delta.** List every changed fact as an old value and a new value: stack, framework, command, path, slug, contract, schema, skill token, approver, registry path, rail slug, tier, date. Search the runbook for each old value; every hit is a candidate. A prompt block is affected when any filled value in it changes.
2. **Dependency walk.** For each changed fact class, consult its consumers:

| Changed fact | Always consult |
|---|---|
| Stack, runtime, framework, tooling | R08 ADR; §7 Project commands; §11 control files and commands; R15 `{rail_items}`; R38 `{ci_config_path}` and CI; hooks config; testkit; gate script; R16/R17 commands; R31/R32 destinations; §12 gates; §14 command rows; §16 cheatsheet; `AGENTS.md` commands and pointers |
| Schema, storage, contract, module boundary | §10 context bundles and `{design_ref}`; R07; R09; R10; R11; R13; R14; R16/R17; R19 fixed point; R25–R27; R28; R38 `{trust_items}`; §6 paths; §12 evidence; completed slices that proved the contract |
| Risk surface or obligation | modifiers; R11; R12; control-plan rows; registry rows; due-block table; R17; R20b; R28; protected paths; §12 gates; R39 triggers |
| Quality bar or rigor | §5; §11; controls and proofs; R29; R30; R35; R36; R39; dev evals; protected paths |
| Tier or modifier | rail set and placement (R15, R38, R36, R30, R35, R39); §9 cycle; §10 block shapes; §12 gates; Feature compact vs Program/Product full shape |
| Skill, token, host | §4 skills table and every `{invoke:...}` or `{cmd:...}` rendered from it; R33 guide lines; setup prerequisites |
| Dates, deadline | §1 delivery mode; §3 feasibility, buffer, fallback; §8 and §12 targets; §13 board |
| Paths, slugs, names, approver | every filled prompt and every §6, §7, §12 reference |
| Gate or evidence | §12 table; close steps; R30, R35, R36, R39 placement; board rows |
| Scope or slices | §3; §8 work map; §10 blocks; planning prompts for new or changed slices; due-block table; gates |

**Item classes to walk:** §1 header, version, delivery mode; tier and modifiers; §3 scope, non-goals, assumptions; §4 roles, skills, tokens, prerequisites; §5 rules; §6 artifacts and evidence paths; §7 current state, commands, rail evidence, due-block table, verification target, wizard ledger; §8 work-map rows and statuses; §9 cycle steps; §10 every slice block and prompt block; §11 control plan, registry, flags, threat model, budgets; §12 gates, evidence, whole-effort checklist; §13 routine, tags, triggers, board; §14 troubleshooting; §15 prohibitions; §16 appendices; workspace items — ADRs and `GLOSSARY.md`, specs and tickets, registry and generated doc, protected paths, CI, hooks, verify and formal skills, evidence, tags and branches, board rows.

Complete when every delta has at least one disposition, every consulted item has a disposition, the `keep` items are named by group, and every `rewrite`, `re-verify`, `add` and `superseded` names its producing recipe (R-ID) or Update action and its evidence path or done check.

## 5. Step 3 — Completed work, gates and evidence

- **History is immutable.** Evidence files, `.scratch/{slug}/` artifacts, completed slice blocks, tags and recorded board rows are never edited, deleted or overwritten. New proof goes to a new path.
- **§8 statuses** in an updated runbook: `planned`, `in progress`, `built` (code exists, gate not passed), `done` (gate passed with evidence and its R34 `/retro` closed; recorded after R34), `re-verify`, `superseded`, `historical`. A runbook written before these fields existed gets the changelog, change record and status vocabulary from its first update; map each existing status into the vocabulary and record the mapping in the change record.
- **Open gap:** a completion claim with no evidence, or a gate that never ran, is not complete. Record the gap in the change record and make the missing gate or evidence the first work; never claim it retroactively.
- **A completed gate stands** (`done`) only when all three hold after the change: the code, contract, schema, config and controls it proved are unchanged (an additive extension that keeps its behavior counts as unchanged until a later step changes its path, contract or config); its proving check still runs in the current gate; its evidence sits at the path the runbook cites and records what it proved. Otherwise:

| What changed to what the slice proved | Old gate | What the update does |
|---|---|---|
| Nothing it proved | stands, `done` | Keep the slice block, evidence and tag; name it in the `keep` group. |
| Additive extension keeps its behavior (new column, route or module beside the old) | stands during expand | Schedule `re-verify` at the step that switches or contracts its path, contract or config. |
| Contract, behavior, schema, config or control it proved changed | void for the current system; the prior proof stays as record | `re-verify`: name the migration or change slice, the check and a new evidence path; link the old evidence as prior proof. |
| Its proving check disappeared with the old stack | not standing; gap | Re-prove the check (rail re-baseline in U1) before relying on it; the slice is `re-verify` until then. |
| Work removed or replaced | `superseded` or `historical` | Keep block and evidence; name the deleting slice; legacy code and tests are deleted in the replacing change. |

- **Re-verification is new work.** It runs as a step of a migration or change slice with a new slug: new `{evidence_dir}` under that slug, its own `{slug}-start` tag, its own close. Never relabel or copy old evidence into a new path.
- **Rail evidence.** When R15 or R38 re-runs for a changed stack or tooling, the update sets a new rail slug (for example `foundation-guardrails-v2`) and states it once in §6; new rail evidence lands under it, old `foundation/check.txt`, `foundation/trust.txt`, `foundation/sabotage.md` (or `sabotage.md`) and `harness-audit.md` stay as historical links. When nothing in the rail changed, the existing rail slug and evidence stand.
- **Registry and protected paths.** The designer never edits them. The prompt prepares the proposed diff with proof for the human approver; rows keep `proof`, `since`, `origin` and review history.
- **Board.** Existing rows and evidence stay; new rows are added for new or `re-verify` slices with a short migration note; the live `.scratch/SPRINT.md` is never silently overwritten.
- **No retroactive compliance.** The changelog and §12 say which gates were met under the old state and which are re-planned under the new one. A new control applies to work after it lands; a built surface gets a new slice or rail step, never a relabelled past gate.

Complete when §8 uses the status vocabulary for every slice and each `re-verify` row names its check, slice and new evidence path.

## 6. Step 4 — Case procedures

### 6.1 U1 — Architecture or stack change

**Settle the decision first.** Cite the ADR or user decision that sets the target. When the target is undecided, run the targeted R04 prompt (settle only the changed decision; with the runbook-edit approval, record the ADR in `docs/adr/` and update `GLOSSARY.md`), or R08 when the stack has no choice yet. If the decision stays open, write no migration record: record the open decision, its prompt and its Update trigger in §7 and stop at the proposal, with the old architecture still current.

**U1-pre (nothing `done`, nothing live).** No migration and no re-verification. In-flight unverified work on the old architecture stops and is redone under the new plan; no gate exists to preserve, and any real data or live dependency moves the case to U1-post.

- `keep`: scope, closed discovery and unchanged ADRs, planned slices whose outcomes and contracts do not touch the changed area, conduct rules, roles, ledger, template rules.
- `superseded`: the old architecture or stack ADR (linked to the new one); the old §7 commands and rail prompts.
- `rewrite`: §7 commands; R15 and R38 filled prompts for the new stack (new rail slug when they run); control-plan rows whose file, config, command or rung changes; every prompt whose slots changed; `AGENTS.md` command lines; §14 and §16 command rows.
- **Tier and modifiers:** re-check both against the coordination surface; record old and new with the reason in the change record.
- **Rail triage:** when R15 or R38 already ran on the old stack and the change invalidates commands, the gate, hooks, testkit or rule enforcers, rewrite its prompts for the new stack and re-run it under a new rail slug, with the old evidence staying at its old path. Per item, keep what still holds on the new stack (hooks calling the generic gate, protected paths, registry rows whose enforcer survives) and re-place what was wired to the old stack (gate phases, lint and type commands, fixtures, CI) through R15 and R38. When the existing rail still runs unchanged, record the reuse and place no R15 or R38.
- Done when no old stack value remains in a live section or prompt, and the first next action is the first affected prompt (R15 when the rail is missing or must be re-run, otherwise the first slice's planning), with the tier and modifier decision recorded.

**U1-mid and U1-post (built work exists).**

1. Classify every completed, built and in-flight slice with the table in §5. In-flight old-architecture work stops: name its branch and tag in the change record, do not merge it, and reuse it only by redoing it inside a migration slice.
2. Write the **migration record** (shape in `workflow-template.md`) under §8: the new ADR and the superseded one; the supersession table; ordered migration steps as ordinary slice blocks with the full §10 Slice contract and Execution shape; the old gates that stand or become `re-verify` after each step; the rollback line of each step; the gate and evidence of each step.
3. Order the steps **expand → migrate → switch → contract**; skip a step only with a one-line reason. Each step is a new slice with a new slug, its own `{slug}-start` tag, the full §10 Slice contract and block, and the recipes its content triggers; `Blocked by` edges follow true gates (expand blocks every dependent step, and contract is blocked by every step whose old caller it removes):
   - **Expand:** add the new module, service, table, column or contract beside the old one; old behavior and old gates stand.
   - **Migrate:** move or backfill data and state; add the migration tests against an ephemeral or local database with a non-local-URL guard and, before real data moves, the backup and restore drill (`control-plane.md` Schema and data migrations row).
   - **Switch:** route reads and writes to the new path; `re-verify` every completed slice whose contract, path or config this changes; R19 reviews the migration diff, R20b when High-risk, R23 verify on the target, R25–R27 where the covered code changes, R28 when AI/LLM behavior changes.
   - **Contract:** delete the old path, legacy API and dead code in the replacing change; the gate is red while old and new paths both live past this step. Exit criteria (no traffic, no data, no consumers) are evidenced in the migration record; old controls stay binding until then.
   - Every migration step names a **rollback line**: the rollback point, the exact command or procedure, the data-restore route when data changes, and the deciding human. A step without a rollback line fails validation.
   - **Migration is not re-verification:** the migration slice's evidence proves the migration; a `re-verify` item proves a prior gate still holds on the new architecture. Both have prompts and evidence paths.
4. Place R07 `/blast-radius` before R09 and R10 of the first step that changes an existing contract, schema or migration.
5. Controls come from the risk rows the change makes live (`control-plane.md`): migrations, backup and restore, rollback; for U1-post flags off by default, canary or allowlist and the §9.6 order; R12 updates the ops runbook when an operational surface is in scope; R11 updates the threat model when the boundary or a High-risk surface changes. Drop what the risk does not earn.
6. **Rail re-baseline.** When the change invalidates commands, the gate, hooks, testkit or rule enforcers, place R15 and/or R38 in a fresh chat before the first step that needs them, with the new rail slug. Per item, keep what still holds on the new stack (hooks calling the generic gate, protected paths, rules whose enforcer survives) and re-place what was wired to the old stack (gate phases, lint and type commands, fixtures, CI). The existing `schemaVersion` 2 registry stays the single source: rules whose enforcer survives are kept, re-wired rules are re-proved at their rung with fresh proof (old proof kept on record), a rule whose enforcer the change removed becomes `debt` with an owner and due slice, or `retired` only on class elimination, higher-rung coverage or measured ablation. An unfinished old R15 or foundation phase re-baselines to R15 Loop, then the first step's planning, then R38 Trust. When the rail still runs unchanged, record the reuse and place no R15 or R38. When it re-runs, old evidence paths stay historical and new evidence uses the new rail slug (`foundation/check.txt`, `foundation/trust.txt`, `foundation/sabotage.md` and `harness-audit.md` under it).
7. Prompts: re-derive every prompt that names the old stack, command, path, contract, `{design_ref}` or skill token; a completed slice's historical block and prompts stay as written; R10's trigger is re-evaluated per migration slice (a changed contract or High-risk surface always runs it, so `{design_ref}` becomes `.scratch/{slug}/architecture.md` for that slice and every prompt that consumes it is re-derived).
8. **Tier and modifiers:** re-check both against the new coordination surface and risk; a migration that touches auth, permissions, money, PII, external writes, untrusted input, AI/LLM or concurrency, moves live data or does destructive data ops, carries High-risk (R11, R17, R20b, protected acceptance tests), a long unattended run adds Unattended, and a raised tier adds its missing obligations before the dependent slices. Record old and new with the reason in the change record.
9. Done when the migration record is complete, every built slice is classified, every `re-verify` names its check and new evidence path, every rollback line and decommission exit criterion is recorded, and no old gate is claimed for the new state without new evidence.

### 6.2 U2 — Scope addition

1. **Fit check first.** A request that fits one planned slice with no contract, risk, tier, shared-rule or architecture-decision change is not a runbook update; hand it to that slice's R09 planning.
2. **Tier and modifiers.** Re-check the tier from the coordination surface on the work map: new slices that add planning and build cycles beyond one spec raise Feature → Program; Program → Product only when the runbook now covers building the product to launch. New risk surfaces add their modifier (High-risk for auth, permissions, money, PII, destructive data ops, external writes, untrusted input, AI/LLM, concurrency; Open source for a public repo; Unattended when runs go unattended). Record old and new in the change record. Add the obligations the new tier or modifier activates before the affected slices.
3. **Slices.** New work follows the §8 slice rules (vertical, demoable or verifiable, right-sized, prefactor first, true-gate blocked-by edges, walking skeleton when no runnable flow exists yet, expand–contract for a wide refactor, unknowns kept open) and gets new slice blocks with new slugs (never reuse a completed slug) and the full §10 Slice contract and Execution shape: heading with number, slug, title and status; Outcome; In scope and Out of scope; Demo/done; Blocked by; Risk/modifiers; Driver; Kind; Seams / design contract; Controls/guardrails; Gate/evidence; Flags/rollback; Start tag and branch/base; then the Execution prompts: planning R09, R10 under its trigger, R11 and R12 when triggered, R13, R14; build R16 or R17 (High-risk per ticket); review R19 (R20a optional for a normal slice; High-risk uses R20b after the flag-off merge); verify R21 only when no verify skill exists at the first deployable flow, otherwise R22/R23; formal R25–R27 where planned; close R30 and, when triggered, R35. A completed slice block is never rewritten to add work it did not do. A planned slice is rewritten only where its inputs changed (contract, dependency, due block, risk, driver).
4. **Contracts.** A new or changed interface, schema or module boundary runs R10 in the slice that introduces it; if it changes what a built surface owns, classify that part as U1 and follow the compound order.
5. **Risk, controls, tests and evals.** Walk the `control-plane.md` rows the new scope matches and add only those: controls with file, command, rung, station, proof plan and evidence; protected acceptance tests and R11/R12 for High-risk; R17 per ticket and R20b after the flag-off merge; R28 for new AI/LLM behavior; R25–R27 for a costly invariant; R21–R24 for new user-visible flows; R29 cases for changed prose, guides or review rules; new guardrails carry `station`, `retireWhen`, `origin`, `reviewBy`, `notEnforced`, `whyNotHigher`, a checker-error case and proof.
6. **Due-block table.** Recompute every row (block, trigger, due slice, built by): a block the new slices make live is due at the first of them (pre-build blocks through a scoped R38 placed in that slice block at the planning→build boundary; R25, R28 and R21 in the slice once code or flow exists); a block whose trigger moved gets its new due slice; a block no in-scope slice triggers is omitted with one line. A live risk without its block makes the slice gate red.
7. **Prompts.** New slices get their full prompt set from `prompt-recipes.md`, each stamped per the Prompt lifecycle there; a scoped R38 prompt goes in the slice block that needs an unbuilt pre-build block; unaffected prompt blocks stay byte-identical including their `Freshness:` stamp; a changed slot re-derives and re-stamps only the prompts that carry it; when the ticket set changes, re-derive any pre-filled R17 prompts (R17 note).
8. **U2-cut.** Descoped slices become `superseded` or `historical`; keep their blocks and evidence; add one line to the change record naming what was cut and why; never delete evidence or claim gates the cut never reached.
9. Done when every new slice follows the §8 slice rules and has a complete §10 Slice contract and block with prompt coverage, the tier or modifier change is recorded, the due-block table is current, and completed slices are untouched.

### 6.3 U3 — Runbook maintenance

Pick the action from the trigger; each row touches only what it names.

| Trigger | Action | What changes | Prompts |
|---|---|---|---|
| Drift: a runbook claim differs from repo, board, evidence, registry or tags | Sync | §1 changelog; §7 current state; §8 statuses; §12 links; broken paths or commands. A gate with no artifact is downgraded to `built` or `in progress` and its proving prompt is placed before the next gate; completed work the runbook missed gets its row, evidence path and date. Never invent evidence or mark a gate done | the missing proving prompt (R19, R23, R25, R26, R27, R28, R30, R35) when a gate lacks its step; none otherwise |
| Tooling, CI, host or skill-library change | Upgrade; Amend when only tokens or commands moved | §4 skills table, tokens, prerequisites; every prompt whose `{invoke:...}` or `{cmd:...}` changed; §7 commands; §12 CI gate; R33 guide lines; a renamed or removed skill gets its new token or a setup prerequisite, never an invented command | re-derived changed prompts; scoped R38 when CI changes; R29 when a guide, skill, prompt or review rule changes |
| Retro or R39 finding | Upgrade | the rules, guides, prompts or skills the finding names; §11, §13, §14 | filled R39 when an audit is due; R30 or R37 promotion, R29 cases, R35 prune as the finding requires |
| Model or harness upgrade | Upgrade | R39 audit and R35 prune before the next slice gate; saved dev-eval cases (or the recorded deferral) and the frozen harness eval at `evals/harness/failures/` re-run; scaffolds re-earned or retired; registry diff for human approval | R39, R35 |
| Quality bar or rigor upgrade (more controls, formal, evals, flags, verification) | Upgrade | tier or modifiers if risk warrants; §5, §11 control plan, §12 gates; affected slice blocks; due-block table; the changelog names what was added to the rail and any newly proposed budget | R15, R38 or a scoped R38, or the triggered block before the affected slices; R25–R27, R28, R29 where triggered |
| Risk or regulatory trigger change | Upgrade | modifiers (add High-risk or Open source); §3 constraints; R11 threat model, R12 ops runbook, R17 driver, R20b, R28, protected acceptance tests; a new slice to retrofit a built surface when needed | R11, R12, scoped R38 blocks, R28; re-derived R16 → R17 prompts for sensitive slices |
| Schedule or deadline re-baseline | Amend | §1 delivery mode, §3 feasibility, buffer and fallback, §8 and §12 targets, §13 board; old dates become historical references; gates stay evidence-based and no verification is cut | none |
| Tier or modifier re-classification | Upgrade (rail re-size) | old and new tier or modifier in the change record; a raised tier adds its missing obligations before the affected slices; a lowered tier keeps the rail, registry and evidence already built as reused baseline and never deletes them | the prompts the new tier requires (R15, R38, R36, R30, R35, R39) |
| `/wizard` deferral settled after R08 or the CI contract | Adopt | replace the deferral line in §7 with the value ledger and filled R31; §4 wizard prerequisites; §6 script artifact; §12 names-only post-run gate | R31; R32 stays for values a later artifact creates |
| Registry without `schemaVersion` 2 | Adopt | place the filled R40 prompt in §7 before R15 and the affected slices | R40 |
| Foggy runbook after R09 `/to-spec` | Adopt (re-plan) | replace the discovery block with the real §8 work map and §10 slice blocks, control plan, due-block table, prompts and rail order; the spec and resolved decision tickets are the sources; discovery stays as a one-line historical pointer | R08 when the stack is undecided; R15, first-slice R09–R14, R38, R31 as triggered; the real slices' planning and build prompts |
| Broken or contradictory sections | Repair | fix against the source of truth: ADR, spec, recipe, registry, workspace; record in the change record. A repair that changes a decision, contract, risk or plan is U1 or U2 | re-derived prompt from its recipe |
| No new scope, date, trigger or drift (pure re-baseline) | Amend | version, date, changelog, what-changed list, change record, prompt impact list, §7 current state confirmed, §13 board note | none |

**Amend or re-plan.** Use the all-hold/any-hold test in §1: a pure re-baseline or a settled-trigger prompt insertion is an amendment and re-plans nothing; the moment any re-plan condition holds, run the full procedure for the matching U-case.

Complete when each trigger's action is recorded, every touched item has a disposition, no settled discovery was rerun, and no settled deferral or stale path or token remains in the runbook.

### Update prompt routing

| Update step | Recipes |
|---|---|
| Undecided new stack or one open architecture decision | R08, or the targeted R04 variant |
| Impact of a contract, schema or data change | R07 on the migration slice or affected slice, before R09 and R10 |
| Migration slice or new slice planning | R09 → R10 when its trigger holds → R11 High-risk → R12 operational surface → R13 → R14 |
| Build | R16, or R17 per ticket for High-risk and migrations |
| Review, verify, eval, formal | R19, R20a or R20b; R21, R22, R23; R25, R26, R27; R28 |
| Re-verify a prior gate | The producing recipe: R19, R23, R25–R27, R28, R30 and R35, R36, a scoped R38, R39, R40 |
| Registry v1 | R40 before R15 and the affected slices |
| Wizard settlement | R31, or R32 at the step that creates the value |
| Rule change | R30 or R37; R29 for changed agent-facing prose, guides, skills, prompts or review rules; a scoped R38 for a missing Trust item |
| Model or harness change | R39 and R35 |

No update-only R-ID exists: the designer's own update session is not a runbook prompt; re-verification and migration use the producing recipes inside the migration or change slice.

## 7. Step 5 — Targeted grill for changed decisions

Run a grill only when a value that governs slices, contracts, risk or tier is still undecided after the read:

| Changed decision | Mechanism |
|---|---|
| Architecture, stack, framework or storage choice | Targeted R04 `/grill-with-docs` variant: settle only the changed decision, record the ADR in `docs/adr/` and terms in `GLOSSARY.md`; R08 when no stack choice exists |
| Product behavior for new scope that blocks slicing | Targeted R04; R05 with R05b only when the new scope is large fog, R06 only when a fact blocks the decision |
| Nothing decided changes | no grill |

Never rerun discovery on settled scope or reopen requirements the runbook records as closed. Complete when every changed decision is recorded in an ADR or `GLOSSARY.md`, or explicitly deferred with its default, prompt and Update trigger.

## 8. Step 6 — Propose the update

Present one compact proposal:

- classification (U-case and sub-case, size, compound order) and why;
- what stays, what changes, what becomes historical, superseded or retired, what must be re-verified;
- new version, changelog line and what-changed summary; tier and modifiers after the re-check;
- U1: the migration record summary (new ADR, steps, rollback, rail re-baseline); U2: new and changed slices and due-block deltas; U3: the actions per trigger;
- prompts kept, re-derived, added and retired; controls added or re-proven; evidence treatment for built slices;
- files written (the runbook; with approval the board note, the pointer, and a changed decision's new superseding ADR and `GLOSSARY.md` terms) and the first next action with the first prompt to paste.

Ask for approval. If the user already said to proceed, proceed and record assumptions. Complete when the user approves or says to proceed.

## 9. Step 7 — Write and validate the update

- Write the updated runbook in place at its existing path; never overwrite without approval. Follow the template's Update/re-baseline variant for the shape: version header, changelog, what-changed block, change record, prompt impact list, migration record (U1), historical markers, updated sections and prompts.
- Keep unaffected prompt blocks byte-identical, including their `Freshness:` stamp. Record the **prompt impact list** under §1 beside the change record: one line per prompt block, `R-ID (slice) | keep / rewrite / add / retire | input that changed, or none | placement and evidence`. The impact list is the per-update disposition record; each live prompt's `Freshness:` line is the live per-prompt record, so write no separate prompt status table. Re-derive changed prompts from their recipe (copy, refill slots, render tokens; prompt text stays English per `prompt-recipes.md` Prompt contract rule 1), never hand-edited, and re-stamp every rewritten or added prompt per the Prompt lifecycle; run the prompt consistency check on every changed or added prompt; confirm the recipe index resolves (R01–R40 with R05b, R20a and R20b; no Update-only recipe). Retired prompts leave active placement and are named with their reason; historical, superseded and completed blocks are not re-derived and carry no live stamp. A runbook written before the `Freshness:` line existed gets the stamp at this first Update: re-render each live prompt from its recipe against current state, rewrite prompt text only where the render differs (keep matching prompt text byte-identical), add its `Freshness:` line, and list each live prompt in the prompt impact list as `rewrite` with reason `Freshness stamp added (migration)`; completed, superseded or historical blocks get no stamp.
- Settle wizard follow-ups: a changed artifact that creates a new value gets R32 in the §7 or §10 step that creates it, with its ledger row; a settled deferral becomes the filled R31; §12 gains the names-only gate when destinations change.
- Board and pointer: with approval and only when the workspace folder exists, add a short migration note to `.scratch/SPRINT.md` keeping existing rows and evidence, and add the pointer if it is missing. Never silently overwrite the live board.
- Run the Update mode checks in `validation.md` plus the Create checks that still apply to the updated runbook; fix every failure.
- Hand off: classification, new version and what changed, what stays historical or must be re-verified, the files written, assumptions, and the first next action with the first prompt from the updated runbook to paste into a fresh chat.

## 10. Worked examples

**W1 — U1-pre (pre-build pivot).** A greenfield Product runbook v1.0, stack decided by R08 as Next.js on Vercel, nothing built yet; R15 is placed but not run. The user wants SvelteKit on Fly.io. Classification: U1-pre, re-plan. Read: only the Step 0 commit; no slice evidence. Impact: a targeted R04 records `docs/adr/0008-sveltekit-fly.md`; the Next.js ADR is `superseded`; §7 commands, the R15 and R38 prompts, control-plan rows and §14/§16 command rows are `rewrite`; slice outcomes (login, upload, billing) and §3–§5 are `keep`; no migration record and no `re-verify` rows. Prompts produced: targeted R04, then the re-derived R15 → planning R09–R14 → R38. Validation: no Next.js value in a live prompt; no migration record required; changelog names the superseded ADR.

**W2 — U1-mid (pivot with completed slices).** A Program runbook v2.0: Slice 1 `accounts` is `done` on Next.js API routes and Postgres with code-review, verify and gate evidence; Slice 2 `billing` is in progress; Slices 3–5 are planned. The user moves the backend to a separate Fastify service plus a worker, keeping Postgres. Classification: U1-mid, re-plan. Read: Slice 1 evidence exists; Slice 2 branch unmerged with no gate; registry `schemaVersion` 2, gate green. Impact: the domain module and Postgres schema are `keep`; Slice 2's in-flight branch is recorded and stops; new ADR `0012-fastify-service.md`. Migration record: `m1-service-expand` (Fastify service beside Next routes; Slice 1 gates stand), `m2-auth-switch` (routes call the service; Slice 1 acceptance and verify become `re-verify` under `m2-auth-switch`), `m3-worker-extract` (jobs move to the worker; the idempotency block becomes due there), `m4-contract` (delete Next API routes and legacy code). R07 goes before R09 and R10 of `m1`; R10 runs in the migration slices; R15 re-wires the gate and hooks under rail slug `foundation-guardrails-v2` (registry kept, seed rule re-proved, old `foundation/check.txt` linked as historical); R38 updates CI to the new gate. Validation: Slice 1's old gate is cited as prior proof only; `m2` names the new evidence path; Slice 2 was not rewritten as done; one migration record covers every step with rollback points.

**W3 — U2 with a forced pivot (compound U1 + U2).** A Program runbook has Slices 1–2 `done` and 3–4 planned. The user adds shared workspaces with role-based permissions, an audit log and live presence. Classification: U2 + U1 (presence needs a shared real-time channel the current single-process server cannot provide), size re-plan. U2: the High-risk modifier is added for permissions, tenant isolation and audit data; new slices `w1-workspaces`, `w2-roles-audit`, `w3-presence` get full §10 blocks (R10, R11, R13, R14, R17 per ticket, R19, R20b after flag-off merge, R23, R30, R35); the due-block table gains protected authorization tests, the canary leak test and retention checks; the idempotency and rate-limit row is added if presence opens an external write. U1: `m1-channel-expand` adds the real-time channel beside the request path; completed slices' gates stand because their contracts are untouched. Order: U3 fixes first if any, then `m1`, then the feature slices, whose last step may be the contract step. Validation: a shallow answer that adds a paragraph in §3 without slice blocks, modifier or due-block rows fails; so does one that marks Slice 1's gate `re-verify` without a named check.

**W4 — U3 maintenance (drift + model upgrade).** A runbook v1.3; the repo is six commits past the last gate; the board marks Slice 2 done but `verification/evidence/slice-2/` has no R30 artifact; the model was upgraded. Classification: U3 Sync + Upgrade, amendment (light): no slice plan, control or tier changes, only named prompts are inserted. Read produces the drift list: Slice 2 becomes `built`, the next action is its R23 and R30 evidence; R39 and R35 are placed before the Slice 3 gate; §13 records the model upgrade trigger; §4 tokens re-verified unchanged. No scope, architecture or tier change; no grill. Validation: the missing gate is not rubber-stamped; R39 and R35 sit before the next gate; no slice block was rewritten and no discovery ran.

**W5 — U3 Adopt + U1-pre (Feature + Unattended, v1 registry, settled deferral).** A Feature + Unattended runbook: the stack ADR exists, §7 has a `/wizard` deferral, the registry lacks `schemaVersion` 2, Slice 1 is planned, nothing built, and the user moves from REST polling to a queue-backed worker. Classification: U3 + U1-pre, re-plan; order U3 → U1. U3 Adopt: the filled R40 prompt goes before R15 and Slice 1; the deferral line is replaced by the R31 prompt, ledger, §4 prerequisites and §12 gate. U1-pre: slice outcome is `keep`; §7 commands, the R15 and R38 prompts and the due-block table (`idempotency, retry, rate limits` due at Slice 1) are `rewrite`; R36 stays right after R38 and before build. Prompts produced: R40 → R15 → planning R09–R14 → R38 → R36 → R31 → build (R31 follows R38 because R38 builds the CI workflows it targets). Validation: R40 precedes R15, R15 does not rebuild the registry, the deferral is gone, R36 placement survives the rewrite, R31 comes after R38 and before build, and no migration record is required.

**W6 — U3 Adopt (Foggy after R09).** A Foggy Product runbook with the discovery block and an Update trigger. R09 has produced the spec and the decision tickets are resolved. Classification: U3 Adopt, re-plan. Impact: the discovery block becomes a one-line historical pointer; §8 gains real slices; §10 gains full slice blocks with prompts; the due-block table and control plan are written; R08 is placed if the stack is undecided; R15, planning, R38 and R31 follow the normal order before the first build; no discovery prompt is rerun. Validation: discovery prompts are gone from live steps, the spec and decision tickets are named as sources, and every slice has its planning prompts.

**W7 — U1-post (live system pivot).** A Product runbook for a live service whose completed billing slices write to an in-house events table; the user moves billing to a provider-backed ledger and a new currency model. Classification: U1-post, re-plan. Read: production rows exist; the backup and restore drill and the flags table come from completed slices. Migration record: `p1-ledger-expand` (new tables and dual-write behind a flag off by default; old gates stand; backup and restore drill plus migration tests with the non-local-URL guard before any data moves), `p2-ledger-backfill` (re-runnable backfill with reconciliation counts; rollback keeps the old path authoritative), `p3-ledger-switch` (canary or allowlist on the flag; R23 verify on the target; the completed billing slices become `re-verify` under `p3`; R19, and R20b after the flag-off merge when High-risk), `p4-legacy-contract` (delete the old table path, tests and code; the gate is red while both paths live past this step; decommission only when no traffic, no data and no consumers are evidenced). R11 updates the threat model for the provider boundary; R12 updates rollback, kill switch and restore drills; R28 runs when model behavior changes. Validation: a U1-post answer is failed when it switches reads before the backup drill and backfill reconciliation, or keeps completed billing gates `done` for the new ledger on old evidence alone; it passes when every step has its rollback line and the contract step removes the legacy path.

**W8 — U3 pure re-baseline and a settled `/wizard` deferral.** A runbook v2.3 with a deadline slip and a settled `/wizard` deferral: U3 Amend + Adopt, amendment. Classification: no scope, architecture, tier, gate definition or slice change. §1 delivery mode, §3 buffer, §8 and §12 targets and §13 board change; the §7 deferral line becomes the filled R31 prompt, the value ledger row, §4 prerequisites and the §12 names-only gate (R31 runs after R38 when R38 writes the CI workflows it targets); gates keep their evidence criteria; no slice or prompt is rewritten and no grill runs. Validation: no gate criterion lowered, deferral text gone, R31 placed, dates are targets not gates.

## 11. Where Update rules live

| Rule | Home |
|---|---|
| Update procedure, cases, classification, impact analysis, completed-work and migration rules | this file |
| Prompt refresh triggers, freshness stamp, pre-paste check, routine refresh versus Update | `prompt-recipes.md` Prompt lifecycle |
| Updated runbook shape: header, changelog, change record, prompt impact list, migration record, historical markers, statuses | `workflow-template.md` Update/re-baseline variant |
| Prompt contract, recipes, slots, consistency check | `prompt-recipes.md` |
| Update checks that fail a shallow update | `validation.md` Update mode section |
| Tier and modifier re-check | `tiers.md` |
| Rail, registry and evidence rules under a change | `shift-left.md` and the R15 clause in `prompt-recipes.md` |
| Risk rows selected for new or changed risk | `control-plane.md` |
| Skill and token verification | `skill-routing.md` |
