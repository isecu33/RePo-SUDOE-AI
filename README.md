# RePo-SUDOE-AI

<div align="center">

![CI](https://github.com/isecu33/RePo-SUDOE-AI/actions/workflows/ci.yml/badge.svg)
![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-5.1+-092E20?logo=django&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)

**Plataforma web para docking molecular a partir de lenguaje natural**
*Web platform for molecular docking driven by natural language*

[Español](#español) · [English](#english)

</div>

---

## Capturas / Screenshots

| Login | Chat |
|-------|------|
| ![Login](docs/login-page.png) | ![Chat UI](docs/chat-ui.png) |

| Solicitud de docking por chat | Modo manual |
|-------------------------------|-------------|
| ![Chat docking](docs/chat-message.png) | ![Manual mode](docs/manual-mode-1.png) |

| Resultados — visor 3D |
|-----------------------|
| ![Output 3D](docs/output.png) |

---

<a name="español"></a>
## Español

### Qué es

RePo-SUDOE-AI es una plataforma web que permite lanzar experimentos de **docking molecular** (predicción de la unión proteína–ligando) desde el navegador, sin instalar software especializado ni preparar ficheros a mano. Está orientada al **reposicionamiento de fármacos** y nace de la necesidad de hacer accesible el docking a investigadores biomédicos de la colaboración SUDOE.

Es el Trabajo de Fin de Grado *"Development of an automated system for molecular docking from natural language using OpenAI API"* (Grao en Enxeñaría Informática, Universidade da Coruña, febrero de 2026).

> **Versión 2.** El repositorio contiene además una modernización posterior a la memoria del TFG (multi-proveedor de IA, jobs asíncronos, WebSockets, Ollama, CI). Esas partes se marcan como **v2** más abajo; no forman parte de lo descrito y evaluado en la memoria.

### Funcionalidades

**Modo conversacional (chat)**
- El usuario escribe en lenguaje natural (p. ej. *"Haz docking entre Abemaciclib y A2M"*) o hace preguntas informativas sobre genes, proteínas y fármacos.
- Clasificación de intención en varias etapas: docking vs. consulta informativa → extracción de fármaco y gen con salida JSON estructurada → validación contra la base de datos local con coincidencia difusa (umbral del 70 %) → confirmación de parámetros → selección de estructura cuando hay varias disponibles.
- Descarga automática de estructuras desde **RCSB Protein Data Bank**, con caché en base de datos y en disco.
- Generación de ligandos 3D a partir de SMILES con **RDKit** (ETKDG + optimización UFF), con saneado y validación química.
- Caja de docking calculada automáticamente para envolver todo el receptor.

**Modo manual (usuarios avanzados)**
- Subida de ficheros propios con arrastrar y soltar, validación en cliente y servidor, tamaño máximo de 50 MB.
- Receptor: `.pdbqt`, `.pdb`, `.ent`, `.xyz`, `.pqr`, `.mcif`, `.mmcif`. Ligando: `.pdbqt`, `.sdf`, `.sd`, `.mol`, `.mol2`, `.mdl`, `.pdb`, `.smi`/`.smiles`, `.can`, `.xyz` (ver `REPO_SUDOE_AI_SETTINGS["ALLOWED_FORMATS"]` en `config/settings.py`).
- Control de los parámetros de AutoDock Vina: centro y tamaño de la caja, `exhaustiveness` (por defecto 8), `num_modes` (9), `energy_range` (3 kcal/mol), CPUs y semilla.
- Previsualización 3D de receptor y ligando antes de lanzar el experimento.

**Resultados y visualización**
- Ejecución de **AutoDock Vina** en un contenedor Docker efímero por experimento (imagen `cafernandezlo/dock-tools:v1.0`, configurable con `VINA_DOCKER_IMAGE`), con límites de CPU, memoria y tiempo.
- Parseo del log de Vina: afinidad (kcal/mol) y RMSD por pose.
- Visor **3Dmol.js**: proteína en *cartoon* con espectro de color, ligando en *sticks* con carbonos verdes, cambio entre poses y recarga de experimentos anteriores.
- Descarga de ficheros de entrada y salida (poses, logs).

**Cuentas y plataforma**
- Registro con verificación por email y **aprobación manual por un administrador** (limita el uso de APIs de pago).
- Historial de chats por usuario.
- Interfaz en **español e inglés** (Django i18n) y modo claro/oscuro.

**Añadido en v2 (posterior a la memoria)**
- Proveedor de IA configurable por usuario — OpenAI, Anthropic, Google Gemini u **Ollama** (local, sin coste) — con la API key cifrada en base de datos (`/accounts/settings/`).
- Los dockings lanzados desde el chat se ejecutan como **jobs de Celery** (broker Redis).
- Progreso de los jobs por **WebSocket** (Django Channels + Daphne), con *polling* como respaldo.
- CI en GitHub Actions: flake8, black, isort, `manage.py test`, ESLint y type-check de TypeScript.

### Arquitectura

| Capa | Tecnología |
|------|------------|
| Presentación | Plantillas Django + TypeScript 5 (Vite 5, Tailwind CSS 3), 3Dmol.js |
| Aplicación | Python 3.11, Django ≥ 5.1, Django REST Framework, servido con Daphne (ASGI) |
| Datos | PostgreSQL 15; bases de datos de fármacos y genes en Excel (`core/data/`) |
| Cómputo | AutoDock Vina + RDKit + OpenBabel dentro de un contenedor Docker por job |
| Asíncrono (v2) | Celery + Redis 7, Django Channels |
| IA | OpenAI (versión del TFG); Anthropic, Google y Ollama en v2 |

La lógica de negocio vive en servicios de `core/services/` (`query_handler.py` para el procesamiento de lenguaje natural, `vina_service.py` y `docker_runner.py` para el docking, `molecular_utils.py` para el procesado de estructuras, `ai_provider.py` para la abstracción de proveedores de IA); las vistas de Django hacen de controladores finos.

### Requisitos

- Docker Engine con Docker Compose v2 (el backend lanza contenedores de Vina, así que Docker es obligatorio también en desarrollo)
- Node.js 20 y npm (para compilar el frontend)
- Git
- Hardware: 4 GB de RAM (8 GB recomendados, más si usas Ollama), 2 núcleos (4 recomendados), 10 GB de disco

### Puesta en marcha con Docker Compose

```bash
git clone https://github.com/isecu33/RePo-SUDOE-AI.git
cd RePo-SUDOE-AI

# 1. Variables de entorno
cp .env.example .env
#    Edita al menos: SECRET_KEY, FIELD_ENCRYPTION_KEY, DB_PASSWORD
#    y, si quieres una clave global de respaldo, OPENAI_API_KEY

# 2. Compilar el frontend (genera frontend/static/frontend/dist)
cd frontend && npm install && npm run build && cd ..

# 3. Descargar la imagen de docking
docker pull cafernandezlo/dock-tools:v1.0

# 4. Levantar los servicios (db, redis, web, celery_worker, ollama)
docker compose up -d --build

# 5. Crear un superusuario
docker compose exec web python manage.py createsuperuser
```

La aplicación queda en `http://localhost:8000`. El contenedor `web` aplica las migraciones y `collectstatic` al arrancar. Para añadir Nginx como proxy inverso: `docker compose --profile production up -d`.

Los usuarios nuevos se registran, verifican su email y esperan aprobación; el administrador aprueba las cuentas desde `/admin/` o desde `/accounts/admin-dashboard/`.

### Configuración

Todas las variables están documentadas en [`.env.example`](.env.example). Las principales:

| Variable | Uso |
|----------|-----|
| `SECRET_KEY` | Clave de Django |
| `FIELD_ENCRYPTION_KEY` | Cifrado de las API keys de usuario. Si cambia, las claves guardadas dejan de poder leerse |
| `DB_*` | Conexión a PostgreSQL |
| `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GOOGLE_API_KEY` | Claves globales de respaldo cuando el usuario no ha configurado la suya |
| `OLLAMA_BASE_URL`, `OLLAMA_MODEL` | IA local |
| `VINA_DOCKER_IMAGE`, `VINA_CPU_QUOTA`, `VINA_MEM_LIMIT`, `VINA_TIMEOUT_SECONDS`, `VINA_MAX_PARALLEL_JOBS` | Ejecución de Vina |
| `REDIS_URL`, `REDIS_CHANNELS_URL` | Celery y Channels |
| `EMAIL_*` | Envío de emails de verificación y avisos al administrador |

### IA local con Ollama (v2, opcional)

```bash
docker compose up -d ollama
docker exec repo-sudoe-ollama ollama pull llama3.1:8b
```

Después, en `/accounts/settings/`, elige `ollama` como proveedor (no requiere API key). Si ejecutas `web`/`celery_worker` fuera de Docker, pon `OLLAMA_BASE_URL=http://localhost:11434` en `.env`.

### Desarrollo sin contenedores para Django

Necesitas PostgreSQL y Redis accesibles (puedes levantar solo esos: `docker compose up -d db redis`) y Docker en marcha para los jobs de Vina. Ajusta `DB_HOST`, `REDIS_URL` y `REDIS_CHANNELS_URL` en `.env` para apuntar a `localhost`.

```bash
python -m venv venv
source venv/bin/activate              # Windows: venv\Scripts\activate
pip install -r requirements-dev.txt
python manage.py migrate
python manage.py createsuperuser

python manage.py runserver            # terminal 1
cd frontend && npm run dev            # terminal 2
celery -A config worker -l info       # terminal 3 (jobs de docking del chat)
```

### Tests

```bash
python manage.py test
```

Según la memoria del TFG, la versión evaluada contaba con 33 tests unitarios (Django `TestCase`), con una cobertura del 87–93 % en modelos, 93 % en autenticación y 100 % en el parseo de PDBQT. Las integraciones con GPT-4 y Docker se validaron con pruebas de integración y de aceptación. Por ejemplo, el docking automático del receptor 7LXT con Abemaciclib produjo 9 poses con una mejor afinidad de −8,3 kcal/mol.

### Estructura del proyecto

```
RePo-SUDOE-AI/
├── accounts/        # Registro, verificación por email, aprobación, perfil y ajustes de IA
├── config/          # settings, urls, asgi/wsgi, celery
├── core/
│   ├── data/        # drug_db.xlsx, genes_db.xlsx, gene_structures_db.xlsx
│   ├── services/    # query_handler, vina_service, docker_runner, molecular_utils, ai_provider…
│   ├── tasks.py     # Tarea Celery run_docking_job (v2)
│   └── consumers.py # Consumer WebSocket de progreso (v2)
├── frontend/
│   ├── src/         # TypeScript (chat, docking, visor embebido, servicios de polling/WebSocket)
│   ├── static/      # CSS, imágenes y build de Vite (dist/)
│   └── templates/   # index.html y visor 3D
├── input/           # Estructuras de ejemplo (PDB/SDF)
├── locale/          # Traducciones EN/ES
├── agent_plans/     # Planes de implementación de la v2
├── docs/            # Capturas y notas de desarrollo (docs/archive/)
├── docker-compose.yml, Dockerfile, nginx.conf, gunicorn.conf.py
└── ROADMAP.md
```

### Limitaciones conocidas

- El receptor se trata como rígido (sin docking flexible).
- El docking se limita a *blind docking* (todo el receptor) o a una caja definida por el usuario.
- Los resultados son predicciones computacionales y deben validarse experimentalmente.

### Contribuir

Consulta [CONTRIBUTING.md](CONTRIBUTING.md).

### Licencia

[Apache License 2.0](LICENSE).

### Créditos

- **Autor:** Iker Seoane Currás
- **Director del TFG:** Carlos Fernández Lozano
- **Institución:** Facultade de Informática, Universidade da Coruña
- **Motor de docking:** [AutoDock Vina](https://vina.scripps.edu/) (Scripps Research), dentro de la imagen Docker [`cafernandezlo/dock-tools`](https://hub.docker.com/r/cafernandezlo/dock-tools)
- **Visualización:** [3Dmol.js](https://3dmol.csb.pitt.edu/) · **Quimioinformática:** [RDKit](https://www.rdkit.org/)

---

<a name="english"></a>
## English

### What it is

RePo-SUDOE-AI is a web platform for running **molecular docking** experiments (protein–ligand binding prediction) from the browser, with no specialised software or manual file preparation. It targets **drug repurposing** and was built to make docking accessible to biomedical researchers in the SUDOE collaboration.

It is the Bachelor's thesis *"Development of an automated system for molecular docking from natural language using OpenAI API"* (BSc in Computer Engineering, University of A Coruña, February 2026).

> **Version 2.** The repository also contains a post-thesis modernisation (multi-provider AI, asynchronous jobs, WebSockets, Ollama, CI). Those parts are marked **v2** below. They are not part of what the thesis describes and evaluates.

### Features

- **Conversational mode.** Natural-language requests and questions, multi-stage intent classification, fuzzy matching against the local drug/gene database (70% threshold), automatic RCSB PDB download with caching, RDKit 3D ligand generation from SMILES, and automatic docking box.
- **Manual mode.** Drag-and-drop upload of your own receptor/ligand files (up to 50 MB), full control of AutoDock Vina parameters, and 3D preview before running.
- **Results.** AutoDock Vina runs in a short-lived Docker container per job. Affinity and RMSD are parsed per pose. The 3Dmol.js viewer supports pose switching and experiment history, and input/output files can be downloaded.
- **Accounts.** Email verification plus manual administrator approval, per-user chat history, English/Spanish UI, and light/dark mode.
- **v2.** Per-user AI provider (OpenAI, Anthropic, Google Gemini, or local Ollama) with the API key encrypted at rest. Chat-launched docking runs as Celery jobs, with WebSocket progress and polling as a fallback. GitHub Actions CI.

### Quick start

```bash
git clone https://github.com/isecu33/RePo-SUDOE-AI.git
cd RePo-SUDOE-AI
cp .env.example .env        # set SECRET_KEY, FIELD_ENCRYPTION_KEY, DB_PASSWORD (+ optional OPENAI_API_KEY)
cd frontend && npm install && npm run build && cd ..
docker pull cafernandezlo/dock-tools:v1.0
docker compose up -d --build
docker compose exec web python manage.py createsuperuser
# → http://localhost:8000
```

Migrations run automatically when the `web` container starts. Add `--profile production` to also start the Nginx reverse proxy. For local AI, run `docker exec repo-sudoe-ollama ollama pull llama3.1:8b` and pick `ollama` at `/accounts/settings/`.

### Credits

Author: **Iker Seoane Currás** · Supervisor: **Carlos Fernández Lozano** · University of A Coruña.

### License

[Apache License 2.0](LICENSE)
