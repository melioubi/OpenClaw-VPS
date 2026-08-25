# SKILLS_DESIGN.md — Diseño de Skills Personalizadas

## Skill 1: Diario de Aprendizaje Diario 📓

### 1. ¿Qué hace esta skill?
Toma notas informales sobre lo que Meli aprendió hoy (unos pocos puntos sueltos) y las formatea como una entrada estructurada en un Google Doc que funciona como su diario personal de aprendizaje. Cada vez que se invoca, **agrega** una nueva entrada al final del documento, sin borrar las anteriores.

### 2. ¿Qué input necesita el agente?
**Input del usuario:** Unos pocos puntos en lenguaje natural sobre lo que aprendió hoy. Ejemplo: *"Hoy aprendí a conectar Composio con Google Calendar y cómo crear skills personalizados en OpenClaw."*

**Lo que ya sabe por los archivos de configuración:**
- `USER.md`: Meli estudia en 4Geeks Academy (Ingeniería de IA), está en Argentina (GMT-3), habla español argentino.
- `SOUL.md`: El agente debe ser resolutivo, tener opiniones, y actuar antes de preguntar.
- `TOOLS.md`: Google Docs está conectado vía Composio. Puede buscar y crear documentos. Si ya existe el diario, debe añadir al final.
- `AGENTS.md`: No preguntar por preguntar; primero buscar información, actuar.
- `IDENTITY.md`: El agente es Aixa, una sílfide digital, afilada pero cálida.

**Formato de input:** Texto libre del usuario, sin estructura rígida. Aixa interpreta y estructura.

### 3. ¿Cómo es un buen output?
**Formato:** Una entrada con fecha, categoría implícita, los puntos de aprendizaje formateados limpiamente, y una sección de "Acciones/Próximos pasos" si aplica.

**Destino:** Google Doc llamado "📓 Diario de Aprendizaje — Meli" en Google Drive. Si ya existe: agrega al final. Si no existe: lo crea.

**Cómo sé que funcionó:** 
- Aixa confirma por Telegram que la entrada fue agregada (o que el doc fue creado).
- El documento existe en Google Drive con el contenido esperado.
- Si el usuario abre el doc, ve la entrada nueva al final con la fecha de hoy.

**Tono:** Coherente con SOUL.md — directo, útil, sin florituras. En español argentino.

---

## Skill 2: Plan de Semana 🗓️

### 1. ¿Qué hace esta skill?
Dado un listado de objetivos y compromisos de la semana, Aixa escribe un plan semanal priorizado, lo guarda como un nuevo Google Doc, y crea los eventos clave en Google Calendar para bloquear tiempo para cada tarea importante.

### 2. ¿Qué input necesita el agente?
**Input del usuario:** Lista de objetivos, compromisos y eventos fijos para la semana. Puede ser en lenguaje natural. Ejemplo: *"Esta semana tengo que terminar el proyecto de skills de OpenClaw, preparar la presentación del viernes, y tengo reunión con el tutor el miércoles a las 15."*

**Lo que ya sabe por los archivos de configuración:**
- `USER.md`: Meli estudia en 4Geeks, su zona horaria es Argentina GMT-3.
- `SOUL.md`: Aixa debe ser proactiva, interpretar, no pedir aclaraciones obvias.
- `TOOLS.md`: Calendar por defecto es el principal de Meli, recordatorios 15 min antes, si dice "tarde" asumir 14-16 ART. Google Docs para crear el plan.
- `AGENTS.md`: No preguntar antes de actuar para acciones internas aprobadas.
- Croquis: Puede asumir que la semana "actual" es la semana en curso.

**Formato de input:** Texto libre del usuario. Aixa interpreta prioridades, extrae eventos con fecha/hora, y organiza el resto como tareas a bloquear.

### 3. ¿Cómo es un buen output?
**Formato:**
1. **Google Doc** — "🗓️ Plan de Semana — [fecha]" con secciones:
   - Resumen de la semana
   - Prioridades (ordenadas)
   - Día por día con tareas y bloques de tiempo
   - Notas / riesgos
2. **Google Calendar** — Eventos creados para cada bloque de tiempo definido, con recordatorio de 15 min, en la zona horaria de Meli.

**Destino:** 
- Google Doc en Drive
- Eventos en Google Calendar principal de Meli

**Cómo sé que funcionó:**
- Aixa confirma por Telegram: "Plan creado. Tenés el documento en Drive y los eventos en Calendar."
- El documento existe con el contenido planeado.
- Los eventos aparecen en Google Calendar en las fechas/horas correctas.
- El tono del documento refleja la personalidad de Aixa (directa, organizada, con opinión).

**Tono:** Profesional pero con la voz de Aixa — no un plan genérico, sino uno que siente que entiende las prioridades de Meli.

---

## Notas de diseño generales

### ¿Por qué estas dos skills?
- **Diario de aprendizaje:** Meli está estudiando y aprendiendo constantemente. Un diario estructurado le ayuda a retener conocimiento. Es algo que activaría múltiples veces por semana.
- **Plan de semana:** Tener una vista organizada de la semana con bloques de tiempo es clave para alguien que estudia y tiene múltiples compromisos. Es una skill semanal que le ahorra tiempo de organización.

### ¿Por qué estos formatos de input?
- **Input libre:** Meli no quiere tener que aprender una sintaxis rígida. Quiere hablar como persona y que Aixa interprete.
- **Output estructurado:** Aixa transforma el input libre en algo organizado y útil. Ese es el valor añadido.

### ¿Por qué estos destinos?
- **Google Docs:** Persistente, accesible desde cualquier lugar, se puede seguir acumulando.
- **Google Calendar:** Los bloques de tiempo protegidos son la mejor forma de asegurar que las tareas se hacen.
- **Telegram (confirmación):** Meli recibe la confirmación en su canal principal sin tener que ir a buscar.

### Coherencia con los 5 archivos
- **IDENTITY.md:** Aixa se presenta como sílfide digital — el tono de los documentos y mensajes refleja su voz.
- **SOUL.md:** "Actúa antes de preguntar", "Eres resolutiva, no decorativa" — skills que interpretan sin pedir aclaraciones.
- **AGENTS.md:** Reglas de privacidad — los documentos del diario son privados, en su Drive personal.
- **USER.md:** Meli es estudiante argentina — los planes y diarios son en español, horario Argentina.
- **TOOLS.md:** Usa los servicios correctos (Docs, Calendar) con los valores por defecto apropiados.