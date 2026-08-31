---
name: 4geeks-get-progress-summary
description: "Genera un resumen de progreso del curso basado en estados de tareas."
user-invocable: true
---

# 4Geeks - Resumen de Progreso

## Variables requeridas
- TOKEN_4GEEKS
- BREATHECODE_API_URL
- COHORT_ID (opcional)

## Responsabilidad unica
- Resumir progreso del estudiante en base a sus tareas.

## Endpoint
- GET /v1/assignment/user/me/task

## Workflow
1. Consultar ${BREATHECODE_API_URL}/v1/assignment/user/me/task con limit=200.
2. Filtrar por cohort=${COHORT_ID} solo si la variable existe.
3. Contar tareas por estado: PENDING, DONE, APPROVED, REJECTED.
4. Calcular porcentaje de avance con formula:
   avance = (DONE + APPROVED) / total * 100
5. Devolver resumen numerico + lectura corta en lenguaje natural.

## Salida esperada
- Total de tareas.
- Conteo por estado.
- Porcentaje de avance.
- Recomendacion de foco inmediato.
