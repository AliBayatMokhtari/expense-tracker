# 00 · Setup

## Goal
You'll have a running "hello world" FastAPI app in `backend/`, a virtual environment, a linter, and a clean repo layout.

## Read first
- Virtual environments (FastAPI docs): https://fastapi.tiangolo.com/virtual-environments/
- First steps: https://fastapi.tiangolo.com/tutorial/first-steps/
- FastAPI CLI (`fastapi dev` / `fastapi run`): https://fastapi.tiangolo.com/fastapi-cli/
- Ruff (linter + formatter): https://docs.astral.sh/ruff/tutorial/
- Python's `.gitignore` template: https://github.com/github/gitignore/blob/main/Python.gitignore

## Concepts
- **A venv is like `node_modules`, but for the interpreter too.** It isolates packages for each project. You activate it per shell (`source .venv/bin/activate`). Never commit it.
- **`requirements.txt` works like a lockfile.** Yours is already a full `pip freeze`. Keep runtime deps there and put dev-only tools (pytest, ruff) in `requirements-dev.txt`, so the production Docker image stays small.
- **ASGI and uvicorn.** FastAPI is the app and uvicorn is the server, the same way Express is the app and Node's `http` module is the server. `fastapi dev` wraps uvicorn with auto-reload. `fastapi run` is the production mode with no reload.
- **Swagger is free.** FastAPI generates OpenAPI from your type hints. `/docs` (Swagger UI) and `/redoc` are your Postman for the whole course.

## Tasks
1. In `backend/`, create a venv with Python 3.13 and run `pip install -r requirements.txt`.
2. Create `backend/requirements-dev.txt` that starts with `-r requirements.txt` and then lists `pytest` and `ruff`. Install it.
3. Create `backend/app/__init__.py` (empty) and `backend/app/main.py` with `app = FastAPI(title="Wallet API")` and a `GET /health` endpoint that returns `{"status": "ok"}`.
4. From `backend/`, run `fastapi dev app/main.py` and open http://127.0.0.1:8000/docs.
5. Add a root `.gitignore` (start from GitHub's Python template). Make sure it covers `.venv/`, `__pycache__/`, `.env`, `.pytest_cache/`, and `.ruff_cache/`.
6. Create `backend/pyproject.toml` with just a `[tool.ruff]` section (`line-length = 100`, `target-version = "py313"`, and lint rules `["E", "F", "I", "B", "UP"]`). Run `ruff check .` and `ruff format .`.
7. Create `backend/.env.example`. Leave it empty for now; lesson 05 fills it in. It documents the env vars you need. The real `.env` is never committed.

## Hints
<details><summary>`fastapi dev` can't find the app</summary>
Run it from `backend/` and pass the path: `fastapi dev app/main.py`. The CLI looks for a variable named `app`.
</details>
<details><summary>Do I need a `pyproject.toml` if I use requirements.txt?</summary>
You don't need it to install packages. Here it only holds tool config (ruff now, pytest later). It works like an `.eslintrc` / `jest.config` that lives in one file.
</details>

## Done when
- `curl localhost:8000/health` returns `{"status":"ok"}`.
- `/docs` shows the health endpoint.
- `ruff check .` passes.
- `git status` shows no `.venv` or `__pycache__`.

## Review questions
- Why does the dev tooling go in a separate requirements file?
- What's the difference between `fastapi dev` and `fastapi run`, and which one goes in Docker?

## Ready for review
- Commit: `lesson 00: project setup`.
- Reviewer looks at: `.gitignore` coverage, that `.env.example` exists and `.env` doesn't, and the split between `requirements.txt` and `requirements-dev.txt`.
