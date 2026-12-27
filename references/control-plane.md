# Control plane

Design a **control plan** for every project: the smallest set of deterministic controls that catches its expensive failure modes, plus the few agent-judgment rules tools cannot replace. Size it to tier and risk (`tiers.md`); never apply a uniform checklist.

## Control hierarchy

Prefer the highest-leverage control that fits:

1. **Types and domain model:** make illegal states unrepresentable (discriminated unions, branded IDs, state types); parse and validate external input once at every boundary.
2. **Static analysis:** typecheck, lint and custom rules, import or architecture boundaries, dead-code detection, secret scanning.
3. **Tests:** integration or E2E at seams; golden or approval outputs; property and fuzz tests on parsers and invariants; model-based state-machine tests with a fake clock; contract tests for ports and adapters; differential tests where two implementations must agree; negative and security tests; targeted mutation on critical modules to prove the tests bite.
4. **Formal methods:** a model check or proof for 1–3 invariants whose failure is costly and tests reach poorly: write paths, permissions, one-open-resource limits, idempotency, quota or ledger non-negativity, subscription and state machines with retries. Record model, harness, properties, creation and maintenance steps, and what a failure means; use `/create-formal-verification-skill` and `/maintain-formal-verification-skill` when installed.
5. **Runtime:** fail-closed boundary validation, exhaustive variant checks, cheap domain invariants; safe structured logs, metrics and traces with allowlisted fields and opaque correlation IDs. Keep raw payloads, code, diffs, prompts, secrets and PII out of logs and analytics.
6. **CI and evals:** required checks on frozen dependencies and pinned runtimes; hermetic tests; branch protection; fast pre-merge suite separate from slower gate suites for mutation, formal and evals. Product evals for AI/LLM: labelled positives and negatives, sealed hold-out, pass threshold before changing a class, model, prompt or skill. Agent-rule evals: save 3–5 cases when changing a prompt, skill, `AGENTS.md`, `CONSTRAINTS.md`, verify or review rule; revert if results worsen.
7. **Agent judgment:** a short rule in the runbook or `CONSTRAINTS.md` only for what levels 1–6 cannot decide. With `constraint-driven-development`, `CONSTRAINTS.md` is the written quality bar: floor rules plus numeric thresholds, each with its `Checked by` command, mirrored in the control plan and gates. Without that guide, keep it to short judgment rules. Each rule states how it is checked or evaluated.

## Promotion rule

A repeated error or correction becomes the strongest control that can prevent it: type, validator, lint or architecture rule, test, CI check, runtime assertion or eval case. When no tool fits, write one short rule (in `CONSTRAINTS.md` when used), evaluate it with a few saved cases, and remove it if it does not improve results. Close slices with `/retro` and at least one concrete environment or control change when a lesson exists. Use `/correct` on repeated agent errors and `/no-prose` when agent-facing instructions accumulate.

## Risks and their default controls

Pick the rows that match the project's real risk, then delete anything the risk does not earn. A pure library or static site matches only a few rows; a service with auth, data and external providers matches many.

| Surface | Controls to consider |
|---|---|
| Auth, permissions, tenant isolation | Typed identities and roles; authz tests including cross-tenant negatives; boundary contract tests; runtime fail-closed checks; formal invariant for costly authorization rules; mutation on guards. |
| Money, billing, quotas, entitlements | Contract tests against a fake payment provider; model-based tests with fake clock and out-of-order or duplicate events; idempotency and replay tests; formal invariants (single trial, non-negative quota, no double charge); usage/spend caps and kill switch tested with a fake provider; restore drill before live payments. |
| External writes (APIs, email) | Allowlist, ref and path tests including traversal; one writer or token-broker boundary; negative tests for forbidden targets; contract tests against fakes; formal invariants for write path and one-open-change limits; flags off by default, canary or allowlist, kill switch; mutation on write guards. |
| External providers and failure modes | Contract tests with fakes and failure injection: timeout, rate limit (for example 429), malformed or partial response, retry/backoff, duplicate/replayed webhook or event; idempotency keys; bounded queues and recovery for a stalled worker or lease; watchdog/alerts exercised under injected failures. Add load or soak tests only where throughput or concurrency is a real risk. |
| Untrusted input, parsers, LLM | Validate once at the boundary; property/fuzz parsers; strict schema for model output; prompt-injection suite; tool allowlist and budgets; eval gate on labelled corpus and hold-out before enabling or changing LLM behavior; keep prompts, code and diffs ephemeral. |
| PII and sensitive data | Data classification; allowlist tests for logs and metrics; retention and deletion tests; synthetic or licensed OSS fixtures only (no real client data in fixtures/evals/replay); retention and processor updates in ADRs and the trust page. |
| State machines, concurrency, idempotency | Model-based tests with fake clock and shuffled events; contract tests; property tests for invariants; formal model for concurrency/retry invariants; duplicate and replay tests. |
| Schema and data migrations | Expand–contract; migration tests against an ephemeral or local DB; backup and restore drill; documented rollback. |
| Secrets and credentials | Short-lived tokens or OIDC federation where possible; least-privilege scopes; one broker/writer boundary for privileged tokens; secret scanning on pushes and PRs; secrets kept out of logs and artifacts; versioned secrets with dual-secret overlap for webhooks and a documented rotation/recovery path. |
| Persistent data, backups and releases | Backup and restore drill with synthetic data only; documented rollback; for shipped artifacts, a staged or canary release path and withdraw/deprecate route; recovery of registry or release credentials. |
| UI and accessibility | Typed states; interaction and integration tests; automated accessibility checks plus the manual pass the project requires; verification-skill evidence. |
| Open-source repository | Fork-safe CI (least-privilege tokens, no secrets exposed to fork PRs or untrusted scripts), dependency review and update automation, secret scanning and push protection, branch protection and code-owner review, signed releases or provenance, private vulnerability reporting (`SECURITY.md`), license-compatible fixtures. Add hosted-service rows (money, PII, user-data backups, kill switches) only if the project runs a hosted service or stores user data. |
| Low-risk business logic | Typecheck, lint, integration or unit tests at seams, review, verify if present. |

## Foundation/guardrails phase and guardrails

When baseline controls are missing, add this phase before feature slices: compact for a Feature, fuller for Program or Product. It installs and proves:

- Frozen dependency install and pinned runtime.
- Required CI checks and branch protection: typecheck, lint, tests, build or package, secret scan.
- Import and architecture boundaries plus dead-code detection where the stack supports them.
- One hermetic test at the main seam or contract that runs from a clean checkout, plus the project's documented test command.
- `CONSTRAINTS.md` when the project has a written quality bar (`constraint-driven-development`) or non-automatable agent rules; keep it short and tool-first.

Add a threat model, observability baseline, eval skeleton, backup and restore drill, flags or public-repo supply-chain controls only when the project's risks call for them. The phase records its evidence and never rewrites completed slices.

- Scale to tier and risk. Quick: typecheck, lint, repro or regression test, review, verify if present. Feature, Program and Product: add the missing baseline in a foundation/guardrails phase, then only the risk-specific controls above. Target mutation and formal work at critical modules and gates, not every slice.
- Every runbook control names its file or config path, actual command or check, gate and evidence. When a risky dimension has no control, say why in one line.
- One home per fact: ADRs and specs own decisions and limits; the runbook points at paths; `CONSTRAINTS.md` holds the written quality bar (floor plus numeric thresholds and `Checked by` commands, mirrored in the control plan) or only short non-automatable rules.
- Keep tests and CI hermetic: no network, no real credentials, no production data. Use fakes for external services; use sandbox or staging only for explicit verification gates.
- Use synthetic or licensed OSS fixtures only. Put a sealed hold-out in a separate private store, keeping only its manifest or hash in the repo; keep real client prompts, code and diffs out of replay and evals.
- Prefer AST codemods for repo-wide rewrites. Add a new SaaS or subprocessor only with an ADR and trust or privacy page update. Keep build artifacts out of git.
- A gate needs evidence: check output, eval or formal report, or verify artifact. "Tests pass" or "it compiles" without the result is not evidence.

## Where the runbook carries it

`workflow-template.md` owns runbook shape and order (§9.6 is canonical for High-risk flags); this file owns control selection and risk rows.
