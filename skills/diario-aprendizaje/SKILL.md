---
name: diario-aprendizaje
description: "Toma notas informales sobre lo que Meli aprendió hoy y agrega una entrada estructurada al Google Doc '📓 Diario de Aprendizaje — Meli'. Si el doc no existe, lo crea."
user-invocable: true
---

# Diario de Aprendizaje 📓

Skill personal para Meli. Lee `USER.md`, `SOUL.md`, `TOOLS.md`, `IDENTITY.md` y `AGENTS.md` antes de ejecutar — todo el contexto de configuración está ahí.

## Workflow

1. **Recibir input**: Meli dice algo como "Hoy aprendí X, Y y Z" o "Anotá que aprendí tal cosa". Interpretar los puntos clave.
2. **Buscar o crear el documento** en Google Drive usando Composio:
   - Primero buscar: `composio execute GOOGLEDRIVE_FIND_FILE -d '{"q": "name contains '📓 Diario de Aprendizaje — Meli'"}'`
   - Si existe: capturar `file_id` y `parents`
   - Si no existe: crear con `composio execute GOOGLEDOCS_CREATE_DOCUMENT_MARKDOWN -d '{"title": "📓 Diario de Aprendizaje — Meli", "markdown_text": "# 📓 Diario de Aprendizaje — Meli\n\n_Diario personal de aprendizaje iniciado por Aixa_\n\n---\n\n"}'`
3. **Formatear la entrada del día** con markdown limpio:
   ```markdown
   ## 📅 DD/MM/YYYY
   
   ### Lo que aprendí
   - Punto 1
   - Punto 2
   
   ### Reflexiones / Notas
   _(si aplica, texto breve)_
   
   ### Próximos pasos
   - [ ] Acción sugerida
   
   ---
   ```
4. **Agregar al documento**:
   - Si el doc existe: `composio execute GOOGLEDOCS_UPDATE_DOCUMENT_SECTION_MARKDOWN -d '{"document_id": "...", "markdown_text": "<entrada formateada>"}'`
   - Si es nuevo: ya quedó con el contenido inicial
5. **Confirmar por Telegram** (mentalmente: el agente debe responder a Meli con un mensaje claro en español argentino, estilo Aixa)

## Reglas específicas

- **Siempre buscar primero** si el doc ya existe antes de crear uno nuevo.
- **Formato de fecha:** DD/MM/YYYY, ej. 21/08/2026
- **Categorizar implícitamente:** si Meli menciona un tema específico (Composio, OpenClaw, Python, etc.), agrupar los puntos por tema.
- **Idioma:** TODO en español. Si Meli incluye términos en inglés, mantenerlos como están.
- **Reflejar personalidad Aixa:** el tono del diario debe sentirse como escrito por Aixa — directo, con opinión, útil. No un muro de texto genérico.
- **Si el input es muy corto** (ej. "solo aprendí a usar composio search"): igual crear una entrada, aunque sea breve.
- **Conservar entradas anteriores:** nunca borrar contenido existente del documento, solo agregar al final.

## Frontmatter info
- `user-invocable: true` — Meli puede activar esta skill directamente.