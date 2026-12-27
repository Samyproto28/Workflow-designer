# Optional guides and combination rules

**ask-matt** and **poteto-help** own the route for the Matt and pstack skills. Read both fresh on every run: they ship with their libraries, so new, renamed or removed skills reach the runbook through them. This file is not a routing map; it covers only what those two meta skills do not own:

- optional guides from outside both libraries (table below);
- combination rules the designer applies when assembling the runbook.

Precedence: a skill's own `SKILL.md` wins over this file and over a map's summary; when a meta map and this file disagree about a library skill, the meta map wins.

## Optional guides (outside ask-matt and poteto-help)

Name a guide only when it is installed in the runtime and its dimension is in scope; otherwise express the requirement through `control-plane.md` and the runbook gates. These are skills, not slash commands; use the runtime's invocation syntax. Take the gates from `control-plane.md`, not from the guide's full checklist, and adapt its examples to the repo's stack and real commands.

| Guide (when installed) | Use when | Skip when |
|---|---|---|
| `frontend-ui-engineering` | The slice adds or changes a web UI; pair with accessibility checks and the project's verification skill | Backend or CLI-only work |
| `ci-cd-and-automation` | Foundation/guardrails phase, or a slice changes CI, deployment or pipeline speed | Baseline CI exists and the slice leaves CI/deploy alone; Quick |
| `shipping-and-launch` | Product, launch, staged rollout or rollback is in scope | Slices with no release step |
| `security-and-hardening` | Auth, sessions, secrets, untrusted input or external writes are in scope | No sensitive surface |
| `observability-and-instrumentation` | The slice adds logs, metrics, traces, alerts or an operational surface | No operational surface |
| `constraint-driven-development` | The project needs a written quality bar or non-automatable rules; keep `CONSTRAINTS.md` short and tool-first | Existing controls already cover the bar |
| `accessibility-engineering` | The scope or a real regression sets an accessibility bar | No accessibility requirement |
| `performance-optimization` | The scope or a real regression sets a performance bar | No performance requirement |

## Combination rules

1. **Planning chain stays in one context.** Discovery or grill → `/to-spec` → `/architect` → `/to-tickets` happen in one unbroken chat; phase-boundary tactics belong to `ask-matt`. Commit the artifacts, then `/clear` and start the build in a new chat. Architecture names invariants, failure modes and the controls covering them; tickets carry their guardrail/test and evidence command.
2. **Files are the shared memory.** A fresh chat gets explicit paths: spec, architecture, tickets, `GLOSSARY.md`, `docs/adr/`, `CONSTRAINTS.md` when present. Never rely on "as we discussed".
3. **Architecture is explicitly saved and passed.** `/architect` has no fixed output path: name `.scratch/<slug>/architecture.md` in the prompt. `/implement-spec` does not automatically read it, so put its path in the build prompt and in the tickets. A build that must deviate from it reports before changing it.
4. **Pick the right driver.** Well-specified normal slice → `/implement-spec`. High-risk or sensitive slice (auth, money, write paths, migrations, untrusted input, external side effects) → `/poteto-mode` per ticket, one fresh chat per ticket, each ticket merged only when its check is green. One ticket → `/implement`. Small known change → Quick recipe.
5. **Flags and sensitive behavior.** Risky behavior ships off by default. Order: merge with the flag off → `/interrogate` on an explicit diff → fix blockers and re-run → enable in staging → run `verify` → production only after the gate, starting with a canary/allowlist repo or account. Include a kill switch and test usage/spend caps with a fake provider.
6. **Verification lifecycle.** Create the verification skill when the first deployable user flow exists. Every slice that changes behavior gets `/maintain-verification-skill` and a `verify` run against staging. Save evidence under `verification/evidence/<slug>/`. "Works locally" and "tests pass" are not staging evidence.
7. **Interrogation needs a concrete target.** Its default scope is a branch diff against the base; after a merge give it an explicit range such as `git diff <tag>-start..HEAD` or `main...<branch>`. State intent, out-of-scope, and attack surfaces. It returns verified findings only; no findings is valid. Fix blockers in a fresh chat, then re-run.
8. **Formal verification is targeted.** Create it only after the code and invariant exist, and name where it must be maintained. Keep to 1–3 high-value invariants whose failure is costly and tests reach poorly: for example one open fix PR per original PR, write path restricted to allowed refs, webhook idempotency, quota/entitlement accounting, subscription/trial states. Record the maintenance trigger and what a failure means.
9. **Fog gets wayfinder; settled scope gets `/to-spec`.** With a clear PRD or spec, skip `/wayfinder`; use it only when the route itself needs decisions charted.
10. **No ceremony for its own sake.** Quick has no spec/tickets; well-scoped work skips wayfinder; a single grill serves the whole effort unless a new decision genuinely opens. Size controls to tier and risk: the smallest set that catches the expensive failure modes, never a uniform checklist. Add no discovery, legal or GTM work unless the scope requires it.
11. **The human owns product decisions and gates.** Agents gather facts, design, build and prove. A green compile is not proof; demand command output, stored values, flow evidence or video.
12. **Verify availability before naming a skill.** Discover skills through the host's own catalog or documented skill paths; never assume another host's directories or syntax. A library skill routed by a meta map or an optional guide from the table above is used only if the host can load it in this session; otherwise record it as a prerequisite or offer a fallback. Use a personal or custom skill only when the user names it (read its `SKILL.md` and verify it loads); do not scan installed skills for substitutes.
13. **Prompt shape.** State goal and intent, inputs with paths, scope boundaries, done check, and real constraints; let each skill run its own internal process. Prompts that trigger skills must use the exact invocation syntax the runtime exposes. When a step changes behavior or risk, require the guardrail/test and its evidence command.
14. **Self-governing codebase.** Apply `control-plane.md` at the size the tier and risk earn: prefer types, static checks, tests, formal methods, runtime guards, CI and evals to prose rules; every control names its path/config, actual command or check, gate and evidence; a repeated error becomes the strongest control that prevents it. Keep tests hermetic and fixtures synthetic or licensed OSS; new SaaS/subprocessors need an ADR and trust/privacy update.
15. **Open source is a modifier, not a hosted service.** Every public repo gets the Open-source row in `control-plane.md`; hosted-service controls apply only when the project also runs a hosted service or stores user data.
