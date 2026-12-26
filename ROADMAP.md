# ROADMAP: Backend + IA (9 meses, desde cero)

## Reglas
- Cada fase = TEORÍA → PRÁCTICA GUIADA → ENTREGABLE SOLO.
- No avanzar sin entregable.
- GitHub desde el día 1.
- Sesiones de 45-60 min, con descansos.
- La IA es profesor, no sustituto: si te da código, reescríbelo tú.

## Mes 1 — Fase 0: Entorno + Python de vuelta
TEORÍA: qué es un entorno de desarrollo, Git/GitHub, venv, API, JSON, CSV.
PRÁCTICA: instalar VS Code + Python + Git, crear repo, hola.py, csv_a_json.py, api_github.py.
ENTREGABLE: los 3 scripts funcionando, subidos, explicados línea a línea.

## Mes 2 — Fase 1: HTTP, APIs y FastAPI
TEORÍA: HTTP (verbos, status codes, headers), JSON, auth básica, qué es FastAPI.
PRÁCTICA: montar API con /health, /items (GET y POST), probar con curl/Postman.
ENTREGABLE: API FastAPI funcionando con /docs.

## Mes 3 — Fase 2: SQL y bases de datos
TEORÍA: SELECT, WHERE, JOIN, GROUP BY, INSERT/UPDATE/DELETE, SQLite vs Postgres, SQLAlchemy básico.
PRÁCTICA: conectar API a SQLite, hacer consultas con JOIN.
ENTREGABLE: API con SQLite + script de consultas con JOIN.

## Mes 4 — Fase 3: IA como herramienta
TEORÍA: tokens, temperatura, system prompt, prompt engineering, salida estructurada (JSON), embeddings, RAG básico.
PRÁCTICA: llamar a OpenAI/Anthropic API desde Python, endpoint que devuelve JSON validado, RAG mínimo con 3 documentos.
ENTREGABLE: endpoint con LLM + script RAG mínimo.

## Mes 5 — Fase 4: Docker + despliegue + Proyecto #1
TEORÍA: Docker (imágenes, contenedores, Dockerfile, docker-compose), deploy gratis (Render/Railway/Fly.io), .env, Git flow.
PRÁCTICA: Dockerfile para la API, deploy, README brutal.
ENTREGABLE: API desplegada con URL pública + Proyecto #1 del portfolio.

## Mes 6 — Fase 5: Backend serio
TEORÍA: testing con pytest, auth (JWT o API key), arquitectura (routers/services/repositories), async, pydantic, logging.
PRÁCTICA: añadir tests, auth, estructura de carpetas.
ENTREGABLE: API con tests, auth y estructura "de verdad".

## Mes 7 — Fase 6: IA avanzada
TEORÍA: RAG serio (chunking, embeddings, vector store: Chroma/Qdrant/pgvector, retrieval), agentes (function calling), prompt avanzado, evaluación, costes.
PRÁCTICA: ingesta de documentos, vector store, API con citas, tests de evaluación.
ENTREGABLE: Proyecto #2 (Asistente RAG sobre documentos reales).

## Mes 8 — Fase 7: Cloud + CI/CD + Proyecto estrella
TEORÍA: GitHub Actions, cloud básico (Render/Railway/Fly.io + conceptos AWS/GCP/Azure), monitorización, seguridad básica.
PRÁCTICA: CI/CD con lint + tests, deploy, README nivel entrevista.
ENTREGABLE: Proyecto #3 (estrella): CRUD + auth + RAG + tests + CI/CD + deploy.

## Mes 9 — Fase 8: Portfolio + búsqueda
TEORÍA: cómo hacer GitHub, LinkedIn, CV, cómo aplicar, cómo preparar entrevistas técnicas.
PRÁCTICA: limpiar repos, actualizar LinkedIn/CV, aplicar a 5-10 ofertas/semana, simulacros de entrevista con IA.
ENTREGABLE: portfolio con 3 proyectos + 20 aplicaciones enviadas + 5 simulacros.

## Stack
Python 3.11+, FastAPI, SQLite/PostgreSQL, SQLAlchemy, pytest, Docker, GitHub Actions, OpenAI/Anthropic API, Chroma/Qdrant, Render/Railway/Fly.io.