# Tiers and modifiers

Pick the tier by **coordination surface**: the lowest tier that covers the work's coordination needs. Express risk through **modifiers**, not by inflating the tier. Size the **control plan** with `control-plane.md`.

## Tiers

| Tier | Signals | Runbook deliverable | Core flow |
|---|---|---|---|
| **Quick** | One sitting; one seam; known change; no cross-cutting design; cheap to revert | Recipe in chat; no file unless the user asks for one | `/tdd` (for behavior) or direct edit → `/code-review` → run the applicable typecheck/lint/tests → `verify` if the project has one → report evidence |
| **Feature** | One coherent feature a single spec can describe; roughly 1–5 tickets; days rather than weeks | Short `WORKFLOW.md` (about 1–2 pages) | optional short grill → `/to-spec` → `/architect` if a new shape/contract → `/to-tickets` → build (`/implement-spec`, or `/poteto-mode` per ticket if high-risk) → `/code-review` → verify → gate evidence → retro. Include a compact control plan: baseline controls (already present or via a compact foundation/guardrails phase), seam tests, verify, and risk-specific controls |
| **Program** | Several vertical slices over weeks; dependencies; shared architecture; migrations or staged delivery; repeated planning/build cycles | Full `WORKFLOW.md` + tracker | Per-slice cycle with a control plan per slice; foundation/guardrails phase if the baseline is missing; verification-skill lifecycle; flags; targeted interrogation, formal verification, evals and mutation; hardening/rollout if in scope |
| **Product** | A greenfield app or full MVP/V1 built to a launchable state; many slices; product-level setup | Full `WORKFLOW.md` + appendices | Program plus initial setup, account wizard, feasibility, control baseline, rollout/launch if in scope |

### Decision rules

- One sitting, one seam, no durable plan → **Quick**.
- One spec covers the work and one build group can deliver it → **Feature**.
- Needs multiple planning/build cycles, shared interfaces across slices, or staged rollout → **Program**.
- Building the product itself from little or no code to launch → **Product**.
- If the size says Feature but risk is high, keep Feature and add the High-risk modifier. If coordination spans slices, choose Program even when the code volume is small.
- If the project lacks baseline controls (CI, typecheck, lint/tests, secret scan), keep the tier and add a foundation/guardrails phase before feature slices (minimum in `control-plane.md`); missing tooling or a missing repo does not change the tier.
- With an existing PRD/spec set (even when there is no repo yet), apply **Existing specs**: do not inflate into open discovery; synthesize slices from the document and limit any grill to gaps that block slicing.
- With no repo yet, apply **Greenfield** and start the work map with Step 0 bootstrap.
- If the goal itself is foggy and there is no document, apply **Foggy**: choose the tier from the known outcome and make the first runbook step `/wayfinder` (large fog) or `/grill-me` (no repo) / `/grill-with-docs` (repo).
- In Update mode, re-check the tier against the current coordination surface. If scope grew (for example Feature to Product), re-tier explicitly and record it in the changelog; preserve completed work and re-baseline gates only explicitly. Missing baseline controls from an earlier version become a foundation/guardrails phase before affected slices, never a retroactive claim.

## Modifiers

| Modifier | When | Effect on the runbook |
|---|---|---|
| **Deadline-driven** | Real target date and limited capacity | Feasibility check (effort vs availability), target dates per gate, buffer and fallback; gates still require control evidence |
| **Evidence-driven** | No hard date, or the user prioritizes quality over speed | Phases and binary evidence gates; dates are optional/reference only |
| **Greenfield** | No repo yet, empty repo, or no product code | Step 0 bootstrap (project folder, `git init`, `.gitignore`, tracker, setup skill), `/wizard` for accounts; run the foundation/guardrails phase (`control-plane.md`) before feature slices |
| **Brownfield** | Existing code, CI, or tracker | Baseline verification and control audit first; respect existing conventions; migrations via expand–contract; `/blast-radius` for impact; `/triage` only for raw incoming issues; missing baseline controls go in the foundation/guardrails phase |
| **High-risk** | Auth/permissions, money/billing, PII, destructive data ops, external writes, untrusted input/LLM, concurrency | Control plan and threat model up front; apply the matching risk rows in `control-plane.md`: flags off by default with canary/allowlist, kill switch and spend caps tested with a fake provider, `/interrogate` on each sensitive diff, targeted mutation/formal invariants/evals, safe observability; human security review/pentest where warranted |
| **Foggy** | Open decisions block the route; slices are not clear yet | First runbook step `/wayfinder` (or `/prototype` + `/research`); do not fabricate detailed slices |
| **Existing specs** | PRD/specs/architecture already exist | Treat them as sources of truth; synthesize slices from them; do not rerun discovery; the control plan still comes from actual risk |
| **Open source** | Public repository with external contributors or untrusted forks | Apply the Open-source row in `control-plane.md`: fork-safe CI, dependency and secret hygiene, branch/owner review, release integrity, private vulnerability reporting; hosted-service controls only when the project also runs a hosted service or stores user data |
| **Solo** | One human operator (default) | Lean roles; the human owns product decisions and gates; file-based memory; explicit prompts |
| **Team** | Multiple humans | Name owners for slices and gates; PR/merge rules; sync points |

## Worked examples

- **Quick:** "fix a pagination bug with a known repro" → `/tdd` red test, fix, `/code-review`, run typecheck/lint/tests, verify; no runbook file.
- **Feature:** "add CSV export to the dashboard" → one spec, three tickets, not high-risk; short runbook with a compact control plan (CI baseline, seam tests, review, verify); record why formal and evals are not warranted.
- **Program + High-risk + Brownfield:** "replace cookie sessions with OAuth" → multiple slices; baseline controls and expand–contract migration; flags/canary; interrogation; contract/session-state tests; formal session state machine; verification skill; safe observability.
- **Program + Existing specs + High-risk:** "add billing entitlements to an existing app" → slices for checkout, portal and quota enforcement; fake-provider contract tests; model-based quota/trial state machine with fake clock; formal invariants for idempotency and non-negative quotas; flags, kill switch and spend caps tested with a fake provider; evals only if AI/LLM behavior is involved.
- **Feature + Open source:** "add a parser import command to an open-source CLI" → compact control plan: CI matrix, property/fuzz tests for the parser, secret scanning and dependency review, release provenance; no billing, user-data backups or kill switches.
- **Product + High-risk + Existing specs:** "Kobudo Security V1 from the PRD" → skeleton, findings, Fix PR base/AI, onboarding, billing (Polar as Merchant of Record; no direct Stripe integration in this example), scanner and launch; foundation/guardrails phase before feature slices when baseline controls are missing; per-slice control plan (property/fuzz rules and parsers, contract tests, targeted mutation, formal invariants for write paths and plan/trial states, evals with sealed hold-out, safe observability, flags/kill switches); verification-skill lifecycle; hardening/launch.
- **Product + Foggy:** "new B2B tool with only an idea" → wayfinder/grill first, then `/to-spec` and the rest.
- **Product + Existing specs + Greenfield (PRD only, no repo):** "develop my product from this PRD" → read the PRD as the source of truth; agree where the runbook lives; Step 0 bootstrap; foundation/guardrails phase; slices synthesized from the PRD with controls derived from its risks; a targeted `/grill-me` or `/grill-with-docs` only for gaps that block slicing.
