# Tiers and modifiers

Pick the tier by **coordination surface**: the lowest tier that covers the work's coordination needs. Express risk through **modifiers**, not by inflating the tier. Size the **control plan** with `control-plane.md`.

## Tiers

| Tier | Signals | Runbook deliverable | Core flow |
|---|---|---|---|
| **Quick** | One sitting; one seam; known change; no cross-cutting design; cheap to revert | Chat recipe; file only if requested | `/tdd` (behavior) or direct edit → `/code-review` → applicable typecheck, lint, tests → `verify` if present → evidence |
| **Feature** | One coherent feature a single spec describes; about 1–5 tickets; days, not weeks | Compact `WORKFLOW.md` (one slice block, no appendices, applicable rows only) | Optional short grill → `/to-spec` → `/architect` if a new shape or contract → `/to-tickets` → build (`/implement-spec`, or `/poteto-mode` per ticket if High-risk) → `/code-review` → verify → gate evidence → retro. Include baseline (present or compact foundation/guardrails phase), seam tests, verify and risk-specific controls |
| **Program** | Several vertical slices over weeks; dependencies; shared architecture; migrations or staged delivery; repeated planning and build cycles | Full `WORKFLOW.md` + tracker | Per-slice cycle and control plan; foundation/guardrails phase if baseline missing; verification-skill lifecycle; flags; targeted interrogation, formal verification, evals and mutation; hardening or rollout if in scope |
| **Product** | Greenfield app or full MVP/V1 to a launchable state; many slices; product-level setup | Full `WORKFLOW.md` + appendices | Program plus initial setup, account wizard, feasibility, control baseline, rollout or launch if in scope |

### Decision rules

- One sitting, one seam, no durable plan → **Quick**. One spec and one build group → **Feature**. Multiple planning/build cycles, shared interfaces across slices or staged rollout → **Program**. Building the product from little or no code to launch → **Product**.
- Size says Feature but risk is high: keep Feature and add **High-risk**. Coordination spans slices: choose Program even when code volume is small.
- Missing baseline controls (CI, typecheck, lint, tests, secret scan): keep the tier and add a foundation/guardrails phase before feature slices for Feature, Program and Product (Quick runs only its applicable checks in place; minimum in `control-plane.md`). Missing tooling or repo never changes the tier.
- Existing PRD or spec set (even without a repo): apply **Existing specs**. Do not inflate into open discovery; synthesize slices from the document and limit any grill to gaps that block slicing.
- No repo yet: apply **Greenfield**. Step 0 bootstrap creates only the project folder, `git init`, `.gitignore`, the `/setup-matt-pocock-skills` setup (tracker and repo docs), and an initial commit of those setup files (no stack choice, code or slices).
- No document and foggy goal: apply **Foggy**. Choose the tier from the known outcome; discovery is the first phase after Step 0, inside that working directory: `/wayfinder` for large fog, `/grill-with-docs` for a contained decision; `/grill-me` only for an idea with no working directory.
- Update mode: re-check the tier against the current coordination surface. If scope grew, re-tier explicitly and record it in the changelog; preserve completed work and re-baseline gates only explicitly. Missing baseline controls follow the foundation/guardrails rule above, never a retroactive claim.

## Modifiers

| Modifier | When | Effect on the runbook |
|---|---|---|
| **Deadline-driven** | Real target date and limited capacity | Feasibility check (effort vs availability), target dates per gate, buffer and fallback; gates still need control evidence |
| **Evidence-driven** | No hard date, or quality over speed | Phases and binary evidence gates; dates optional or reference only |
| **Greenfield** | No repo, empty repo, or no product code | No repo: Step 0 bootstrap (folder, `git init`, `.gitignore`, `/setup-matt-pocock-skills`, initial commit of setup files). Empty repo: run `/setup-matt-pocock-skills`. `/wizard` for accounts; foundation/guardrails phase (`control-plane.md`) before feature slices |
| **Brownfield** | Existing code, CI or tracker | Baseline verification and control audit first; respect existing conventions; migrations via expand–contract; `/blast-radius` for impact; `/triage` only for raw incoming issues; missing baseline goes in the foundation/guardrails phase |
| **High-risk** | Auth or permissions, money or billing, PII, destructive data ops, external writes, untrusted input or LLM, concurrency | Control plan and threat model up front; apply matching rows in `control-plane.md`; flags off by default with canary/allowlist and kill switch; spend caps where money, quotas or metered usage exist; `/interrogate` on each sensitive diff; targeted mutation, formal invariants and evals where risk matches; safe observability; human security review or pentest where warranted |
| **Foggy** | Open decisions block the route; slices are unclear | After Step 0 (or in the existing folder): `/wayfinder` for large fog, `/grill-with-docs` for a contained decision (or `/prototype` + `/research`); `/grill-me` only with no working directory; no fabricated slices; re-baseline in Update mode after `/to-spec` before building |
| **Existing specs** | PRD, specs or architecture exist | Treat as sources of truth; synthesize slices from them; do not rerun discovery; control plan still comes from actual risk |
| **Open source** | Public repository | Apply the Open-source row in `control-plane.md`: fork-safe CI, dependency and secret hygiene, branch/owner review, release integrity, private vulnerability reporting; hosted-service controls only if it also runs a hosted service or stores user data |
| **Solo** | One human operator (default) | Lean roles; human owns product decisions and gates; file-based memory; explicit prompts |
| **Team** | Multiple humans | Name owners for slices and gates; PR and merge rules; sync points |

## Worked examples

- **Quick:** "fix a pagination bug with a known repro" → `/tdd` red test, fix, `/code-review` from base, typecheck/lint/tests, verify; no runbook file.
- **Feature:** "add CSV export to the dashboard" → one spec, three tickets, not High-risk; short runbook with CI baseline, seam tests, review, verify; record why formal and evals are not warranted.
- **Program + High-risk + Brownfield:** "replace cookie sessions with OAuth" → multiple slices; baseline controls and expand–contract migration; flags/canary; interrogation; contract and session-state tests; formal session state machine; verify skill; safe observability.
- **Program + Existing specs + High-risk:** "add billing entitlements to an existing app" → checkout, portal and quota slices; fake-provider contract tests; model-based quota/trial state machine with fake clock; formal invariants for idempotency and non-negative quotas; flags, kill switch and spend caps; evals only if AI/LLM behavior is involved.
- **Feature + Open source:** "add a parser import command to an open-source CLI" → CI matrix, property/fuzz tests, secret scanning, dependency review, release provenance; no billing, user-data backups or kill switches.
- **Product + High-risk + Existing specs:** "Kobudo Security V1 from the PRD" → skeleton, findings, Fix PR base/AI, onboarding, billing (Polar as Merchant of Record; no direct Stripe integration in this example), scanner and launch; foundation/guardrails phase when baseline controls are missing; per-slice controls (property/fuzz parsers, contract tests, targeted mutation, formal invariants for write paths and plan/trial states, evals with sealed hold-out, safe observability, flags/kill switches); verify-skill lifecycle; hardening and launch.
- **Product + Foggy:** "new B2B tool with only an idea" → wayfinder or grill first, then `/to-spec` and the rest.
- **Product + Existing specs + Greenfield (PRD only, no repo):** "develop my product from this PRD" → PRD is source of truth; agree where the runbook lives; Step 0; foundation/guardrails phase; slices from the PRD with controls from its risks; targeted `/grill-with-docs` after Step 0 only for gaps that block slicing.
