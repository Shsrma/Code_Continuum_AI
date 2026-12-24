# Code Continuum AI

A platform that aims to help teams understand and keep maintaining a codebase after its original developers have moved on. It is a work in progress: the foundation, accounts and project management are built, and the code-analysis and AI features are planned.

## What works today

- **Accounts:** register, log in and view your profile, with hashed passwords and JWT tokens
- **Projects:** create, list, view and delete projects through the API and the web dashboard
- **Health check:** the dashboard shows whether the API is reachable

## Planned

Repository import, static code analysis, AI questions and answers over a codebase, test and documentation generation, and continuity reports. See [PROGRESS.md](code-continuum-ai/PROGRESS.md) for the status of each phase.

## Tech stack

| Part | Built with |
|---|---|
| API | Python, FastAPI, SQLAlchemy |
| Web | React, TypeScript, Vite, Tailwind CSS |
| Database | PostgreSQL with pgvector, or SQLite for local development |
| Tests | Pytest |

## Run it locally

You need Python 3.11+ and Node.js 18+.

**API**

```bash
cd code-continuum-ai/services/api
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

The API docs open at http://localhost:8000/api/v1/docs.

**Web dashboard**, in a second terminal:

```bash
cd code-continuum-ai/apps/web
npm install
npm run dev
```

Then open http://localhost:5173.

## Run the tests

```bash
cd code-continuum-ai/services/api
pytest
```

## Project layout

```
code-continuum-ai/
  apps/web/       React dashboard
  services/api/   FastAPI service and its tests
  docs/           Product, architecture and security specifications
```

## License

[MIT](LICENSE)
