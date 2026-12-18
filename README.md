<div align="center">

# Javier Norberto Zader

### Full Stack Developer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white&style=for-the-badge)](https://linkedin.com/in/jnzader)
[![Portfolio](https://img.shields.io/badge/Portfolio-FF5722?style=for-the-badge&logo=google-chrome&logoColor=white)](https://www.javierzader.com/)

**Córdoba, Argentina**

</div>

---

## Sobre mí

Construyo herramientas de developer experience, sistemas de revisión de código con IA, generadores de APIs y plataformas con datos geoespaciales. Tengo más de 20 años en tecnología y 11 años como productor agropecuario.

- **Me especializo en:** arquitectura en capas, principios SOLID, APIs REST, AI engineering y testing.
- **Trabajo con:** agentes de código y CLIs de IA, a los que apunto buena parte de mis herramientas.
- **Contacto:** [LinkedIn](https://linkedin.com/in/jnzader) · [Portfolio](https://www.javierzader.com/)

---

## Proyectos destacados

### APiGen — diseño y generación de APIs Spring Boot

[Documentación](https://apigen-docs.javierzader.com) · [Diseñador visual](https://apigen-web.vercel.app)

Ecosistema para diseñar y construir APIs Spring Boot sin escribir el boilerplate. El código vive en dos repositorios privados: el backend (`apigen`) y el diseñador visual (`apigen-web`).

- **Backend multi-módulo:** `apigen-core` (CRUD genérico, HATEOAS, filtrado y paginación por cursor), `apigen-security` (JWT con refresh tokens, blacklist de tokens y rate limiting), `apigen-codegen` (generación completa desde esquemas SQL), `apigen-bom` (gestión de versiones) y `apigen-example` (aplicación de ejemplo).
- **CRUD y datos:** clases base para entidades, servicios, controladores y repositorios; HATEOAS, soft delete y auditoría automática; filtrado dinámico con 12+ operadores y paginación por cursor.
- **Generación de código:** a partir de un esquema SQL genera entidad, DTO, mapper, repositorio, servicio y controlador.
- **Diseñador visual (`apigen-web`):** canvas interactivo para diseñar APIs sin escribir código.
- **Stack:** Java, Spring Boot, Spring Security, Hibernate, PostgreSQL, MongoDB, Redis, Kafka, gRPC, GraphQL, OpenTelemetry, Kubernetes, Terraform y Gradle en el backend; React, TypeScript, Mantine, Zustand, React Flow y Vite en el diseñador.

### GHAGGA — revisión de código con IA

[Repositorio](https://github.com/JNZader/ghagga) · [Sitio](https://ghagga.javierzader.com/)

Herramienta de revisión de código para pull requests. El mismo motor se distribuye como GitHub App, GitHub Action, CLI y despliegue self-hosted con Docker Compose, y suma un dashboard web en React (`apps/dashboard`).

- **Análisis estático antes del LLM:** 17 herramientas determinísticas en el [registro de plugins](https://github.com/JNZader/ghagga/blob/main/packages/core/src/tools/plugins/index.ts) (7 siempre activas y 10 activadas según el stack del repositorio).
- **Memoria de revisiones:** recupera decisiones, patrones y hallazgos anteriores y guarda hallazgos nuevos con filtro de secretos.
- **Orquestación:** modos `simple`, `consensus`, `fan-out`, `workflow`, `diagnostic` y `hybrid-4r`.
- **Publicación:** comentarios en el PR, check `ghagga/security` y exportación SARIF en la GitHub App; salidas JSON, Markdown y SARIF en la CLI.
- **Flujo de revisión:**
  1. Lee el diff, filtra archivos generados, detecta stacks y fija el presupuesto de tokens.
  2. Ejecuta las herramientas de análisis estático y suma sus hallazgos al prompt.
  3. Busca memoria relevante del proyecto.
  4. Ejecuta los agentes de IA según el modo elegido.
  5. Publica los resultados y guarda en memoria los hallazgos significativos.

### Consorcio Canalero 10 de Mayo — gestión y datos geoespaciales

[Repositorio](https://github.com/JNZader/consorcio-canalero) · [Demo](https://consorcio-canalero.pages.dev/)

Plataforma de gestión para el Consorcio Canalero 10 de Mayo (Bell Ville), con backend FastAPI y frontend React.

- **Dominios administrativos:** padrón, denuncias, trámites, finanzas, reuniones, documentos, capas, conocimiento, monitoreo, geo y configuración.
- **Participación ciudadana:** denuncias y sugerencias con fotos y ubicación sobre el mapa; triage operativo y exportación para equipos de campo, QGIS y Google Earth.
- **GIS y monitoreo:** PostgreSQL/PostGIS, MapLibre, PMTiles/Martin, Google Earth Engine, imágenes Sentinel-1 SAR y análisis de terreno; trabajos en segundo plano con Celery y Redis.
- **Despliegue:** frontend en Cloudflare Pages y servicios backend, tiles, jobs y datos self-hosted.
- **Stack principal:** FastAPI, Python, SQLAlchemy, Alembic, Celery, Redis, PostgreSQL/PostGIS, React, TypeScript, Vite, Mantine, Zustand, TanStack Query/Router, MapLibre.

### Portfolio personal — sitio y blog

[Repositorio](https://github.com/JNZader/portfolio-2025) · [Sitio](https://www.javierzader.com/)

- **Contenido:** blog con Sanity como CMS headless, búsqueda full-text, comentarios vía Giscus, tabla de contenidos y posts relacionados; proyectos desde Sanity y la API de GitHub.
- **Idiomas:** español (sin prefijo) e inglés bajo `/en` con next-intl.
- **Newsletter y contacto:** double opt-in con rate limiting en Upstash Redis, plantillas React Email y envío con Resend; formulario de contacto con validación Zod.
- **Administración y privacidad:** panel admin con NextAuth; exportación y eliminación de datos personales con confirmación por correo; el consentimiento de cookies se guarda en el navegador.
- **Extras:** chat de preguntas y respuestas con recuperación BM25 y modo local en el navegador; CV descargable en PDF; SEO con Open Graph dinámico; analytics y monitoreo.
- **Calidad:** Vitest, Playwright y pruebas de accesibilidad con axe-core; 8 workflows de GitHub Actions en [`.github/workflows`](https://github.com/JNZader/portfolio-2025/tree/main/.github/workflows).
- **Stack principal:** Next.js (App Router), React, TypeScript, Tailwind CSS, Sanity, Prisma, PostgreSQL, Upstash Redis, Vercel.

### mcp-llm-bridge — gateway de LLM y servidor MCP

[Repositorio](https://github.com/JNZader/mcp-llm-bridge) · [Dashboard](https://gateway.javierzader.com/)

- **Un solo endpoint:** enruta llamadas a proveedores mediante API keys o suscripciones CLI de distintos servicios detrás de un endpoint HTTP compatible con clientes de chat.
- **Credenciales:** vault con almacenamiento cifrado, credenciales por proyecto con fallback global y flujos de autenticación por archivo.
- **MCP:** servidor MCP por `stdio` con herramientas para vault, generación, búsqueda y estado compartido. El flag `--http` levanta ese servidor MCP por `stdio` junto con el gateway HTTP REST; el transporte MCP en sí no corre sobre HTTP.
- **Extras:** dashboards local y React, routing de modelos, búsqueda semántica de código, compresión de contexto y estado compartido CRDT.
- **Distribución:** herramienta local, gateway self-hosted y Docker Compose.
- **Stack:** TypeScript, Hono, Node.js, SQLite, Zod, Docker, OpenTelemetry.

---

## Herramientas de developer experience e IA

### javi-forge — scaffolding y bootstrap de CI

[Repositorio](https://github.com/JNZader/javi-forge) · [Sitio](https://forge.javierzader.com/)

- **Inicialización de proyectos:** CLI en TypeScript con TUI que crea la estructura, git, workflow de CI, `.gitignore`, Dependabot, módulo de memoria, sincronización de configuración de agentes, SDD, revisión GHAGGA, contexto y manifest.
- **Plantillas:** Node, Python, Go, Java (Gradle y Maven), Rust y Elixir; CI para GitHub Actions, GitLab CI y Woodpecker.
- **Comandos (15):** `init`, `ci`, `tdd`, `hooks`, `doctor`, `analyze`, `workflow`, `llms-txt`, `ai`, `plugin`, `pi`, `preparation`, `skills`, `skill` y `security`.
- **Publicación:** paquete npm `javi-forge`.

### javi-ai — configuración para CLIs de agentes

[Repositorio](https://github.com/JNZader/javi-ai) · [Sitio](https://ai.javierzader.com/)

- **Assets por capas:** skills, orquestadores, plugins, hooks y configuraciones para varios CLIs de agentes; capas `upstream`, `delta`, `own` y `configs`.
- **Comandos (10):** `install` (instalación interactiva, por defecto), `list`, `doctor`, `update`, `uninstall`, `sync` (compila `.ai-config/` hacia la configuración de cada CLI), `dashboard` (estado de cambios SDD), `propose` (lista, aprueba o rechaza skills propuestas), `common-ground` (explicita supuestos del proyecto antes de programar) y `variants` (lista variantes de una skill).
- **Publicación:** paquete npm `javi-ai`.
- **Stack:** TypeScript, Ink, React, Biome, Vitest.

### javi-dots — setup de estación de trabajo

[Repositorio](https://github.com/JNZader/javi-dots) · [Sitio](https://dots.javierzader.com/)

- **TUI de setup:** configura CLIs de agentes, skills, configuraciones, orquestadores, memoria persistente, flujo SDD y revisión de código opcional.
- **Comandos (19):** `setup`, `sync`, `status`, `profile`, `prompt`, `mcp`, `tokens`, `nano`, `security`, `telemetry`, `efficiency`, `replication`, `stats`, `versions`, `doctor`, `health`, `esp`, `update` y `uninstall`. Cubren sincronización de la configuración central con todos los editores configurados, perfiles, prompts, bootstrap de servidores MCP, control de uso de tokens, hooks de seguridad en runtime, telemetría y estadísticas de sesiones, versiones de agentes instalados, perfiles de eficiencia, exportación de replicación y un flujo SDD corto (`nano`).
- **Publicación:** paquete npm `javi-dots`.
- **Stack:** TypeScript, Ink, React, Vitest.

### repoforge — documentación técnica y skills de agentes

[Repositorio](https://github.com/JNZader/repoforge) · [Sitio](https://repoforge.javierzader.com/) · [PyPI `repoforge-ai`](https://pypi.org/project/repoforge-ai/)

- **Generación desde código:** documentación técnica y archivos `SKILL.md`/`AGENT.md` para agentes, agnóstico de modelo y con soporte de monorepos.
- **Análisis:** grafo de código, blast radius, impacto de cambios, co-change, ownership, diagramas, dead code y exportación lista para LLM.
- **Superficies:** CLI y servidor MCP.
- **Publicación:** paquete PyPI `repoforge-ai`.
- **Stack:** Python, LiteLLM, MCP, tree-sitter, pytest.

### md-evals — evaluación A/B de skills y prompts

[Repositorio](https://github.com/JNZader/md-evals) · [Sitio](https://evals.javierzader.com/)

- **Evaluación control vs tratamiento:** compara un baseline `CONTROL` contra una o más variantes de `SKILL.md` o prompts sobre una suite de tareas.
- **Evaluadores:** regex, LLM-as-judge, rúbricas y graders determinísticos para archivos, comandos de shell y estado del workspace.
- **Ejecución y reportes:** repeticiones, workers en paralelo, pre-check sin LLM, linter de `SKILL.md`, salidas terminal, JSON, Markdown y HTML, y suites con umbrales.
- **Integraciones:** LiteLLM, GitHub Models, UI web y API server.
- **Stack:** Python, Typer, Rich, Pydantic, LiteLLM, pytest, FastAPI y PostgreSQL en la API.

---

## Otras aplicaciones

### repo-radar — descubrimiento de repositorios

[Repositorio](https://github.com/JNZader/repo-radar)

- **Fuentes:** RSS/Atom, GitHub Trending, Hacker News, Reddit y GitHub Skills.
- **Pipeline:** fetch → dedupe → filtro → categorización → análisis → cross-reference contra tus repositorios → reporte.
- **CLI y dashboard:** comandos `scan`, `report`, `ideas`, `diff`, `compare`, `serve` y `config`; dashboard web opcional con Axum.
- **Extras:** caché en disco, base SQLite, búsqueda por relevancia TF-IDF entre fuentes y arquitectura hexagonal.
- **Stack:** Rust, Tokio, reqwest, octocrab, feed-rs, Axum.

### fit-tracker — seguimiento de calistenia

[Repositorio](https://github.com/JNZader/fit-tracker) · [Demo](https://fit-tracker-6ce.pages.dev/)

- **Sin framework:** TypeScript vanilla con Vite y solo Chart.js y Zod como dependencias de runtime.
- **Entrenamiento:** 4 fases progresivas, 6 ejercicios y registro de sesiones con rondas, RPE, sensación, zona de dolor y notas ([tipos](https://github.com/JNZader/fit-tracker/blob/main/src/core/types.ts)).
- **Análisis:** mapa de calor de 36 músculos con detección de desequilibrios, detección automática de récords personales e historial ([mapa muscular](https://github.com/JNZader/fit-tracker/blob/main/src/modules/heatmap/muscle-map.ts)).
- **Herramientas:** temporizador isométrico, exportación e importación JSON validada con Zod, snapshots y rollback.
- **Despliegue:** SPA estática en Cloudflare Pages.

---

## Stack

**Lenguajes y frontend:**  
<img src="https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/> <img src="https://img.shields.io/badge/Python-3670A0?style=flat-square&logo=python&logoColor=ffdd54" alt="Python"/> <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust"/> <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React"/> <img src="https://img.shields.io/badge/Next.js-000?style=flat-square&logo=next.js&logoColor=white" alt="Next.js"/> <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite"/> <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white" alt="Tailwind CSS"/> <img src="https://img.shields.io/badge/Mantine-339AF0?style=flat-square&logo=mantine&logoColor=white" alt="Mantine"/> <img src="https://img.shields.io/badge/shadcn%2Fui-000?style=flat-square&logo=shadcnui&logoColor=white" alt="shadcn/ui"/>

**Backend, datos e infraestructura:**  
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/> <img src="https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"/> <img src="https://img.shields.io/badge/PostGIS-336791?style=flat-square&logo=postgresql&logoColor=white" alt="PostGIS"/> <img src="https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white" alt="Prisma"/> <img src="https://img.shields.io/badge/Sanity-F03E2F?style=flat-square&logo=sanity&logoColor=white" alt="Sanity"/> <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis"/> <img src="https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white" alt="Celery"/> <img src="https://img.shields.io/badge/Docker-0db7ed?style=flat-square&logo=docker&logoColor=white" alt="Docker"/> <img src="https://img.shields.io/badge/GitHub_Actions-2671E5?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"/> <img src="https://img.shields.io/badge/Cloudflare_Pages-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare Pages"/> <img src="https://img.shields.io/badge/Vercel-000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel"/> <img src="https://img.shields.io/badge/Hono-E36002?style=flat-square&logo=hono&logoColor=white" alt="Hono"/> <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite"/> <img src="https://img.shields.io/badge/Axum-000000?style=flat-square&logo=rust&logoColor=white" alt="Axum"/> <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot"/> <img src="https://img.shields.io/badge/OpenTelemetry-3D348B?style=flat-square&logo=opentelemetry&logoColor=white" alt="OpenTelemetry"/>

**IA, herramientas y calidad:**  
<img src="https://img.shields.io/badge/LiteLLM-1A1A1A?style=flat-square&logo=litellm&logoColor=white" alt="LiteLLM"/> <img src="https://img.shields.io/badge/MCP-3D348B?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="MCP"/> <img src="https://img.shields.io/badge/Ink-000000?style=flat-square" alt="Ink"/> <img src="https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white" alt="Zod"/> <img src="https://img.shields.io/badge/Biome-60A5FA?style=flat-square&logo=biome&logoColor=white" alt="Biome"/> <img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white" alt="Vitest"/> <img src="https://img.shields.io/badge/Playwright-45ba4b?style=flat-square&logo=playwright&logoColor=white" alt="Playwright"/> <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest"/>

---

## Formación

- **Técnico en Desarrollo de Software** - Universidad Gastón Dachary (2023-2025)
- **Desarrollador Java Intermedio** - Argentina Programa (2022-2023)
- **Java Orientado a Objetos G6 - ONE** - Alura LATAM (2024)
- **CCNA** - Fundación Proydesa (2009)
- Material de estudio de la Diplomatura en Ciencia de Datos (Diplodatos, FAMAF - UNC) en [DiploDatos](https://github.com/JNZader/DiploDatos) y [diplodatos-aplicado](https://github.com/JNZader/diplodatos-aplicado).

---

## GitHub Activity

<div align="center">

<a href="https://github.com/JNZader">
  <img src="https://komarev.com/ghpvc/?username=JNZader&label=Profile%20Views&color=58a6ff&style=flat-square" alt="Vistas del perfil" />
</a>

<br/>
<br/>

<a href="https://github.com/JNZader">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=JNZader&theme=dracula" alt="Estadísticas de GitHub" />
</a>
<a href="https://github.com/JNZader">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=JNZader&theme=dracula" alt="Repositorios por lenguaje" />
</a>
<a href="https://github.com/JNZader">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=JNZader&theme=dracula" alt="Lenguaje con más commits" />
</a>

<br/>
<br/>

<a href="https://github.com/JNZader">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=JNZader&theme=radical&hide_border=true&background=0d1117&ring=0d1117&fire=58a6ff&currStreakNum=c9d1d9&currStreakLabel=58a6ff&sideNums=c9d1d9&sideLabels=c9d1d9&dates=58a6ff" alt="Racha de contribuciones" />
</a>

</div>

---

## Enlaces

- [Portfolio](https://www.javierzader.com/)
- [LinkedIn](https://linkedin.com/in/jnzader)
- [Archivo histórico](https://github.com/JNZader-Vault): proyectos académicos, certificaciones y experimentos.

<div align="center">

**Abierto a nuevas oportunidades y colaboraciones**

</div>
