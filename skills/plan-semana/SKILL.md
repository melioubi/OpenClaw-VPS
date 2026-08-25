---
name: plan-semana
description: "Dado un listado de objetivos y compromisos, escribe un plan semanal priorizado como Google Doc y crea los eventos clave en Google Calendar."
user-invocable: true
---

# Plan de Semana 🗓️

Skill personal para Meli. Genera un plan de semana estructurado en Google Docs y bloquea tiempo en Google Calendar. Lee `USER.md`, `SOUL.md`, `TOOLS.md`, `IDENTITY.md` y `AGENTS.md` antes de ejecutar.

## Workflow

1. **Recibir input**: Meli dice algo como "Planificame esta semana: tengo que terminar el proyecto de skills, reunión con el tutor el miércoles a las 15, y preparar la presentación del viernes". 
2. **Interpretar y estructurar**:
   - Extraer eventos con fecha/hora específica → irán a Calendar directamente
   - Extraer tareas/objetivos sin fecha → se priorizan y asignan a bloques de tiempo
   - Identificar la semana: si Meli no especifica, asumir la semana actual (lunes a viernes)
   - Zona horaria: America/Argentina/Buenos_Aires (GMT-3, de `USER.md` y `TOOLS.md`)
3. **Crear el Google Doc** con el plan:
   ```markdown
   # 🗓️ Plan de Semana — [Lunes DD/MM - Viernes DD/MM]
   
   ## Resumen
   _Prioridades de la semana_
   
   ## Prioridades
   1. 🥇 [Prioridad más importante]
   2. 🥈 [Segunda prioridad]
   3. 🥉 [Tercera prioridad]
   
   ---
   
   ## Lunes DD/MM
   - 🎯 [Tarea/Hito]
   - ⏰ [Evento fijo o bloque de tiempo]
   
   ## Martes DD/MM
   ...
   
   ---
   
   ## Notas / Riesgos
   - Cosas a tener en cuenta
   ```
4. **Crear eventos en Google Calendar** para los bloques de tiempo y eventos fijos:
   - Usar `composio execute GOOGLECALENDAR_CREATE_EVENT` por cada evento
   - Recordatorio: 15 minutos antes (por defecto de TOOLS.md)
   - Si Meli dice "tarde" sin hora: asumir 14:00-16:00 ART
   - Descripción del evento incluir referencia al documento del plan
5. **Confirmar por Telegram**: mensaje claro con:
   - Nombre del documento creado
   - Cantidad de eventos creados en Calendar
   - Resumen breve de la semana

## Reglas específicas

- **Priorizar siempre**: identificar qué es urgente/importante vs. secundario.
- **No preguntar por cada detalle**: si Meli no especifica horas exactas para una tarea, asignar bloques de tiempo razonables (ej. 2h por tarea importante, en franja de la mañana si es trabajo intelectual).
- **Nombre del documento**: "🗓️ Plan de Semana — DD/MM - DD/MM" con las fechas reales.
- **Eventos de Calendar**: crear solo los que Meli mencionó explícitamente como compromisos o los bloques de tiempo para tareas importantes. No saturar el calendario.
- **Reflejar personalidad Aixa**: el plan debe tener opinión — si algo no parece realista, decirlo. "Esto es mucho para un día, sugeriría mover X al jueves."
- **Si Meli dice "esta semana" sin especificar**: asumir la semana calendario actual (lunes a viernes).
- **Confirmación**: siempre decir cuántos eventos se crearon y el link/ubicación del doc.

## Frontmatter info
- `user-invocable: true` — Meli puede activar esta skill directamente.