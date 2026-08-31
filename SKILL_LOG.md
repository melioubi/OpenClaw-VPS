# SKILL_LOG.md

## Datos del Proyecto
- Estudiante: Meli
- Cohorte:
- Fecha de inicio: 2026-08-30
- Repositorio: OpenClaw-VPS
- Rama de trabajo: Mi-asistente-4-geeks

## Pre-Check Inicial de Evaluación (2026-08-30)
- [ ] 1) 4 skills principales implementadas y funcionando.
  - Estado actual: implementadas, falta evidencia de prueba exitosa de punta a punta.
- [x] 2) 2 skills adicionales basadas en necesidad propia (relacionadas a 4Geeks).
  - Estado actual: implementadas (cohorte activa y proximos eventos).
- [x] 3) Cada skill mapea a una sola responsabilidad de API.
  - Estado actual: diseño separado por endpoint/accion especifica.
- [x] 4) Token guardado de forma segura y no hardcodeado en configuración de skill.
  - Estado actual: la referencia en openclaw.json usa `${TOKEN_4GEEKS}`.
- [ ] 5) Skills construidas por conversación con OpenClaw.
  - Estado actual: falta documentar evidencia conversacional en este archivo.
- [ ] 6) SKILL_LOG.md documenta prompt inicial + descripción + resultado de prueba por skill.
  - Estado actual: plantilla creada, falta completar resultados reales.
- [ ] 7) Skills funcionando con datos precisos de la API 4Geeks.
  - Estado actual: pendiente de pruebas reales y evidencia.

## Evidencia de Configuración Segura
- Variable usada para token: `TOKEN_4GEEKS`
- Ubicación de la variable: `.env` (fuera de skills)
- Referencia en configuración: `${TOKEN_4GEEKS}`
- Verificación manual:
  - [x] El token NO aparece en texto plano en archivos de skills.
  - [x] El token NO aparece hardcodeado en `openclaw.json`.
  - [x] `.env` está ignorado por git.

## Conversación de Descubrimiento (Obligatorio)
### Prompt inicial usado
> "Quiero darte la habilidad de conectarte a mi cuenta de 4Geeks usando mi token de estudiante, sin que tenga que desarrollar código de mi parte. ¿Qué debemos hacer?"

### Resumen de lo que sugirió OpenClaw
- Definir primero autenticacion segura por variable de entorno.
- Crear skills pequenas, una responsabilidad por skill.
- Probar cada skill con una consulta real y guardar evidencia.

### Información que OpenClaw pidió
- Token de 4Geeks (guardado por variable).
- URL base de la API BreatheCode.
- academy_id y cohort_id para filtros de eventos y tareas.

### Decisiones tomadas
- Estandarizar variables: TOKEN_4GEEKS, BREATHECODE_API_URL, ACADEMY_ID, COHORT_ID.
- Implementar 6 skills separadas para cumplir requerimiento minimo y extendido.
- Mantener foco de una sola accion API por skill.

### Evidencia
- Fecha/hora: 2026-08-30
- Extracto relevante de la conversación: solicitud explicita de crear base para 6 skills y checklist de cumplimiento completo.

---

## Skill 1 (Principal) - Autenticar
- Estado: [ ] Pendiente [x] En progreso [ ] Funciona
- Prompt inicial (lenguaje natural): "Verificá si mi token de 4Geeks sigue activo."
- Nombre exacto de la skill: 4geeks-authenticate
- Objetivo (una sola responsabilidad): Validar token y sesión activa.
- Endpoint principal: /v1/admissions/user/me
- Método HTTP: GET
- Input esperado: token por variable de entorno.
- Output esperado: estado de autenticacion + datos basicos del usuario.
- Prueba ejecutada (comando/prompt): curl GET a /v1/admissions/user/me con Authorization Token.
- Resultado de prueba (pegar respuesta real): prueba desde terminal contra https://breathecode.herokuapp.com/v1/admissions/user/me devolvio HTTP 401.
- Criterio de éxito: status 200 y objeto de usuario no vacio.
- Observaciones: si devuelve 401, renovar token.

## Skill 2 (Principal) - Obtener mis proyectos
- Estado: [ ] Pendiente [x] En progreso [ ] Funciona
- Prompt inicial (lenguaje natural): "Mostrame mis proyectos y su estado actual."
- Nombre exacto de la skill: 4geeks-get-my-projects
- Objetivo (una sola responsabilidad): Recuperar proyectos del estudiante con estado actual.
- Endpoint principal: /v1/assignment/user/me/task?task_type=PROJECT
- Método HTTP: GET
- Input esperado: token y opcional cohort_id.
- Output esperado: lista de proyectos con estado y fecha.
- Prueba ejecutada (comando/prompt): consulta task_type=PROJECT limit=100.
- Resultado de prueba (pegar respuesta real): pendiente de ejecutar desde OpenClaw con token valido.
- Criterio de éxito: lista de tareas tipo PROJECT parseable.
- Observaciones: usar cohort_id para mayor precision.

## Skill 3 (Principal) - Obtener trabajo pendiente
- Estado: [ ] Pendiente [x] En progreso [ ] Funciona
- Prompt inicial (lenguaje natural): "Decime exactamente que tengo pendiente hoy en 4Geeks."
- Nombre exacto de la skill: 4geeks-get-pending-work
- Objetivo (una sola responsabilidad): Listar únicamente lo pendiente.
- Endpoint principal: /v1/assignment/user/me/task?task_status=PENDING
- Método HTTP: GET
- Input esperado: token y opcional cohort_id.
- Output esperado: solo pendientes priorizados por vencimiento.
- Prueba ejecutada (comando/prompt): consulta task_status=PENDING limit=100.
- Resultado de prueba (pegar respuesta real): pendiente de ejecutar desde OpenClaw con token valido.
- Criterio de éxito: no incluye tareas no pendientes.
- Observaciones: confirmar timezone al reportar vencimientos.

## Skill 4 (Principal) - Obtener resumen de progreso
- Estado: [ ] Pendiente [x] En progreso [ ] Funciona
- Prompt inicial (lenguaje natural): "Dame un resumen de mi avance en el curso."
- Nombre exacto de la skill: 4geeks-get-progress-summary
- Objetivo (una sola responsabilidad): Mostrar avance global del curso.
- Endpoint principal: /v1/assignment/user/me/task
- Método HTTP: GET
- Input esperado: token y opcional cohort_id.
- Output esperado: porcentaje de avance + conteo por estado.
- Prueba ejecutada (comando/prompt): consulta general y agregacion por task_status.
- Resultado de prueba (pegar respuesta real): pendiente de ejecutar desde OpenClaw con token valido.
- Criterio de éxito: calculo de avance consistente con total de tareas.
- Observaciones: formula usada: (DONE+APPROVED)/TOTAL*100.

## Skill 5 (Extendida) - Obtener Cohorte Activa
- Estado: [ ] Pendiente [x] En progreso [ ] Funciona
- Necesidad detectada por el estudiante: filtrar tareas y reportes por cohorte correcta.
- Prompt inicial (lenguaje natural): "Necesito saber cual es mi cohorte activa para filtrar todo lo demas."
- Nombre exacto de la skill: 4geeks-get-active-cohort
- Objetivo (una sola responsabilidad): identificar la cohorte activa del estudiante.
- Endpoint principal: /v1/admissions/academy/cohort/me?educational_status=ACTIVE
- Método HTTP: GET
- Input esperado: token y opcional academy_id.
- Output esperado: cohort.id, cohort.slug, cohort.name activos.
- Prueba ejecutada (comando/prompt): consulta cohort/me filtrando ACTIVE.
- Resultado de prueba (pegar respuesta real): pendiente de ejecutar desde OpenClaw con token valido.
- Criterio de éxito: devuelve al menos una cohorte activa o mensaje de no disponible.
- Observaciones: reusar cohort_id en skills 2, 3 y 4.

## Skill 6 (Extendida) - Obtener Proximos Eventos
- Estado: [ ] Pendiente [x] En progreso [ ] Funciona
- Necesidad detectada por el estudiante: visibilidad de agenda academica proxima.
- Prompt inicial (lenguaje natural): "Que eventos de 4Geeks tengo proximamente?"
- Nombre exacto de la skill: 4geeks-get-upcoming-events
- Objetivo (una sola responsabilidad): listar eventos proximos de su academia.
- Endpoint principal: /v1/events/all?academy={ACADEMY_ID}&upcoming=true&limit=10
- Método HTTP: GET
- Input esperado: token, academy_id.
- Output esperado: lista de eventos ordenada por fecha.
- Prueba ejecutada (comando/prompt): consulta events/all con upcoming=true.
- Resultado de prueba (pegar respuesta real): pendiente de ejecutar desde OpenClaw con token valido.
- Criterio de éxito: devuelve eventos futuros de la academia seleccionada.
- Observaciones: si falta academy_id, primero correr skill 5.

---

## Matriz de Evaluación (Checklist Final)

- [ ] 1) Al menos 4 skills principales implementadas y funcionando (autenticar, proyectos, pendiente, progreso).
- [ ] 2) Al menos 2 skills adicionales definidas por necesidad propia.
- [ ] 3) Cada skill mapea a 1 acción de API (o conjunto muy relacionado), sin ser demasiado amplia.
- [ ] 4) Token almacenado de forma segura y no hardcodeado en skills ni repositorio.
- [ ] 5) Skills construidas mediante conversación con OpenClaw.
- [ ] 6) Este `SKILL_LOG.md` incluye prompt inicial, descripción y resultado de prueba para cada skill.
- [ ] 7) Las skills responden datos precisos de la API de 4Geeks.

## Verificación de Cumplimiento (Para completar al final)
- Fecha de verificación:
- Verificado por:
- Resultado global: [ ] Cumple [ ] No cumple
- Riesgos detectados:
- Próximas acciones:

## Nota de Calidad
Este documento es parte central de la evaluación. No alcanza con listar skills: debes demostrar trazabilidad completa entre necesidad -> conversación -> implementación -> prueba -> resultado.
