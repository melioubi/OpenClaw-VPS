---
name: 4geeks-get-upcoming-events
description: "Lista proximos eventos academicos de 4Geeks para la academia del estudiante."
user-invocable: true
---

# 4Geeks - Obtener Proximos Eventos

## Variables requeridas
- TOKEN_4GEEKS
- BREATHECODE_API_URL
- ACADEMY_ID

## Responsabilidad unica
- Listar eventos proximos de la academia.

## Endpoint
- GET /v1/events/all

## Query sugerida
- academy=${ACADEMY_ID}
- upcoming=true
- limit=10

## Workflow
1. URL: ${BREATHECODE_API_URL}/v1/events/all
2. Query: academy, upcoming=true, limit=10.
3. Ejecutar request con Authorization: Token ${TOKEN_4GEEKS}
4. Ordenar por fecha ascendente.
5. Devolver: titulo, fecha, modalidad, enlace si existe.

## Salida esperada
- Agenda corta de proximos eventos.
- Advertencia si ACADEMY_ID no esta configurado.
