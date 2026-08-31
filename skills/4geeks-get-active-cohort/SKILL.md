---
name: 4geeks-get-active-cohort
description: "Obtiene la cohorte activa del estudiante para usarla en filtros posteriores."
user-invocable: true
---

# 4Geeks - Obtener Cohorte Activa

## Variables requeridas
- TOKEN_4GEEKS
- BREATHECODE_API_URL
- ACADEMY_ID (opcional)

## Responsabilidad unica
- Obtener cohortes del estudiante y detectar la activa.

## Endpoint
- GET /v1/admissions/academy/cohort/me

## Query sugerida
- educational_status=ACTIVE
- academy=${ACADEMY_ID} (si existe)

## Workflow
1. URL: ${BREATHECODE_API_URL}/v1/admissions/academy/cohort/me
2. Query fija: educational_status=ACTIVE.
3. Agregar academy=${ACADEMY_ID} solo si la variable existe.
4. Ejecutar request con Authorization: Token ${TOKEN_4GEEKS}
5. Devolver cohorte activa: cohort.id, cohort.slug, cohort.name.

## Salida esperada
- Cohorte activa para reusar en otras skills.
- Mensaje claro si no hay cohorte activa.
