# 🤖 Chatbot CCD UNAB — Centro de Competencias Digitales

Sistema de chatbot inteligente desarrollado en **n8n** para el Centro de Competencias Digitales de la Universidad Autónoma de Bucaramanga (UNAB). Permite a los estudiantes consultar información institucional, sus cursos completados, fechas importantes y noticias del CCD a través de **Telegram**.

---

## 📋 Tabla de Contenidos

- [Descripción](#descripción)
- [Arquitectura](#arquitectura)
- [Tecnologías](#tecnologías)
- [Workflows](#workflows)
- [Comandos del Bot](#comandos-del-bot)
- [Estructura de la Base de Datos](#estructura-de-la-base-de-datos)
- [Configuración](#configuración)
- [Instalación](#instalación)

---

## Descripción

El chatbot del CCD UNAB es un asistente virtual que responde preguntas de estudiantes sobre la Ruta de Competencias Digitales, consulta su progreso académico en tiempo real desde la base de datos institucional, informa sobre fechas importantes desde Google Sheets y entrega noticias actualizadas mediante web scraping de la página oficial de la UNAB.

---

## Arquitectura

```
Usuario (Telegram)
        ↓
Schedule Trigger (polling cada 5s)
        ↓
HTTP Request → getUpdates Telegram API
        ↓
Code (extrae mensaje, filtra duplicados)
        ↓
       Switch (detecta intención)
      /   |   |    |    |    \
   WF1  WF2  WF3  WF4  WF5  WF6
    ↓    ↓    ↓    ↓    ↓    ↓
Cursos Start Noti  /id Info  RAG
                              ↓
                          AI Agent2
                         (Groq LLM)
        ↓
HTTP Request → sendMessage Telegram API
        ↓
Usuario recibe respuesta
```

---

## Tecnologías

| Tecnología | Uso |
|---|---|
| **n8n 2.8.4** | Orquestador de workflows |
| **PostgreSQL + pgvector** | Base de datos institucional de estudiantes |
| **Groq (llama-3.3-70b)** | Modelo de lenguaje gratuito para respuestas IA |
| **Telegram Bot API** | Interfaz de mensajería con el estudiante |
| **Google Sheets** | Calendario de fechas importantes y noticias |
| **WordPress REST API** | Fuente de noticias de unab.edu.co |
| **Docker** | Contenedores para n8n y PostgreSQL |

---

## Workflows

### WF Principal — Bot Telegram
Núcleo del sistema. Corre cada 5 segundos via polling, lee mensajes nuevos de Telegram, detecta la intención del comando y enruta al workflow correspondiente.

```
Schedule Trigger → HTTP Request (getUpdates) → Code → Switch → Respuesta
```

### WF1 — Consulta de Cursos (`/consulta`)
Responde con la lista completa de cursos disponibles en los 3 pilares del CCD organizados por área.

### WF2 — Bienvenida (`/start`)
Saluda al estudiante y presenta los comandos disponibles del bot.

### WF3 — Noticias bajo demanda (`/noticias`)
Consulta el Google Sheet de noticias y retorna las más recientes al estudiante.

### WF4 — Información del estudiante (`/id`)
Consulta PostgreSQL con el ID del estudiante, agrega sus materias cursadas y usa el AI Agent con Groq para generar un análisis personalizado de su progreso hacia la Insignia de Competencias Digitales.

```
/id [numero] → SQL Query → Aggregate → AI Agent (Groq) → Respuesta personalizada
```

### WF5 — Información del proyecto (`/informacion`)
Retorna información sobre el chatbot, su propósito y las tecnologías utilizadas.

### WF6 — Consulta libre con RAG (`texto libre`)
Cualquier mensaje que no sea un comando activa el AI Agent2 con herramientas de búsqueda en la base de conocimiento del CCD y el calendario de fechas importantes desde Google Sheets.

```
Texto libre → AI Agent2 → [Buscar info CCD] + [Fechas importantes] → Respuesta
```

### WF Scraping — Noticias UNAB (automático)
Corre automáticamente cada día a las 7am. Consume la WordPress REST API de unab.edu.co, limpia el HTML y guarda las noticias en Google Sheets sin duplicar.

```
Schedule (diario 7am) → WordPress API → Code (limpiar HTML) → Google Sheets
```

---

## Comandos del Bot

| Comando | Descripción |
|---|---|
| `/start` | Mensaje de bienvenida y lista de comandos |
| `/consulta` | Ver todos los cursos disponibles por pilar |
| `/id [número]` | Consultar progreso personal hacia la insignia |
| `/noticias` | Ver noticias recientes del CCD UNAB |
| `/informacion` | Información sobre el proyecto |
| `[texto libre]` | Pregunta libre respondida por IA con RAG |

**Ejemplo:**
```
/id 20250001
→ El bot responde con el nombre del estudiante, programa,
  semestre, materias cursadas y análisis de pilares completados.
```

---

## Estructura de la Base de Datos

### Tabla `estudiantes_ccd` (PostgreSQL)
Contiene el historial académico de cada estudiante en el CCD.

| Campo | Tipo | Descripción |
|---|---|---|
| `id_estudiante` | VARCHAR | Código institucional del estudiante |
| `nombre_completo` | VARCHAR | Nombre completo |
| `programa_academico` | VARCHAR | Carrera que cursa |
| `semestre_actual` | INTEGER | Semestre en curso |
| `nombre_materia` | VARCHAR | Curso del CCD completado |
| `pilar` | VARCHAR | Pilar al que pertenece el curso |
| `nota` | VARCHAR | Nota obtenida |
| `tipo_registro` | VARCHAR | Tipo de registro académico |

### Google Sheets — Calendario
Pestaña `Fechas` con eventos académicos del CCD consultada por el AI Agent2.

### Google Sheets — Noticias
Pestaña `Noticias` actualizada diariamente con las últimas noticias de unab.edu.co.

| Campo | Descripción |
|---|---|
| `id_wp` | ID único de WordPress (evita duplicados) |
| `titulo` | Título de la noticia |
| `extracto` | Resumen del contenido |
| `url` | Enlace a la noticia completa |
| `fecha` | Fecha de publicación formateada |
| `fecha_iso` | Fecha en formato ISO |
| `fecha_guardado` | Fecha en que se guardó en Sheets |

---

## Configuración

### Variables necesarias en n8n

| Credencial | Tipo | Uso |
|---|---|---|
| `Groq account` | Groq API Key | LLM gratuito para respuestas IA |
| `PostgreSQL CCD` | Postgres | Base de datos de estudiantes |
| `Google Sheets OAuth2` | OAuth2 Google | Calendario y noticias |

### Token del Bot de Telegram
El bot usa la API de Telegram directamente via HTTP Request con el token configurado en los nodos. Para cambiar el bot, reemplaza el token en todos los nodos HTTP Request que apuntan a `api.telegram.org`.

---

## Instalación

### Requisitos
- Docker y Docker Compose
- Cuenta de Groq (gratuita en console.groq.com)
- Cuenta de Google con Google Sheets API habilitada
- Bot de Telegram creado via @BotFather

### Pasos

**1. Levantar servicios con Docker:**
```bash
docker-compose up -d
```

**2. Acceder a n8n:**
```
http://localhost:5678
```

**3. Importar el workflow:**
```
Menú "..." → Import from file → PROYECTO_CCD.json
```

**4. Configurar credenciales:**
```
Settings → Credentials → reconectar Groq, PostgreSQL y Google Sheets
```

**5. Activar el workflow:**
```
Toggle superior derecho → ON
```

**6. Probar el bot en Telegram:**
```
Busca el bot por su nombre → envía /start
```

---

## Ruta de Competencias Digitales UNAB

El chatbot tiene conocimiento completo sobre la ruta institucional:

```
Pilar 1 — Competencias Digitales Básicas
  └── Interacción Digital (obligatorio)

Pilar 2 — Analítica y Contenido Digital
  ├── Narrativas Digitales
  ├── Visualización de Datos
  ├── Marca Personal Digital
  └── Habilidades en Analítica Digital

Pilar 3 — Tecnologías Transformativas
  ├── IA Generativa
  ├── Legislación Digital
  └── Bienestar Digital
```

Para obtener la **Insignia de Competencias Digitales** el estudiante debe completar:
- ✅ Interacción Digital (Pilar 1, obligatorio)
- ✅ Al menos 1 curso del Pilar 2
- ✅ Al menos 1 curso del Pilar 3

---

## Desarrollado con

- **n8n** — Low-code workflow automation
- **Groq** — Fast AI inference (gratuito)
- **Telegram Bot API** — Mensajería
- **PostgreSQL** — Base de datos relacional
- **Google Sheets** — Almacenamiento flexible
- **Docker** — Contenedores

---

*Proyecto académico — Ciencia de Datos — Universidad Autónoma de Bucaramanga (UNAB)*
