---
name: consejo
description: Ejecuta una tarea de programación o análisis complejo y la somete a un consejo de revisión multi-rol iterativo. Define dinámicamente qué roles aplican al caso, asigna el modelo de Claude más adecuado a cada rol (Opus/Sonnet/Haiku) vía subagentes, y cada rol puede aplicar directamente sus propios cambios sobre el entregable. Repite rondas hasta que todos los roles den el visto bueno. Solo se activa cuando el usuario lo invoca explícitamente con /consejo — no se dispara automáticamente.
disable-model-invocation: true
argument-hint: [descripción de la tarea a hacer y revisar]
---

# Consejo

`/consejo` hace dos cosas en un solo flujo: ejecuta la tarea pedida y la somete a un consejo de roles especializados que la revisan y corrigen en rondas sucesivas hasta que todos dan el visto bueno.

Este skill solo corre cuando el usuario escribe `/consejo`. Nunca se auto-invoca.

## Paso 0 — Entender el objetivo

Antes de arrancar, dejá explícito — para vos y para el reporte final — cuál es el objetivo concreto de `$ARGUMENTS` y qué criterios de éxito aplican. Si no están dados, inferilos y anotalos como supuestos.

## Paso 1 — Ejecutar la tarea

Hacé el trabajo vos mismo con tus herramientas normales: implementá, analizá, o lo que pida la tarea. Esto es parte integral de `/consejo`, no un paso previo aparte. Si `$ARGUMENTS` ya apunta a algo hecho (ej. "revisá los últimos cambios"), tomá eso como punto de partida en lugar de rehacerlo.

## Paso 2 — Definir los roles para este caso

No hay una lista fija de roles. Para esta tarea puntual, elegí las perspectivas que realmente aporten valor: corrección funcional, arquitectura/diseño, seguridad, rendimiento, mantenibilidad/legibilidad, cobertura de tests, impacto en datos, UX/accesibilidad (si aplica), consistencia con el resto del código, etc.

Descartá roles que no aporten nada en este caso — 2 a 5 roles bien elegidos rinden más que muchos genéricos aplicados por rutina.

## Paso 3 — Asignar modelo por rol

Tenés el tool Task y los subagentes `reviewer-opus`, `reviewer-sonnet`, `reviewer-haiku`. Para cada rol, asigná:

- **Opus**: roles que requieren juicio profundo o ambiguo — arquitectura, seguridad, lógica de negocio compleja, trade-offs no obvios.
- **Sonnet**: revisión general rigurosa — calidad de código, diseño de tests, metodología de análisis.
- **Haiku**: verificaciones más rápidas y mecánicas — estilo, convenciones, checklist, completitud.

Ante la duda entre dos niveles, elegí el más alto. Si el tool Task o los subagentes no están disponibles en esta sesión, hacé vos mismo lo que sigue, un rol a la vez, y aclaralo en el informe final ("modo sin subagentes: todos los roles fueron revisados por el mismo modelo").

## Paso 4 — Fase de revisión (paralelo, solo lectura)

Lanzá todos los roles de la ronda en paralelo con el tool Task en **MODO: REVISIÓN**, usando el subagente que corresponda. En el mensaje de delegación a cada uno incluí siempre:

1. `MODO: REVISIÓN`
2. El rol específico y su lente (ej: "Actuás como revisor de seguridad. Buscá vulnerabilidades de inyección, manejo de secretos, y validación de inputs.").
3. Los criterios de aprobación de ese rol.
4. El objetivo general y sus criterios de éxito (del Paso 0).
5. El entregable actual completo, o las rutas exactas a los archivos relevantes.

Cada revisor devuelve:

```
VEREDICTO: APROBADO | CAMBIOS_SOLICITADOS
ROL: <nombre del rol>
OBSERVACIONES:
- <observación con archivo/sección y cambio propuesto>
```

## Paso 5 — Fase de aplicación (secuencial, con permiso de escritura)

Para cada rol que devolvió `CAMBIOS_SOLICITADOS`, invocalo de nuevo — **uno por vez, no en paralelo** — en **MODO: APLICACIÓN**, pasándole:

1. `MODO: APLICACIÓN`
2. Sus propias observaciones de la fase anterior.
3. El entregable en su estado actual (incluyendo lo que ya hayan modificado los roles anteriores en esta misma fase).

Cada rol aplica exactamente lo que él mismo señaló — nada más — y confirma qué modificó. Vas uno por uno para que no se pisen ediciones sobre los mismos archivos. Si el fix de un rol entra en conflicto con lo que ya aplicó otro, decidilo vos con tu criterio (podés pedirle al rol que ajuste su fix dado lo que ya cambió) y dejalo anotado en el informe.

## Paso 6 — Iterar

Repetí el Paso 4 (fase de revisión) con el entregable actualizado, incluyendo de nuevo a TODOS los roles — un cambio para un rol puede afectar la evaluación de otro.

No hay tope de rondas: seguí hasta que todos aprueben. Excepción práctica: si el mismo rol repite la misma objeción sin resolverse durante 2 rondas seguidas, no sigas iterando en loop — parate y planteáselo al usuario en el informe.

## Paso 7 — Entrega final

Cuando todos los roles aprueban, entregá dos cosas:

1. **El entregable final** (el código final, o el análisis final).
2. **Un informe completo**: objetivo y criterios de éxito, roles convocados y qué modelo se le asignó a cada uno, por cada ronda qué objeciones hubo y qué rol aplicó qué cambio, y el veredicto final de cada rol.
