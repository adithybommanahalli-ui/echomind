# EchoMind

EchoMind is an organizational memory project with a FastAPI service for incidents, queries and analytics, plus a Next.js dashboard. Both applications share the repository root.

## Illustrated walkthrough

[![Query incident memory through the API](docs/walkthrough.gif)](https://raw.githubusercontent.com/adithybommanahalli-ui/echomind/main/docs/walkthrough.mp4)

[Download the 12-second video with sound (MP4)](https://raw.githubusercontent.com/adithybommanahalli-ui/echomind/main/docs/walkthrough.mp4)

## Start the API

Run MongoDB locally or configure a separate development database. From the repository root, create a Python virtual environment with `python -m venv .venv`. Activate it with `.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` in Bash on macOS or Linux.

1. Run `python -m pip install -r requirements.txt`.
2. Copy `.env.example` to `.env`. Set `MONGODB_URL`, `MONGODB_DB` and a private `JWT_SECRET`. Configure `GROQ_API_KEY` and `HINDSIGHT_API_KEY` for the external services.
3. To load the demo user and incidents, run `python -m seed.seed_data` against the development database.
4. Run `python -m uvicorn app.main:app --reload --port 8000` and open the [interactive API docs](http://localhost:8000/docs).

## Preview the dashboard

With Node.js and pnpm installed, open a second terminal in the same directory.

```sh
pnpm install
pnpm dev
```

Open [localhost:3000](http://localhost:3000/). The [home page](app/page.tsx) imports [sample records](lib/sample-data.ts), so use the API docs to check live database responses.

## Health check

```bash
curl http://localhost:8000/api/health
```

## Demo login

Use the local administrator account created by the seed script. Keep demo accounts in the development database and set a unique password before sharing an instance.

## Key endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/health` | Health check |
| POST | `/api/auth/login` | JWT login |
| GET | `/api/incidents` | List incidents |
| POST | `/api/query` | Query organizational memory |
| GET | `/api/analytics/summary` | Routing & cost analytics |
| GET | `/api/memory/graph` | Knowledge graph |

All responses: `{ success, message, data, metadata }` with camelCase fields in `data`.

## Stack

- FastAPI + Motor (async MongoDB)
- Groq (LLM) + cascadeflow (routing)
- Hindsight (persistent memory, with MongoDB fallback)

## Author

Aditya Basavaraj
