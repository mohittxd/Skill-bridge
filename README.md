# SkillBridge

**Employee Skill Gap Analysis & Career Recommendation System**

SkillBridge is a full-stack web application that helps employees understand their skills, identify gaps against target roles, discover relevant learning resources, and explore real job opportunities. It includes a separate HR workflow for comparing employee proficiency ratings with role requirements.

Built with **React**, **Vite**, **FastAPI**, **SQLite**, and **Sentence Transformers**.

## Features

### Employee dashboard
- Register, sign in, and manage a personal profile.
- Upload text-based PDF or DOCX résumés and review extracted details before saving.
- Add and assess skills using a self-reported **0–5 proficiency scale**.
- Compare current skills with role requirements and review recommended courses.
- Discover career paths through the **ESCO** occupation and skills catalog.
- Search real vacancies from public job feeds and company job boards.
- Review estimated skill matches, missing skills, job details, and application links.

### HR dashboard
- Access an administrator-only dashboard.
- Compare sample employee skill ratings with target roles.
- Inspect proficiency gaps and recommended training.
- Use included fictional employee, role, and course datasets for demonstration.

### Job and career data
- **ESCO v1.2.1**: occupation profiles, essential/optional skills, and locally cached semantic embeddings for career recommendations.
- **O*NET**: separate occupation and proficiency-based skill-gap analysis.
- **Himalayas, Greenhouse, and Lever**: public job listings retrieved by the backend without API credentials. Coverage depends on each source; listings are not invented.

> **Important:** Skill matches and career compatibility scores are estimates, not hiring or qualification predictions. A résumé mention does not automatically establish skill proficiency.

## Technology stack

| Layer | Technology |
| --- | --- |
| Frontend | React, JavaScript, Vite, CSS |
| Backend | Python, FastAPI, Uvicorn, Pydantic |
| Database | SQLite |
| API requests | HTTPX |
| Authentication | Argon2 password hashing, server-side sessions, HTTP-only cookies |
| Career matching | ESCO, Sentence Transformers (\`all-MiniLM-L6-v2\`), NumPy |
| Skill-gap reference | O*NET and local CSV catalogs |
| Résumé parsing | pypdf, python-docx |
| Deployment | Render (backend web service and frontend static site) |

## Project structure

\`\`\`text
Skill-bridge/
├── backend/
│   ├── data/                     # Demo CSV files and locally generated catalogs
│   ├── main.py                   # FastAPI application
│   ├── job_search.py             # Job filtering, scoring, and ranking
│   ├── public_job_providers.py   # Himalayas / Greenhouse / Lever integrations
│   ├── career_recommendations.py # ESCO career matching
│   ├── download_esco_api.py      # ESCO source downloader
│   ├── import_esco.py            # ESCO SQLite importer
│   ├── setup_esco.py             # Catalog download / import / verification
│   ├── prepare_esco_embeddings.py
│   ├── import_onet.py
│   ├── resume_parser.py
│   ├── setup_admin.py
│   ├── requirements.txt
│   └── requirements-dev.txt
├── frontend/
│   ├── src/                      # React components and styles
│   ├── package.json
│   ├── package-lock.json
│   └── vite.config.js
├── .env.example
├── .gitignore
├── main.py                       # Root FastAPI entry point for Render
├── requirements.txt              # Root Python dependency reference
├── render-build.sh               # Render build and ESCO catalog preparation
└── README.md
\`\`\`

## Getting started

### Requirements

- **Python 3.11** recommended for consistent dependency installation.
- **Node.js** compatible with the installed Vite release, plus npm.
- Git and an internet connection for dependencies and public data downloads.

The project supports **Windows, macOS, and Linux**. Commands below are executed from the cloned project directory unless another location is specified.

### 1. Clone the project

\`\`\`bash
git clone https://github.com/mohittxd/Skill-bridge.git
cd Skill-bridge
\`\`\`

### 2. Set up the backend

Create a virtual environment in the \`backend\` directory:

\`\`\`bash
cd backend
python -m venv .venv
\`\`\`

Activate it:

**Windows (PowerShell)**

\`\`\`powershell
.\.venv\Scripts\Activate.ps1
\`\`\`

**macOS / Linux (bash or zsh)**

\`\`\`bash
source .venv/bin/activate
\`\`\`

Install backend dependencies:

\`\`\`bash
python -m pip install -r requirements.txt
\`\`\`

If your system uses \`python3\` or \`py\` instead of \`python\`, use that command when creating the virtual environment. After activation, \`python\` normally refers to the environment's interpreter.

For an initial HR administrator account, run:

\`\`\`bash
python setup_admin.py
\`\`\`

The setup prompts for administrator credentials; no default password is included.

Start the backend:

\`\`\`bash
python -m uvicorn main:app --reload --host 127.0.0.1 --port 8000
\`\`\`

The API runs at **http://127.0.0.1:8000**. Leave this terminal running.

### 3. Set up the frontend

Open another terminal at the project root:

\`\`\`bash
cd frontend
npm install
npm run dev
\`\`\`

Open **http://localhost:5173**. The development server proxies requests beginning with \`/api\` to FastAPI.

If the frontend is running on another port or hostname, adjust \`FRONTEND_ORIGIN\` and the Vite proxy settings as needed.

### 4. Add career catalog data (ESCO)

ESCO data is required for the **Career Recommendations** feature. It is separate from the live jobs API.

From \`backend/\`, with the virtual environment activated:

\`\`\`bash
python setup_esco.py
\`\`\`

This script checks the local catalog, downloads the project's configured ESCO release when needed, imports occupation–skill relationships, generates semantic embeddings, and checks readiness. It can take substantial time and memory on a first run. Restart FastAPI after completing the import.

For separate preparation steps:

\`\`\`bash
python download_esco_api.py --version 1.2.1 --destination data/esco-1.2.1
python import_esco.py --source-dir data/esco-1.2.1 --version 1.2.1 --device cpu
\`\`\`

You can also download the classification CSV package from [the official ESCO website](https://esco.ec.europa.eu/en/use-esco/download). The reference catalog contains **3,039 occupations**, **14,579 skills**, and **126,051 occupation–skill relationships**, with **17,618 cached embeddings**.

The project uses the local ESCO catalog for recommendations, not live vacancy data.

### 5. Optional: import O*NET data

O*NET powers the separate occupation-level skill-gap workflow.

From \`backend/\`:

\`\`\`bash
python import_onet.py
\`\`\`

The importer supports downloaded CSV files via its \`--source-dir\` option. See [O*NET database downloads](https://www.onetcenter.org/database.html) for the official source.

## How SkillBridge works

### Skill-gap analysis

The skill gap between a requirement and an assessed skill is:

\`\`\`text
gap = max(0, required level - current level)
\`\`\`

An **Unassessed** skill is distinguished from a skill explicitly rated \`0\`. The system uses local role requirements and recommends available courses based on recorded levels.

### Career recommendations

SkillBridge compares the employee's saved profile (confirmed skills, education, experience, and career interests) with ESCO occupations and their associated skills. The matching model uses the local \`all-MiniLM-L6-v2\` Sentence Transformer and cached ESCO vectors. These results are estimates rather than real job openings.

### Live jobs

The FastAPI backend requests public job postings from:

- [Himalayas](https://himalayas.app/jobs/api/search), for keyword-based remote vacancy searches.
- [Greenhouse](https://developers.greenhouse.io/job-board.html), for selected public company boards.
- [Lever](https://github.com/lever/postings-api), for selected public company posting feeds.

The backend normalizes and deduplicates listings, compares job titles and available skill information with the saved employee profile, applies saved filters, and sorts results. The frontend displays the genuine application URL and provider attribution.

**A successful API response does not guarantee matching jobs.** Providers may return no listings, or role, location, experience, and other filters may remove them. The dashboard includes counts to help explain empty searches. Uploaded résumé files are not sent to job providers.

## Configuration

Copy the example file if you want to customize local environment settings:

\`\`\`bash
cp .env.example .env
\`\`\`

On Windows, you can copy the file through File Explorer or PowerShell (\`Copy-Item .env.example .env\`). Keep \`.env\` out of Git.

| Variable | Purpose |
| --- | --- |
| \`FRONTEND_ORIGIN\` | Exact permitted frontend origin; defaults to \`http://localhost:5173\` |
| \`DATABASE_PATH\` | SQLite database location; defaults to \`backend/skill_gap.db\` |
| \`SESSION_COOKIE_SECURE\` | Set \`true\` behind HTTPS; \`false\` for local HTTP |
| \`SESSION_TTL_HOURS\` | Server-side session lifetime |
| \`GREENHOUSE_BOARD_TOKENS\` | Comma-separated Greenhouse board identifiers |
| \`LEVER_SITE_NAMES\` | Comma-separated Lever site identifiers |
| \`VITE_API_PROXY_TARGET\` | Backend target for Vite development proxy |
| \`VITE_DEV_HOST\` | Development server host |
| \`APP_ENV\` | Use \`development\` to enable extra diagnostics |

The backend reads environment values from the project root and \`backend/.env\`. The frontend's Vite configuration reads development proxy settings from the project root. Production frontend API settings are handled separately through the build environment.

## Deployment on Render

The repository includes the files needed by the existing Render deployment:

| Render service | Configuration |
| --- | --- |
| Backend | Python web service |
| Backend build command | \`bash render-build.sh\` |
| Backend start command | \`uvicorn main:app --host 0.0.0.0 --port $PORT\` |
| Frontend | Vite static site |
| Frontend build | Install npm dependencies and run \`npm run build\` |
| Frontend environment | \`VITE_API_BASE_URL\` must point to the HTTPS backend |
| Backend environment | \`FRONTEND_ORIGIN\` must match the HTTPS frontend; \`SESSION_COOKIE_SECURE=true\` |

The backend build script installs dependencies, downloads/imports ESCO data if required, computes its embeddings, and bundles the catalog into the deployed application. Its initial build may be resource-intensive.

**Production storage limitation:** By default, employee accounts, sessions, and profiles are stored in a local SQLite database. Render free web-service filesystems are ephemeral; runtime data may be lost after restarts or deployments. A persistent database or durable storage design is required before using this as a reliable long-term hosted application. The bundled ESCO catalog does **not** make user accounts persistent.

Current deployment URLs (availability may change):

- **Frontend:** https://skill-bridge-frontend-l0ld.onrender.com
- **Backend health:** https://skill-bridge-ytx2.onrender.com/api/health
- **ESCO readiness:** https://skill-bridge-ytx2.onrender.com/api/catalog-status

The FastAPI root path \`/\` is not a website page; use \`/api/health\` to check the backend.

## API endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | \`/api/health\` | Backend health |
| GET | \`/api/catalog-status\` | ESCO catalog readiness |
| POST | \`/api/auth/register\` | Employee registration |
| POST | \`/api/auth/login\` | Account login |
| GET | \`/api/auth/me\` | Current session |
| POST | \`/api/auth/logout\` | Logout |
| GET / PUT | \`/api/profile\` | Saved employee profile |
| POST | \`/api/resume/parse\` | Parse a PDF or DOCX résumé |
| GET / PUT | \`/api/job-preferences\` | Employee job-search preferences |
| GET | \`/api/career-recommendations\` | Authenticated ESCO recommendations |
| GET | \`/api/jobs\` | Authenticated live job search |
| GET | \`/api/my-analysis\` | Employee skill-gap analysis |
| GET | \`/api/employees\` | HR admin employee list |
| GET | \`/api/analysis\` | HR admin role comparison |

Most endpoints require an authenticated session; some are restricted to employees or administrators.

## Testing

With the backend environment activated, run from \`backend/\`:

\`\`\`bash
python -m pip install -r requirements-dev.txt
python -m unittest discover -v
\`\`\`

Build the frontend from \`frontend/\`:

\`\`\`bash
npm run build
\`\`\`

These checks validate the application code and frontend build; they do not independently verify that external job providers are responding in production.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Website cannot reach the API | Confirm FastAPI is running and the development proxy or \`VITE_API_BASE_URL\` points to the correct backend |
| Login fails on a hosted instance after restart | Check whether the SQLite database was lost on ephemeral storage |
| Login cookie is rejected | Verify \`FRONTEND_ORIGIN\`, HTTPS, and \`SESSION_COOKIE_SECURE\` |
| Career recommendations are unavailable | Run \`python setup_esco.py\` locally or verify \`/api/catalog-status\` after deployment |
| Live jobs return no results | Check provider warnings and provider/role/filter counts; broaden role or location preferences |
| Providers return errors | Inspect backend logs, upstream availability, and provider rate limits |
| Backend root \`/\` returns 404 | This is expected; the API is served under \`/api\` |

## Data sources and attribution

- **ESCO v1.2.1** — European Commission, [download and documentation](https://esco.ec.europa.eu/en/use-esco/download). Occupation/skill relationships and identifiers are preserved for local matching.
- **O*NET 31.0 Database** — U.S. Department of Labor / Employment and Training Administration, [official database](https://www.onetcenter.org/database.html). O*NET data is used under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); this project applies its own skill normalization and scoring. USDOL/ETA has not endorsed or tested the project's modifications.
- **Public job feeds** — Himalayas, Greenhouse and Lever; availability and terms are controlled by each provider.

## Project status

SkillBridge is a student project intended for learning and demonstration. It includes real API integrations and functional role-matching logic, but production-grade persistence, provider availability, and live deployment behavior require separate verification.

---

**SkillBridge — Analyze skills. Explore career paths. Discover opportunities.**
