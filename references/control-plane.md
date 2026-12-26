# Control plane

A runbook leaves a codebase that catches its own mistakes. Design a **control plan** for every project: the smallest set of deterministic controls that catches its expensive failure modes, plus the few agent-judgment rules tools cannot replace. Size the plan to tier and risk (`tiers.md`); never apply a uniform checklist to every repo.

## Control hierarchy

Prefer the highest-leverage control that fits:

1. **Types and domain model** — make illegal states unrepresentable (discriminated unions, branded IDs, state types); parse and validate external input once at every boundary.
2. **Static analysis** — typecheck, lint and custom rules, import/architecture boundaries, dead-code detection, secret scanning.
3. **Tests** — integration/E2E at seams; golden/approval outputs; property/fuzz on parsers and invariants; model-based state-machine tests with a fake clock; contract tests for ports/adapters; differential tests where two implementations must agree; negative/security tests; targeted mutation testing on critical modules to prove the tests bite.
4. **Formal methods** — a model check or proof for 1–3 invariants whose failure is costly and tests reach poorly: write paths, permissions, one-open-resource limits, idempotency, quota/ledger non-negativity, subscription/state machines with retries. Record model, harness, properties, creation/maintenance steps, and what a failure means; use `/create-formal-verification-skill` and `/maintain-formal-verification-skill` when installed.
5. **Runtime** — fail-closed boundary validation, exhaustive variant checks, cheap domain invariants; safe structured logs/metrics/traces with allowlisted fields and opaque correlation IDs. Keep raw payloads, code, diffs, prompts, secrets and PII out of logs and analytics.
6. **CI and evals** — required checks on frozen dependencies with pinned runtimes; hermetic tests (no network, no real credentials); branch protection; fast pre-merge suite separated from slower gate suites for mutation/formal/evals. Product evals for AI/LLM behavior: labelled positives and negatives, sealed hold-out, pass threshold before enabling or changing a class/model/prompt/skill. Agent-rule evals: save 3–5 representative cases when changing a prompt, skill, `AGENTS.md`, `CONSTRAINTS.md`, verify or review rule; revert if results get worse.
7. **Agent judgment** — a short rule in `CONSTRAINTS.md` or the runbook only for what levels 1–6 cannot decide. Each rule states how it is checked or evaluated, and stays short.

## Promotion rule

A repeated error or correction becomes the strongest control that can prevent it: type, validator, lint/architecture rule, test, CI check, runtime assertion, or eval case. When no tool fits, write one short `CONSTRAINTS.md` rule, evaluate it with a few saved cases, and remove it if it does not improve results. Close slices with `/retro`; when a lesson exists, include at least one concrete environment/control change. Use `/correct` on repeated agent errors and `/no-prose` when agent-facing instructions accumulate.

## Risks and their default controls

Pick the rows that match the project's real risk, then delete anything the risk does not earn. A pure library or static site will match only a few rows; a service with auth, data and external providers will match many.

| Surface | Controls to consider |
|---|---|
| Auth, permissions, tenant isolation | Typed identities and roles; authz tests including cross-tenant negative cases; contract tests at boundaries; runtime fail-closed checks; formal invariant for the write/read authorization rule when failure is costly; mutation on guards. |
| Money, billing, quotas, entitlements | Contract tests against a fake payment provider; model-based tests with fake clock and out-of-order/duplicate events; idempotency and replay tests; formal invariants (single trial, no negative quota, no double charge); usage/spend caps and kill switch tested with a fake provider; restore drill before live payments. |
| External writes (APIs, email, etc.) | Allowlist/ref/path tests including traversal; one writer/token-broker boundary; negative tests for forbidden targets; contract tests against fakes; formal invariants for write path and one-open-change limits; flags off by default, canary/allowlist, kill switch; mutation on write guards. |
| External providers and failure modes | Contract tests with fakes and failure injection: timeout, rate limit (for example 429), malformed or partial response, retry/backoff, duplicate/replayed webhook or event; idempotency keys; bounded queues and recovery for a stalled worker/lease; watchdog/alerts tested with a fake provider. Add load or soak tests only where throughput or concurrency is a real risk. |
| Untrusted input, parsers, LLM | Validate once at the boundary; property/fuzz parsers; strict schema for model output; prompt-injection suite; tool allowlist and budgets; eval gate on a labelled corpus and hold-out before enabling or changing LLM behavior; keep prompts/code/diffs ephemeral. |
| PII and sensitive data | Data classification; allowlist tests for logs/metrics; retention and deletion tests; synthetic or licensed OSS fixtures only (no real client data in fixtures/evals/replay); retention and processor updates documented in ADRs and the trust page. |
| State machines, concurrency, idempotency | Model-based tests with fake clock and shuffled events; contract tests; property tests for invariants; formal model for concurrency/retry invariants; duplicate/replay tests. |
| Schema and data migrations | Expand–contract; migration tests against an ephemeral/local DB; backup/restore drill; documented rollback. |
| Secrets and credentials | Short-lived tokens or OIDC federation where possible; least-privilege scopes; one broker/writer boundary for privileged tokens; secret scanning on pushes and pull requests; secrets kept out of logs and artifacts; versioned secrets with dual-secret overlap for webhooks and a documented rotation/recovery path. |
| Persistent data, backups and releases | Backup and restore drill using synthetic data only; documented rollback; for shipped artifacts, a staged/canary release path and a withdraw/deprecate route; recovery of package-registry or release credentials. |
| UI and accessibility | Typed states; interaction/integration tests; automated accessibility checks plus the manual pass the project requires; verification-skill evidence. |
| Open-source repository | Public-repo baseline: fork-safe CI (least-privilege CI tokens, no secrets exposed to fork PRs or untrusted scripts), dependency review and update automation, secret scanning and push protection, branch protection and code-owner review, signed releases or build provenance, private vulnerability reporting (`SECURITY.md`), license-compatible fixtures. Add the hosted-service rows (money, PII, user-data backups, kill switches) only if the project also runs a hosted service or stores user data; a pure library or CLI can skip them. |
| Low-risk business logic | Typecheck, lint, integration/unit tests at seams, review, verify if present. |

## Foundation/guardrails phase (minimum)

When baseline controls are missing, add this phase before feature slices: compact for a Feature, fuller for Program/Product. It installs and proves:

- frozen dependency install and pinned runtime;
- required CI checks and branch protection: typecheck, lint, tests, build/package, secret scan;
- import/architecture boundaries and dead-code detection where the stack supports them;
- one hermetic test at the main seam or contract that runs from a clean checkout, plus the project's documented test command;
- `CONSTRAINTS.md` only when non-automatable agent rules already exist; keep it short and tool-first.

Add threat model, observability baseline, eval skeleton, backup/restore, flags or public-repo supply-chain controls only when the project's risks call for them. The phase records its evidence and never rewrites completed slices.

## Guardrails against bureaucracy

- Scale to tier and risk. Quick: typecheck, lint, repro/regression test, review, verify if present. Feature/Program/Product: add the missing baseline in a foundation/guardrails phase, then only the risk-specific controls above. Target mutation and formal work at critical modules and gates, not every slice.
- Every control in the runbook names its file/config path, the project's actual command or check, the gate it belongs to, and the evidence it leaves. When a risky dimension is missing a control, say why in one line.
- Reuse the project's existing tools and commands. One home per fact: ADRs/specs own decisions and limits; the runbook points at paths; `CONSTRAINTS.md` holds only non-automatable rules and stays short.
- Keep tests and CI hermetic: no network, no real credentials, no production data. Use fakes for external services; use sandbox/staging only for explicit verification gates.
- Use synthetic or licensed OSS fixtures only. Put a sealed hold-out in a separate private store, keeping only its manifest/hash in the repo; keep real client prompts/code/diffs out of replay and evals.
- Prefer AST codemods for repo-wide rewrites. Add a new SaaS/subprocessor only with an ADR and trust/privacy page update. Keep build artifacts out of git.
- A gate needs evidence: check output, eval/formal report, or verify artifact. "Tests pass" or "it compiles" without the result is not evidence.

## Where the runbook carries it

- **Planning (`/to-spec`, `/architect`, `/to-tickets`):** put the control plan in `spec.md` and `architecture.md`; architecture names types, boundaries, invariants and the controls covering each failure mode; each ticket carries its guardrail/test and evidence command.
- **Build:** implement each guardrail/test in the same ticket as its behavior; report commands and results; remove dead code and legacy APIs in the change that replaces them.
- **Gate and close:** run required CI, the planned controls and verification; inspect evidence; update `CONSTRAINTS.md` only when a rule cannot be automated; run `/retro`; use `/improve-codebase-architecture` after a slice that leaves real structural debt.
- **Risky behavior:** merge with the flag off; enable in staging after gates; canary/allowlist before general rollout; test the kill switch and usage/spend caps with a fake provider; write the rollback path.
- **Update/re-baseline:** when the existing runbook lacks the baseline controls, add a foundation/guardrails phase before the affected slices; preserve completed evidence and history; never claim retroactive compliance.
