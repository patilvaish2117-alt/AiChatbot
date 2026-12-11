# AI Research Assistant

A full-stack research assistant built with FastAPI and React. Submit a topic and watch a three-step agent pipeline (Researcher, Analyst, and Writer) run in real time over Server-Sent Events (SSE). The final report is rendered as Markdown.

The app works in demo mode without an API key. Set an OpenRouter key on the backend to generate responses with a live model.

## Features

- Real-time agent status updates over SSE
- Markdown research report output
- Demo mode without external API credentials
- Optional OpenRouter integration
- Configurable backend URL and CORS origins

## Project layout

```text
backend/
  main.py              FastAPI app and agent pipeline
  requirements.txt     Python dependencies
frontend/
  src/                 React application and components
  package.json         Frontend dependencies and scripts
  package-lock.json    Locked frontend dependency versions
  vite.config.js       Vite configuration
render.yaml            Render Blueprint for the API and static frontend
```

## Run locally

Requirements: Python 3.10+ and Node.js 20.19+ or 22.12+.

### Backend

```bash
cd backend
python -m venv .venv
# macOS/Linux:
source .venv/bin/activate
# Windows PowerShell:
# .venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Optionally create `backend/.env` and add `OPENROUTER_API_KEY` there. This file is ignored by Git. Without a key, the app uses demo responses.

```bash
uvicorn main:app --reload --port 8000
```

The backend health endpoint is available at `http://localhost:8000/health`.

### Frontend

In a second terminal:

```bash
cd frontend
npm ci
npm run dev
```

Open `http://localhost:5173`. The frontend defaults to `http://localhost:8000`. To use a different backend URL, set `VITE_API_URL` in `frontend/.env.local`, for example:

```dotenv
VITE_API_URL=https://your-api.example.com
```

`VITE_` variables are embedded in the browser build. Use this variable only for the public backend URL; never put API keys or other secrets in frontend environment variables.

## Environment variables

| Variable | Used by | Purpose | Default |
| --- | --- | --- | --- |
| `OPENROUTER_API_KEY` | Backend | Enables live model responses | Demo mode when unset |
| `ALLOWED_ORIGINS` | Backend | Comma-separated allowed browser origins | Local Vite origins |
| `VITE_API_URL` | Frontend | Backend base URL, without a trailing slash | `http://localhost:8000` |

Keep real credentials in local environment files or deployment settings. Do not commit them. The root `.gitignore` excludes `.env` files while allowing safe `.env.example` templates.

## Deploy to Render

The root `render.yaml` defines two services: a FastAPI web service and a static frontend. In Render, create a Blueprint from this GitHub repository and use the included configuration.

During the initial Blueprint setup:

- Set `ALLOWED_ORIGINS` to the frontend's exact HTTPS origin, such as `https://ai-research-assistant-frontend.onrender.com`. Use a comma-separated list for multiple origins; do not include a path or trailing slash.
- `OPENROUTER_API_KEY` is optional. Leave it unset for demo mode, or enter it as a Render environment variable for live responses. Do not add it to GitHub.

The frontend's `VITE_API_URL` is wired to the API service's Render URL and used at build time. If you later change the frontend domain, update `ALLOWED_ORIGINS` on the API service in Render and redeploy it.

The API service installs `backend/requirements.txt`, starts Uvicorn on Render's `$PORT`, and uses `/health` for health checks. To deploy manually instead of using the Blueprint, create a Python web service with root directory `backend`, build command `pip install -r requirements.txt`, and start command `uvicorn main:app --host 0.0.0.0 --port $PORT`. Set `ALLOWED_ORIGINS` and, optionally, `OPENROUTER_API_KEY` in the Render dashboard.

## Build the frontend

From `frontend/`:

```bash
npm ci
npm run build
```

The generated static site is in `frontend/dist/`.
