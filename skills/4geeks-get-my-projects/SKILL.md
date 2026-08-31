---
name: 4geeks-get-my-projects
description: "Obtiene los proyectos asignados al estudiante y su estado actual."
user-invocable: true
---

# 4Geeks - Obtener Mis Proyectos

## Variables requeridas
- TOKEN_4GEEKS
- BREATHECODE_API_URL
- COHORT_ID (opcional)

## Responsabilidad unica
- Listar tareas tipo PROJECT del estudiante.

## Endpoint
- GET /v1/assignment/user/me/task

## Query sugerida
- task_type=PROJECT
- limit=100
- cohort=${COHORT_ID} (si existe)

## Workflow
1. Construir URL base: ${BREATHECODE_API_URL}/v1/assignment/user/me/task
2. Agregar query task_type=PROJECT y limit=100.
3. Agregar cohort=${COHORT_ID} solo si la variable existe.
4. Ejecutar request con Authorization: Token ${TOKEN_4GEEKS}
5. Devolver lista resumida por proyecto: task_id, titulo, task_status, due_date.

## Salida esperada
- Lista de proyectos con estado actual: PENDING, DONE, APPROVED, REJECTED.
- Total de proyectos encontrados.
