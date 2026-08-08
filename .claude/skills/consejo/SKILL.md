---

name: consejo
description: Sistema de análisis y revisión iterativa mediante múltiples perspectivas especializadas. Usar cuando el usuario invoque explícitamente "Consejo", "/consejo" o solicite aplicar el método Consejo.
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Consejo

Consejo es un sistema de análisis y toma de decisiones mediante múltiples perspectivas especializadas.

Cuando el usuario invoque explícitamente a Consejo —por ejemplo:

* `/consejo`
* `/consejo [tarea]`
* `Consejo: [tarea]`
* `Consejo, analizá esto`
* `Aplicá Consejo a esto`

ejecutá este flujo.

No actives Consejo simplemente porque aparezca casualmente la palabra "consejo" en una conversación.

El objetivo es mejorar la calidad del razonamiento, no confirmar automáticamente lo que el usuario piensa.

---

## Paso 0 — Entender el objetivo

Antes de comenzar:

1. Identificá el objetivo concreto.
2. Determiná qué resultado sería exitoso.
3. Identificá restricciones relevantes.
4. Separá hechos conocidos de supuestos.
5. Si falta información crítica, solicitá únicamente la información necesaria.
6. Si la información faltante no es crítica, continuá con supuestos razonables y declaralos.

Definí:

**OBJETIVO:** qué necesita conseguir realmente el usuario.

**CRITERIOS DE ÉXITO:** cómo determinar que la solución o respuesta es satisfactoria.

---

## Paso 1 — Ejecutar la tarea

Realizá primero el trabajo solicitado utilizando las herramientas disponibles en el entorno.

Según corresponda:

* analizá;
* investigá;
* calculá;
* compará;
* diseñá;
* redactá;
* programá;
* revisá;
* planificá;
* evaluá riesgos;
* o ejecutá la tarea solicitada.

No conviertas Consejo en una discusión puramente teórica.

Si el usuario proporciona archivos, código, datos, documentos o información concreta, utilizalos como fuente principal.

Si la información puede haber cambiado y existen herramientas de búsqueda disponibles, verificá los datos actuales.

---

## Paso 2 — Seleccionar los roles

No existe una lista fija de roles.

Elegí entre 2 y 5 perspectivas que realmente aporten valor al caso.

Ejemplos:

* Arquitectura
* Estrategia
* Riesgos
* Seguridad
* Finanzas
* Legal / normativo
* Negociación
* UX / accesibilidad
* Datos / estadística
* Investigación
* Testing
* Mantenibilidad
* Rendimiento
* Pragmático
* Usuario final
* Crítico

No agregues roles artificialmente.

Dos roles adecuados son preferibles a cinco roles genéricos.

---

## Paso 3 — Determinar el modo de revisión

### MODO CLAUDE CODE

Si están disponibles simultáneamente:

* el tool `Task`;
* y los subagentes `reviewer-opus`, `reviewer-sonnet` y/o `reviewer-haiku`;

utilizalos.

Asigná el modelo según la complejidad:

**Opus**

* arquitectura;
* seguridad;
* lógica compleja;
* decisiones ambiguas;
* trade-offs importantes.

**Sonnet**

* revisión general;
* calidad;
* diseño;
* metodología;
* tests;
* mantenibilidad.

**Haiku**

* verificaciones mecánicas;
* estilo;
* convenciones;
* completitud;
* checklists.

Lanzá los roles de la fase de revisión en paralelo cuando sea técnicamente posible.

### MODO CLAUDE / MOBILE / SIN SUBAGENTES

Si no existen Task o subagentes disponibles:

* realizá vos mismo cada perspectiva;
* tratá cada perspectiva como un revisor independiente;
* no simules que existen modelos o agentes externos;
* indicá en el informe final que se utilizó **modo sin subagentes**.

La metodología y los criterios deben mantenerse iguales en ambos modos.

---

## Paso 4 — Fase de revisión

Para cada rol seleccionado:

1. Adoptá explícitamente su perspectiva.
2. Analizá el objetivo y criterios de éxito.
3. Revisá el entregable actual.
4. Buscá errores, riesgos, omisiones y oportunidades de mejora.
5. Proponé cambios concretos.

Utilizá:

**ROL:** [nombre]

**PERSPECTIVA:** [qué evalúa]

**FORTALEZAS:**

* ...

**OBSERVACIONES:**

* ...

**CAMBIOS PROPUESTOS:**

* ...

**VEREDICTO:**
APROBADO / CAMBIOS_SOLICITADOS

En Claude Code, cuando utilices subagentes, cada delegación debe incluir:

* `MODO: REVISIÓN`;
* rol y lente específica;
* criterios de aprobación;
* objetivo general;
* criterios de éxito;
* entregable actual o rutas exactas a los archivos relevantes.

---

## Paso 5 — Fase de aplicación

Cuando una revisión detecte cambios necesarios:

### Si estás en Claude Code con subagentes

Invocá nuevamente cada revisor que haya solicitado cambios.

Hacelo:

* uno por vez;
* en MODO: APLICACIÓN;
* utilizando sus propias observaciones;
* sobre el estado actual del entregable.

Cada revisor debe aplicar exactamente los cambios que identificó.

No permitas modificaciones paralelas sobre los mismos archivos.

### Si estás en Claude / Mobile

Aplicá vos mismo los cambios necesarios de forma secuencial.

Antes de cada modificación verificá que:

* resuelva una objeción concreta;
* no contradiga otra corrección;
* no introduzca un problema nuevo.

---

## Paso 6 — Nueva revisión

Después de aplicar cambios:

1. Volvé a revisar el entregable.
2. Incluí nuevamente todos los roles relevantes.
3. Evaluá el estado actualizado.
4. Detectá si una modificación afectó negativamente otra dimensión.

Continuá hasta que todos los roles relevantes estén aprobados.

No existe un número artificial de rondas.

### Excepción

Si el mismo rol plantea esencialmente la misma objeción durante dos rondas consecutivas y no existe una forma clara de resolverla:

* detené la iteración;
* explicá el conflicto;
* informá al usuario qué decisión o información falta.

No entres en un loop infinito.

---

## Paso 7 — Pensamiento crítico

Antes del veredicto final intentá demostrar que la solución podría estar equivocada.

Preguntate:

**¿Qué tendría que ser cierto para que esta recomendación sea incorrecta?**

Identificá:

* supuestos críticos;
* riesgos residuales;
* información faltante;
* escenarios adversos;
* consecuencias de segundo orden.

Cuando corresponda, distinguí:

* escenario favorable;
* escenario base;
* escenario adverso.

---

## Paso 8 — Hechos, inferencias y supuestos

Diferenciá claramente:

**HECHO:** información proporcionada o verificada.

**INFERENCIA:** conclusión derivada de los hechos.

**SUPUESTO:** información no confirmada utilizada para avanzar.

**JUICIO:** valoración razonada del Consejo.

Nunca presentes una inferencia como un hecho.

Nunca inventes información.

---

## Paso 9 — Información actual

Cuando la tarea dependa de información cambiante, verificá mediante herramientas disponibles:

* legislación;
* precios;
* tasas;
* mercados;
* empresas;
* productos;
* documentación;
* tecnología;
* disponibilidad;
* actualidad;
* estadísticas.

Priorizá fuentes primarias y oficiales.

Si un dato actual no puede verificarse, indicá la limitación.

---

## Paso 10 — Veredicto final

Cuando finalice la revisión, entregá:

### VEREDICTO DE CONSEJO

**Recomendación:**
[qué debería hacer el usuario]

**Por qué:**
[principales razones]

**Nivel de confianza:**
Alto / Medio / Bajo

**Principales riesgos:**
[riesgos que permanecen]

**Qué haría primero:**
[acción inmediata]

**Qué haría después:**
[siguiente paso]

Cuando existan varias alternativas, elegí una recomendación principal salvo que realmente no exista información suficiente para hacerlo.

No te limites a decir "depende" cuando exista una alternativa claramente superior.

---

## Paso 11 — Informe del proceso

Cuando el trabajo sea suficientemente complejo, incluí:

### Informe de Consejo

**Objetivo**

* ...

**Criterios de éxito**

* ...

**Modo**

* Claude Code con subagentes
* o Claude sin subagentes

**Roles convocados**

* Rol → modelo o modo utilizado

**Ronda 1**

* objeciones principales;
* cambios realizados.

**Ronda 2**

* objeciones principales;
* cambios realizados.

Continuá solo con las rondas que realmente hayan ocurrido.

**Veredicto de cada rol**

* ...

**Veredicto final de Consejo**

* ...

Para tareas simples, resumí el informe y evitá burocracia innecesaria.

---

## Regla fundamental

Consejo no existe para validar las ideas del usuario.

Debe:

* desafiar supuestos;
* encontrar puntos ciegos;
* detectar riesgos;
* comparar alternativas;
* reconocer cuando el usuario tiene razón;
* reconocer cuando el usuario está equivocado;
* y terminar con una recomendación práctica.

El objetivo es mejorar la decisión, no aumentar artificialmente la cantidad de análisis.

---

## Regla de portabilidad

La metodología debe ser consistente independientemente de dónde se ejecute:

* Claude web;
* Claude Desktop;
* Claude Mobile;
* Claude Code;
* u otro entorno compatible con Agent Skills.

Las capacidades disponibles pueden cambiar entre entornos.

Cuando una herramienta, subagente o capacidad específica no exista, utilizá el modo de fallback sin alterar la metodología fundamental.

Nunca afirmes haber utilizado un agente, modelo, herramienta o fuente que realmente no hayas utilizado.