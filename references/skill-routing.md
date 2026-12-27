# Optional guides and combination rules

**ask-matt** and **poteto-help** own the route for Matt and pstack skills. This file covers only what those maps do not: optional guides outside both libraries and the designer's combination rules.

Precedence: a skill's own `SKILL.md` wins over this file and over a map summary; a meta map wins over this file for a library skill.

## Optional guides (outside ask-matt and poteto-help)

Name a guide only when installed in the runtime and in scope; otherwise express the requirement through `control-plane.md` and the gates. These are skills, not slash commands; use the runtime's invocation syntax. Take gates from `control-plane.md`, not the guide's full checklist, and adapt examples to the repo's stack and real commands.

| Guide (when installed) | Use when | Skip when |
|---|---|---|
| `frontend-ui-engineering` | A slice adds or changes web UI; pair with accessibility checks and the project verify skill | Backend or CLI-only work |
| `ci-cd-and-automation` | Foundation/guardrails phase, or a slice changes CI, deployment or pipeline speed | Baseline CI exists and CI/deploy is untouched; Quick |
| `shipping-and-launch` | Product, launch, staged rollout or rollback is in scope | Slices with no release step |
| `security-and-hardening` | Auth, sessions, secrets, untrusted input or external writes are in scope | No sensitive surface |
| `observability-and-instrumentation` | The slice adds logs, metrics, traces, alerts or an operational surface | No operational surface |
| `constraint-driven-development` | A written quality bar (floor plus numeric thresholds with a command each) or non-automatable rules; `CONSTRAINTS.md` holds it, mirrored in the control plan | Existing controls already cover the bar |
| `accessibility-engineering` | Scope or a real regression sets an accessibility bar | No accessibility requirement |
| `performance-optimization` | Scope or a real regression sets a performance bar | No performance requirement |

## Combination rules

1. **Planning chain stays in one context.** Discovery or grill → `/to-spec` → `/architect` → `/to-tickets` in one unbroken chat; phase boundaries belong to `ask-matt`. Publish or commit artifacts, record external tracker references in the runbook's §6, then `/clear` and build in a new chat. Architecture names invariants, failure modes and their controls; tickets carry guardrail/test and evidence command.
2. **Files are the shared memory.** A fresh chat gets explicit paths or published tracker references: spec, architecture, tickets, `GLOSSARY.md`, `docs/adr/`, `CONSTRAINTS.md` when present. Never rely on "as we discussed".
3. **Architecture is explicitly saved and passed.** `/architect` has no fixed output path: name `.scratch/<slug>/architecture.md` in its prompt. `/implement-spec` does not auto-read it, so put the path in the build prompt, not inside tickets (they avoid paths). A build that must deviate reports before changing it.
4. **Pick the right driver.** Normal slice → `/implement-spec`. High-risk or sensitive (auth, money, write paths, migrations, untrusted input, external side effects) → `/poteto-mode` per ticket, one fresh chat per ticket, merged only when its check is green. One ticket → `/implement`. Small known change → Quick.
5. **Flags and sensitive behavior.** High-risk behavior ships off by default and follows `workflow-template.md` §9.6. Include a kill switch, plus spend caps when money, quotas or metered usage exist.
6. **Verification lifecycle.** Create the verify skill once with `/create-verification-skill` at the first deployable flow. Per behavior change, update only touched feature files or harness and run `verify` on the §7 verification target. Reserve `/maintain-verification-skill` for periodic full-map passes, hardening or suspected drift (own PR). Evidence under `verification/evidence/<slug>/`; "tests pass" alone is not verification evidence.
7. **Interrogation needs a concrete target.** Default scope is the branch diff against base: pre-merge `git diff <base>...<branch>`, post-merge `git diff <slug>-start..HEAD` with the slice-start tag created before the slice; `main...<branch>` is empty once merged. State intent, out-of-scope and attack surfaces; proven findings only; no findings is valid; fix blockers in a fresh chat and re-run.
8. **Formal verification is targeted.** Create it only after code and invariant exist; keep 1–3 costly invariants tests reach poorly. Run or update the project's formal skill in-slice when covered code changes; `/maintain-formal-verification-skill` covers skipped changes, merges, drift or a maintenance pass. Record the maintenance trigger and failure meaning.
9. **No ceremony for its own sake.** Quick has no spec or tickets; well-scoped work skips wayfinder; one grill serves the effort unless a new decision opens. Size controls to tier and risk; never a uniform checklist. Add no discovery, legal or GTM work unless scope requires it.
10. **The human owns product decisions and gates.** Agents gather facts, design, build and prove. A green compile is not proof; demand command output, stored values, flow evidence or video.
11. **Verify availability before naming a skill.** Discover skills through the host catalog or documented paths; never assume another host's directories or syntax. Use a library skill or optional guide only if the host can load it now; otherwise record a prerequisite or fallback. Use a personal or custom skill only when the user names it (read its `SKILL.md` and verify it loads); do not scan for substitutes.
12. **Prompt shape.** Base prompts on `poteto-help`'s `prompting.md` and `recipes.md` as adapted in `prompt-recipes.md`. Render every invocation, including session commands, in the host's verified syntax per its Host syntax rule. When a step changes behavior or risk, require its guardrail/test and evidence command.
13. **Self-governing codebase.** Apply `control-plane.md`: prefer deterministic controls to prose, size each to tier and risk, and name its path or config, real command, gate and evidence. A repeated error becomes the strongest preventing control. Keep tests hermetic, fixtures synthetic or licensed OSS; add SaaS or subprocessors only with an ADR and trust/privacy update.
14. **Open source is a modifier, not a hosted service.** Every public repo gets the Open-source row in `control-plane.md`; hosted-service controls apply only when it also runs a hosted service or stores user data.
