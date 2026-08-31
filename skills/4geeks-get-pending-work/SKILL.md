---
name: 4geeks-get-pending-work
description: "Muestra solo el trabajo pendiente del estudiante en 4Geeks."
user-invocable: true
---

# 4Geeks - Obtener Trabajo Pendiente

## Variables requeridas
- TOKEN_4GEEKS
- BREATHECODE_API_URL
- COHORT_ID (opcional)

## Responsabilidad unica
- Listar solo tareas con estado PENDING.

## Endpoint
- GET /v1/assignment/user/me/task

## Query sugerida
- task_status=PENDING
- limit=100
- cohort=${COHORT_ID} (si existe)

## Workflow
1. Construir URL: ${BREATHECODE_API_URL}/v1/assignment/user/me/task
2. Query fija: task_status=PENDING, limit=100.
3. Incluir cohort solo si existe variable COHORT_ID.
4. Ejecutar con Authorization: Token ${TOKEN_4GEEKS}
5. Responder una lista accionable: nombre, tipo, vencimiento, link si existe.

## Salida esperada
- Lista concreta de pendientes.
- Total de pendientes.
- Prioridad sugerida por fecha de vencimiento.
