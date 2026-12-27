# Prompt recipes

The prompts below adapt `poteto-help`'s `prompting.md` and `recipes.md` to the project's real paths, checks and language. Replace every `{...}` with real values; the finished runbook has no braces or placeholders, and paths stay exact. Match each prompt to the skill's own `SKILL.md`; these are starting shapes, not a substitute for it.

**Host syntax.** `/name` below is Claude Code shorthand. Render every skill invocation and session command into the syntax this host loads, using its skill catalog or docs and, when present, `poteto-mode`'s runtime mapping and pstack's `docs/reference.md`. Examples to verify at runtime: Claude Code `/pstack:<name>` or `/name`; Codex `$<name>` or `$pstack:<name>`; OpenCode 2 `@<skill-id>` (pstack `pstack-<name>`); Copilot CLI `/pstack:<name>`; Pi `/skill:<name>`; Muse `/<name>`. Render `/clear` and `/compact` to the host equivalent. `tdd` means ask-matt's red-green skill unless a prompt names pstack's. A skill the host cannot load is a setup prerequisite, not a command.

**Tracker references.** Follow `docs/agents/issue-tracker.md`. Local markdown uses `.scratch/<slug>/spec.md` and `.scratch/<slug>/issues/NN-slug.md`. On GitHub, GitLab or another tracker, `{spec}` and `{tickets}` in publishing recipes mean the configured tracker; issue numbers exist only after `/to-spec` and `/to-tickets` run. Later prompts use the published link or point in words to §6 "Published references" of the runbook, filled by the planning chat after publishing (for example `spec: la referencia publicada en §6`); never invent issue numbers. `architecture.md` stays an explicit path (`.scratch/<slug>/architecture.md` or agreed).

## Shared prompt shape

Write every prompt with `poteto-help/references/prompting.md`: goal, sources with exact paths, in and out of scope, checkable done condition, proof to show (command output, stored value, staging evidence, screenshot or video, before/after), what the user knows, and real constraints (paths, no scope creep, report format). Leave the how to the skill; name a skill to invoke it or override one choice. For behavior or risk changes, name the control that proves it and the real command or evidence; replace "run tests" with a verified command.

## Prompt consistency check

After drafting, check every prompt against the spec, architecture, tickets, control plan, gates and the other prompts before handoff. Fix any of these:

- **Ambiguity:** unclear goal, actor, scope, artifact path or done condition; vague phrases like "make it better" or a duration instead of a pass/fail check.
- **Incongruence:** a path, skill, command, flag, control or gate contradicts the spec, architecture, tickets or another section; a skill gets inputs its `SKILL.md` does not use.
- **Gap:** missing source path, boundary, architecture or ticket path, real command, required evidence, blocker or next step.

## Planning

### Clarify decisions once (grill)

```text
/grill-with-docs {one paragraph: project/slice goal, scope sources, deadline/constraints}. Cerrá con timebox de {N} minutos: (1) {decisiones de stack o arquitectura}; (2) confirmá o ajustá {slices/scope propuestos}, sin inventar alcance; (3) decisiones abiertas de {áreas}. Fuentes: {source docs} para alcance, {supporting docs} para detalle. Dejá GLOSSARY.md y ADRs en docs/adr/. No implementes código.
```

Omit when scope and decisions are settled. A later slice with one open decision gets a short targeted grill, not discovery. With no repo, Step 0 creates the folder first (`tiers.md`), then `/grill-with-docs` runs there; `/grill-me` is only for an idea with no working directory. With a clear PRD, skip both: Step 0 only if no repo, else straight to `/to-spec`.

### Bootstrap a repo-less start (clear PRD, no repo yet)

```text
Creá el proyecto en {project folder} desde {PRD path}: `git init`, `.gitignore` (env, dependencias, build, secretos), y corré /setup-matt-pocock-skills para tracker y docs (si no hay AGENTS.md ni CLAUDE.md, preguntame cuál crear). Si lo aprobé, agregá el puntero a {runbook path} y al PRD en {AGENTS.md o CLAUDE.md}, y creá .scratch/SPRINT.md con la plantilla de tablero de {runbook path}. Hacé el commit inicial de setup. No elijas stack ni agregues código, slices o features. Mostrame el repo y docs/agents/.
```

Keep the pointer or board phrase only when the proposal approved that file; otherwise delete it. Host-syntax rendering applies to `/setup-matt-pocock-skills`.

### Chart foggy ground (only when the route is unclear)

```text
/wayfinder {goal}. Fuentes y restricciones: {paths}. Armá el mapa de decisiones necesario para que el camino a /to-spec quede claro; no resuelvas tickets en esta sesión. Dejá cada decisión en el tracker y pará cuando el mapa esté armado.
```

Con el mapa armado, abrí una sesión nueva por cada ticket de decisión y pasale a `/wayfinder` la URL o el número del mapa que devolvió el chart; cuando no queden tickets abiertos, seguí con `/to-spec`.

### Research a fact

```text
/research {question}. {constraints/context}. Guardá los hallazgos con citas en {path} y resumí lo que cambia para {decision}.
```

### Brownfield impact (before a migration or contract change)

```text
/blast-radius {change, migration or contract you are about to make}. Qué podría romper fuera de {slice} y qué test o control lo cubre; probá con código real el hecho del que depende la seguridad del cambio. No implementes el cambio.
```

### Spec

```text
/to-spec Spec de {slice/feature} — {one-line objective}. Alcance: {must-haves}. Fuera de alcance: {explicit exclusions}. Fuentes: {PRD/spec paths}, GLOSSARY.md, docs/adr/ y la sección de controles de {runbook path}. Incluí en la spec el plan riesgo → control y seam de prueba, sin rutas ni snippets (regla de /to-spec); rutas, configs, invariantes y comandos reales van en `architecture.md`; cada ticket lleva solo su guardrail/test y comando de evidencia, sin rutas. Si un riesgo queda sin control, decilo en una línea. Usá solo fixtures sintéticos u OSS con licencia compatible; nada de datos reales de clientes. Mostrame los seams de prueba y confirmalos conmigo antes de publicar. Publicá la spec en el tracker configurado (`docs/agents/issue-tracker.md`; local: `.scratch/{slug}/spec.md`) y dejá el contexto listo para /architect y /to-tickets.
```

### Architecture

```text
/architect Diseñá la forma de {slice/feature} antes de código: {types/modules/seams/state/contracts}. Nombrá invariantes, modos de fallo y el control de cada uno (tipo, check estático, test, formal, runtime, eval). Dame dos alternativas, elegí una y explicá por qué. Guardá el sketch aprobado (tipos, firmas, módulos, seams de prueba, plan de controles e invariantes, alternativa descartada y rationale) en .scratch/{slug}/architecture.md. No implementes código.
```

### Tickets

```text
/to-tickets Partí la spec de {slice/feature} en tickets verticales, demostrables, de una sesión y con Blocked by correcto. Usá la arquitectura de .scratch/{slug}/architecture.md como contrato de diseño. Extendé cada ticket (la plantilla no trae estos campos) con su guardrail/test (y eval o formal si aplica) y comando o evidencia de done; nada de controles para después ni rutas o snippets en el ticket. Publicá los tickets en el tracker configurado (`docs/agents/issue-tracker.md`; local: `.scratch/{slug}/issues/`). Antes de publicar mostrame la lista con título, Blocked by, qué entrega y qué control lo prueba para que la apruebe.
```

## Build

### Whole slice with `/implement-spec`

```text
/implement-spec Implementá {slice/feature} completa usando:
- spec: {spec}
- arquitectura: .scratch/{slug}/architecture.md (contrato de diseño; si algo debe desviarse, reportalo antes de cambiarla)
- tickets: {tickets}

Leé también GLOSSARY.md, CONSTRAINTS.md (si existe) y docs/adr/. No agregues alcance fuera de la spec. Implementá el guardrail/test de cada ticket junto con su comportamiento. Al terminar, mostrame tickets cerrados, resultado de /code-review, resultados de los comandos reales de la slice ({CI, typecheck, lint, tests, build, controles, evals y formal que apliquen}), estado de flags y kill switches si aplica, y cómo se despliega a staging. Si algo quedó sin control, decilo.
```

### One ticket with `/poteto-mode` (high-risk slices)

```text
/poteto-mode Implementá solo el ticket {ticket}. Contexto: spec {spec}, arquitectura .scratch/{slug}/architecture.md, GLOSSARY.md, docs/adr/ y CONSTRAINTS.md (si existe). Done: criterios del ticket, su guardrail/test y evals/formal si aplica. No toques otros tickets. Si te desviás de la arquitectura, reportalo antes. Mostrame qué construiste, qué elegiste y por qué, y evidencia con los comandos reales del ticket y sus resultados.
```

Run this once per ticket in dependency order, each in a fresh chat, merging only when the ticket check is green.

### Quick recipe (no runbook)

Before editing, tag the base commit: `git tag quick-start`.

```text
/tdd {bug or behavior}. Primero escribí un test/repro que falle por la razón correcta; después el cambio mínimo para ponerlo verde. Mostrame la salida rojo→verde. Corré los comandos reales del área ({typecheck, lint, tests}) y no cambies alcance ni archivos fuera de {scope}.
```

Then `/code-review quick-start`, run the project's checks, then `verify` if the project has a verification skill.

### Code review

```text
/code-review Revisá el diff de {slice} desde {fixed point: <slug>-start tag, base branch or commit SHA}. Spec: {spec}. Mostrame el reporte de Standards y Spec sin arreglar nada; si el fixed point no resuelve o el diff está vacío, decímelo.
```

Pass a single ref as the fixed point, never a diff range such as `a...b`. Create the slice-start tag on the base commit before the slice begins; Quick uses `quick-start`.

## Verification

### Create once, when the first deployable flow exists

```text
/create-verification-skill Creá la skill de verificación para manejar la app como usuario real en {objetivo: staging o preview si el producto se despliega, o el lanzamiento local que define verify; si falta, nombrá el paso que lo crea}: {journeys}. Guardá evidencia en verification/evidence/{slug}/. Dejá verify y su mapa inicial de features en el directorio de skills de proyecto de este host (mapeo de pstack del runtime). Probala una vez de punta a punta.
```

### Update on each behavior change (per slice)

```text
Actualizá en la skill verify solo los feature files y el harness de {slice}: {new/changed journeys}. No hagas la pasada completa de mantenimiento. Después corré verify en {verification target} y mostrame la evidencia y los fallos.
```

If the verify skill does not exist yet and this is the first deployable flow, run the creation prompt above instead.

### Periodic full maintenance (not per slice)

```text
/maintain-verification-skill Pasada completa del mapa de features y la skill verify (hardening o antes de release): cubrí cada feature en vivo y mostrame el outcome (clean/changed/blocked); si hay changed, dejá un solo PR de correcciones probadas.
```

### Formal invariant

```text
/create-formal-verification-skill Modelá y verificá esta invariante: {property}. Contexto: {code paths, spec}. Explicá qué cubre, cómo se ejecuta y qué supuestos quedan fuera. Guardá el resultado donde indique la skill y referencialo desde {path}.
```

Inside a slice, run or update the project's formal skill when covered code changes. Use the prompt below only after a skipped change (merges, direct edits), suspected drift or a maintenance pass; it puts verification updates in a separate change.

```text
/maintain-formal-verification-skill Actualizá la verificación formal de {property} después de {change}. Corré la verificación y decime si un fallo es drift del modelo o un bug del código.
```

## Controls and evals

### Control-plan check (planning close)

```text
Revisá la spec {spec}, .scratch/{slug}/architecture.md y tickets {tickets}: cada riesgo tiene en la spec su control y seam; en architecture.md su archivo o config, comando real y evidencia de gate; en cada ticket su guardrail/test y comando de evidencia. Si un riesgo no aplica o queda sin control, decilo en una línea. Marcá todo control que sea promesa sin comando.
```

### Product eval gate (before enabling or changing AI/LLM behavior)

```text
Corré la suite de evals {evals path} contra el corpus etiquetado y el hold-out sellado; no uses datos de clientes. Mostrame por {clase × capacidad}: positivos/negativos, TP/FP/FN, recall, tasa de no confirmados, conteos e intervalos, costo/latencia y fallos de esquema. Compará contra {versión anterior} y el umbral pre-registrado; si no pasa o empeora, no se activa y se revierte.
```

### Agent-rule evaluation (when changing prompts, `AGENTS.md`, `CONSTRAINTS.md`, verify or review)

```text
Antes de cambiar {prompt/skill/regla}: guardá 3–5 casos representativos con su resultado esperado en {path}, corré la evaluación sobre la versión actual, aplicá el cambio y volvé a correrla. Si empeora, revertí; si mejora, dejá el registro en {path}.
```

### Close the loop on a repeated error

```text
/correct {error or correction that repeated}. Encontralo en el repo, proponé el control más fuerte que lo haga imposible o improbable (tipo, lint, test, CI, runtime assertion o eval); si ninguno aplica, una regla corta en CONSTRAINTS.md con 3–5 casos de evaluación. Mostrame el cambio de entorno concreto.
```

## Optional guides (only when installed)

Add the guide to the normal prompt; the guide shapes the work, while `control-plane.md` still selects the gates.

### CI/CD baseline with `ci-cd-and-automation`

```text
Usá ci-cd-and-automation como guía para el CI/CD de este repo: {stack and real commands}. Escribí {CI config path} con los gates que pide {runbook path} ({typecheck, lint, tests, build, secret scan}); adaptá sus ejemplos al stack y no agregues gates que el riesgo no pide. Mostrame el resultado local y el check en el PR.
```

### UI slice with `frontend-ui-engineering`

```text
Usá frontend-ui-engineering como guía para la UI de {slice}: {component, state, responsive needs}. Seguí el stack y comandos reales del repo ({commands}); cubrí accesibilidad con {check} y verificá con {verify}. No cambies alcance fuera de la spec.
```

### Launch checklist with `shipping-and-launch`

```text
Usá shipping-and-launch como guía para preparar {launch or rollout} de {product}: {flags, canary/allowlist, rollback, monitoring}. Armá el checklist en {path} con los gates y comandos reales de {runbook path}; si un gate no aplica, decilo en una línea.
```

## Adversarial review

```text
/interrogate Revisá el diff completo de {slice}: {exact range: git diff main...<branch> before merge, or git diff <slug>-start..HEAD after the flag-off merge}. Intent de la slice: {what it must do}. Fuera de alcance: {explicit}. Intentá romper: {authz, input parsing, races, idempotency, external API limits, path traversal, injection, secret leaks, billing states}. Para cada hallazgo probado, decí qué control debió atraparlo antes. Reportá solo hallazgos probados con una corrida real o un test; no apliques fixes.
```

It reports, it does not fix. Fix blockers in a fresh chat, then re-run with the updated range.

## Human-only setup

```text
/wizard Usá las decisiones de GLOSSARY.md y docs/adr/ para guiarme a dejar listas {accounts/environments/services}: {exact list}. Abrí cada URL, decime qué clic hacer y qué copiar, guardá los valores en el archivo de entorno (`ENV_FILE`, por defecto `.env`) y en los secrets de GitHub, sin mostrar secretos en el chat. Dejame un resumen de lo configurado y lo que falta.
```

## Closing a slice

```text
/retro Revisá {slice/session}: qué funcionó, qué falló y qué cambios del entorno (tipos, lint, tests, CI/evals, skills, docs, navegación, estándares) mejorarían la próxima. Devolvé al menos un cambio concreto de entorno si hubo una lección repetida, no solo observaciones.
```
