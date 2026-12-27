# Prompt recipes

Patterns for the exact prompts written into a runbook. Replace every `{...}` with the project's real values; the finished runbook must contain no braces or placeholders. Keep paths exact. Match the prompt to the skill's own `SKILL.md`; these are starting shapes, not a substitute for reading that skill.

## Shared prompt shape

Each prompt states, at minimum: goal/intent, sources with paths, scope in/out, the done check, and constraints (paths, no scope creep, what to report). When the step changes behavior or adds risk, it also names the control that proves it (type/static check/test/formal invariant/runtime guard/eval) and the project's actual command or evidence that shows it; replace generic phrases like "run tests" with verified commands, not just `{...}` values. Skills that own an internal process (grilling, tickets, reviews) get the goal and inputs, not a scripted internal procedure.

## Planning

### Clarify decisions once (grill)

```text
/grill-with-docs {one paragraph: project/slice goal, scope sources, deadline/constraints}. Cerrá con timebox de {N} minutos: (1) {stack or architecture decisions to settle}; (2) confirmá o ajustá {the proposed slices / scope}, sin inventar alcance desde cero; (3) decisiones abiertas de {areas}. Usá {source docs} como fuentes de alcance y {supporting docs} para {detail}. Dejá GLOSSARY.md y ADRs en docs/adr/. No implementes código.
```

Omit when decisions and scope are already settled. For a later slice with one open decision, use a short targeted grill, not a whole discovery round. With no repo yet, use the stateless version instead: `/grill-me {same goal, sources and timebox}; writes no files`. With a clear attached or named PRD, skip both and go to Step 0 bootstrap.

### Bootstrap a repo-less start (clear PRD, no repo yet)

```text
Creá el proyecto en {project folder} a partir de {PRD path}: `git init`, `.gitignore` para env files, dependencias, build y secretos, `AGENTS.md` apuntando a {runbook path} y al PRD, tracker en `.scratch/SPRINT.md` y stack {stack, or the step that chooses it}. No implementes features todavía; mostrame el estado del repo y el resultado de {install/typecheck/lint/test/secret scan commands once the stack exists}.
```

### Chart foggy ground (only when the route is unclear)

```text
/wayfinder {goal}. Fuentes y restricciones: {paths}. Chart the decision map needed to make the route to a spec clear; resolve the decisions that block /to-spec first. Dejá cada decisión en el tracker y pará cuando el camino quede claro para pasar a /to-spec.
```

### Research a fact

```text
/research {question}. {constraints/context}. Guardá los hallazgos con citas en {path} y resumí lo que cambia para {decision}.
```

### Spec

```text
/to-spec Spec de {slice/feature} — {one-line objective}. Alcance: {must-haves}. Fuera de alcance: {explicit exclusions}. Fuentes: {PRD/spec paths}, GLOSSARY.md, docs/adr/ y la sección de controles de {runbook path}. Incluí el plan de controles de la slice: para cada riesgo, el control elegido con archivo o config, el comando real del repo y la evidencia del gate; si un riesgo queda sin control, decilo en una línea. Usá solo fixtures sintéticos u OSS con licencia compatible; nada de datos reales de clientes. Mostrame los seams de prueba y confirmalos conmigo antes de publicar. Publicá en .scratch/{slug}/spec.md y dejá el contexto listo para /architect y /to-tickets.
```

### Architecture

```text
/architect Diseñá la forma de {slice/feature} antes de escribir código: {types/modules/seams/state/contracts that matter}. Nombrá los invariantes, los modos de fallo y qué control cubre cada uno (tipo, check estático, test, formal, runtime, eval). Dame dos alternativas, elegí una y explicá el porqué. Guardá el sketch aprobado (tipos, firmas, módulos, seams de prueba, plan de controles e invariantes, alternativa descartada y rationale) en .scratch/{slug}/architecture.md. No implementes código.
```

### Tickets

```text
/to-tickets Partí la spec de {slice/feature} en tickets verticales, cada uno demostrable y de una sola sesión, con Blocked by correcto. Usá la arquitectura de .scratch/{slug}/architecture.md como contrato de diseño y referenciá esa ruta como contexto en cada ticket. Cada ticket incluye su guardrail/test (y eval o formal si aplica) y el comando o evidencia de done; nada de controles para después. Publicá en .scratch/{slug}/issues/. Antes de publicar mostrame la lista con título, Blocked by, qué entrega y qué control lo prueba para que la apruebe.
```

## Build

### Whole slice with `/implement-spec`

```text
/implement-spec Implementá {slice/feature} completa usando:
- spec: .scratch/{slug}/spec.md
- arquitectura: .scratch/{slug}/architecture.md (contrato de diseño; si algo debe desviarse, reportalo antes de cambiarla)
- tickets: .scratch/{slug}/issues/

Leé también GLOSSARY.md, CONSTRAINTS.md (si existe) y docs/adr/. No agregues alcance fuera de la spec. Implementá el guardrail/test de cada ticket junto con su comportamiento. Al terminar, mostrame tickets cerrados, resultado de /code-review, y los resultados de los comandos reales de la slice ({comandos reales: CI, typecheck, lint, tests, build y los controles, evals o modelos formales que apliquen}), más el estado de flags y kill switches si aplica, y cómo se despliega a staging. Si algo quedó sin control, decilo explícitamente.
```

### One ticket with `/poteto-mode` (high-risk slices)

```text
/poteto-mode Implementá solo el ticket .scratch/{slug}/issues/{NN}-{slug}.md. Contexto: spec .scratch/{slug}/spec.md, arquitectura .scratch/{slug}/architecture.md, GLOSSARY.md, docs/adr/ y CONSTRAINTS.md (si existe). Check de done: los criterios del ticket, su guardrail/test, y evals/formal si el ticket los pide. No toques otros tickets. Si necesitás desviarte de la arquitectura, reportalo antes de cambiarla. Mostrame qué construiste, qué elegiste y por qué, y la evidencia de verificación con los comandos reales del ticket y sus resultados.
```

Run this once per ticket in dependency order, each in a fresh chat, merging only when the ticket check is green.

### Quick recipe (no runbook)

```text
/tdd {bug or behavior}. Primero escribí un test/repro que falle por la razón correcta; después el cambio mínimo para ponerlo verde. Mostrame la salida rojo→verde. Corré los comandos reales del área ({typecheck, lint, tests}) y no cambies alcance ni archivos fuera de {scope}.
```

Then `/code-review` on the diff, run the project's checks, then `verify` if the project has a verification skill.

## Verification

### Create once, when the first deployable flow exists

```text
/create-verification-skill Creá la skill de verificación del proyecto para manejar la app como usuario real en {staging URL/environment}: {journeys to cover}. Guardá la evidencia en verification/evidence/. Dejá el mapa inicial de features en .claude/skills/verify/features/. Probá la skill una vez de punta a punta.
```

### Update and run on each behavior change

```text
/maintain-verification-skill Actualizá la skill verify y su mapa de features para {slice}: {new/changed journeys}. Después corré verify contra staging y mostrame la evidencia y los fallos.
```

### Formal invariant

```text
/create-formal-verification-skill Modelá y verificá esta invariante: {property}. Contexto: {code paths, spec}. Explicá qué cubre, cómo se ejecuta y qué supuestos quedan fuera. Guardá el resultado donde la skill indique y referencialo desde {path}.
```

```text
/maintain-formal-verification-skill Actualizá la verificación formal de {property} después de {change}. Corré la verificación y decime si un fallo es drift del modelo o un bug del código.
```

## Controls and evals

### Control-plan check (planning close)

```text
Revisá .scratch/{slug}/spec.md y .scratch/{slug}/architecture.md: para cada riesgo de la slice hay un control nombrado con archivo o config, comando y evidencia de gate, o una línea que dice por qué no aplica. Marcá cualquier control que sea solo una promesa sin comando.
```

### Product eval gate (before enabling or changing AI/LLM behavior)

```text
Corré la suite de evals {evals path} contra el corpus etiquetado y el hold-out sellado; no uses datos de clientes. Mostrame por {clase × capacidad}: positivos/negativos, TP/FP/FN, recall, tasa de no confirmados, conteos e intervalos, costo/latencia y fallos de esquema. Compará contra {versión anterior} y el umbral pre-registrado; si no pasa o empeora, no se activa y se revierte el cambio.
```

### Agent-rule evaluation (when changing prompts, `AGENTS.md`, `CONSTRAINTS.md`, verify or review)

```text
Antes de cambiar {prompt/skill/regla}: guardá 3–5 casos representativos con su resultado esperado en {path}, corré la evaluación sobre la versión actual, aplicá el cambio y volvé a correrla. Si el resultado empeora, revertí el cambio; si mejora, dejá el registro en {path}.
```

### Close the loop on a repeated error

```text
/correct {error or correction that repeated}. Encontralo en el repo, proponé el control más fuerte que lo haga imposible o improbable (tipo, lint, test, CI, runtime assertion o eval), y si ninguno aplica, una regla corta en CONSTRAINTS.md con 3–5 casos de evaluación. Mostrame el cambio de entorno concreto.
```

## Optional guides (only when installed)

Add the guide to the normal prompt; the guide shapes the work, while `control-plane.md` still selects the gates.

### CI/CD baseline with `ci-cd-and-automation`

```text
Usá ci-cd-and-automation como guía para el CI/CD de este repo: {stack and real commands}. Escribí {CI config path} con los gates que pide {runbook path} ({typecheck, lint, tests, build, secret scan}); adaptá sus ejemplos al stack real y no agregues gates que el riesgo no pide. Mostrame el resultado local y el check en el PR.
```

### UI slice with `frontend-ui-engineering`

```text
Usá frontend-ui-engineering como guía para la UI de {slice}: {component, state and responsive needs}. Seguí el stack y los comandos reales del repo ({commands}); cubrí accesibilidad con {check} y verificá con {verify}. No cambies alcance fuera de la spec.
```

### Launch checklist with `shipping-and-launch`

```text
Usá shipping-and-launch como guía para preparar {launch or rollout} de {product}: {flags, canary/allowlist, rollback, monitoring}. Armá el checklist en {path} usando los gates y comandos reales de {runbook path}; si un gate no aplica, decilo en una línea.
```

## Adversarial review

```text
/interrogate Revisá el diff completo de {slice}: {exact range, e.g. git diff <tag>-start..HEAD or git diff main...<branch>}. Intent de la slice: {what it must do}. Fuera de alcance: {explicit}. Intentá romper: {attack surfaces: authz, input parsing, races, idempotency, external API limits, path traversal, injection, secret leaks, billing states}. Para cada hallazgo probado, decí también qué control debió haberlo atrapado antes. Solo reportá hallazgos que se prueben con una corrida real o un test; no apliques fixes.
```

It reports, it does not fix. Fix blockers in a fresh chat, then re-run with the updated range.

## Human-only setup

```text
/wizard Usá las decisiones de GLOSSARY.md y docs/adr/ para guiarme a dejar listas {accounts/environments/services}: {exact list}. Abrí cada URL, decime qué clic hacer y qué copiar, guardá los valores en .env.local y en los secrets de GitHub, y no muestres secretos en el chat. Dejame un resumen de qué quedó configurado y qué falta.
```

## Closing a slice

```text
/retro Revisá {slice/session}: qué funcionó, qué falló y qué cambios del entorno (tipos, lint, tests, CI/evals, skills, docs, navegación, estándares) harían mejor la próxima. Devolvé al menos un cambio concreto de entorno si hubo una lección repetida, no solo observaciones.
```
