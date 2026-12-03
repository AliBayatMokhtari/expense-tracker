# 13 · Production: Docker, logging, errors, CI

## Goal
You'll have a Docker image of the API that's small, secure, and configured through env vars, plus a full Compose stack, structured logs, consistent errors, and CI that runs lint and tests on every push. This finishes PRD Phase 6.

## Read first
- FastAPI in containers: https://fastapi.tiangolo.com/deployment/docker/
- Deployment concepts (workers, restarts, migrations): https://fastapi.tiangolo.com/deployment/concepts/
- Dockerfile best practices: https://docs.docker.com/build/building/best-practices/
- Multi-stage builds: https://docs.docker.com/build/building/multi-stage/
- `.dockerignore`: https://docs.docker.com/build/concepts/context/#dockerignore-files
- CORS in FastAPI: https://fastapi.tiangolo.com/tutorial/cors/
- Python logging HOWTO: https://docs.python.org/3/howto/logging.html
- Lifespan events: https://fastapi.tiangolo.com/advanced/events/
- GitHub Actions for Python: https://docs.github.com/en/actions/use-cases-and-examples/building-and-testing/building-and-testing-python
- Postgres service containers in Actions: https://docs.github.com/en/actions/use-cases-and-examples/using-containerized-services/creating-postgresql-service-containers

## Concepts
- **Image:**
  - `python:3.13-slim` base
  - copy `requirements.txt` *first* and install it (this layer gets cached), *then* copy the code
  - `PYTHONDONTWRITEBYTECODE=1` and `PYTHONUNBUFFERED=1`
  - run as a **non-root user**
  - `CMD ["fastapi", "run", "app/main.py", "--port", "8000"]`
  - no dev deps, no `.env`, and no tests in the image (use `.dockerignore`)

  A multi-stage build (build wheels in one stage, copy them into a clean one) is a nice-to-have with `psycopg[binary]`. Do it as an exercise.
- **Workers.** One process per container is the modern default, and the orchestrator scales containers. `fastapi run --workers N` exists if you deploy to a single VM.
- **Migrations are a deploy step, not app startup.** In Compose, use a one-off `migrate` service (`alembic upgrade head`) that the `api` depends on with `condition: service_completed_successfully`. Running migrations inside every replica's startup causes races.
- **Healthchecks:** `/health` (the process is up) and optionally `/health/ready` (it can reach the DB with `SELECT 1`). Compose and load balancers use them.
- **Logging:**
  - configure once at startup (`core/logging.py`) and log to **stdout**, where the platform collects it
  - use structured key=value or JSON logs in production
  - a middleware that logs method, path, status, duration, and a request id (also return it as an `X-Request-ID` header)
  - never log passwords, tokens, or full request bodies
- **Errors:**
  - a catch-all `Exception` handler logs the stack trace and returns a generic 500 `{"detail": "Internal server error"}`, with no stack trace sent to clients
  - keep the domain-error handlers from lesson 08
  - in production, disable `/docs` or keep it, but decide on purpose (`docs_url=None` when `environment == "production"`)
- **CORS.** Allow only the origins in `settings.cors_origins`. Never use `["*"]` together with credentials.
- **CI: extend, don't rewrite.** You've had `ruff` + `pytest` in CI since lesson 02. Now finish it:
  - a Postgres 17 service container with a healthcheck, if you haven't added one yet (lesson 06 left this optional)
  - the test `DATABASE_URL` and a dummy JWT secret in the workflow's `env:`
  - a second job that runs `docker build` on `backend/`, so a broken Dockerfile fails the PR
  - pip caching (`actions/setup-python` with `cache: pip`) to keep it fast

## Tasks
1. Create `backend/.dockerignore` (`.venv`, `__pycache__`, `.env`, `tests`, `.pytest_cache`, `.git`).
2. Create `backend/Dockerfile` following the concepts above, with a non-root user.
3. Extend the root `docker-compose.yml`:
   - `migrate` service (same image, command `alembic upgrade head`, depends on `db` being healthy)
   - `api` service (depends on `migrate` completing, gets env from `env_file`, port 8000, has a healthcheck)
   - inside Compose, `DATABASE_URL` uses host `db`, not `localhost`
4. Create `core/logging.py` with the request-logging middleware and request-id header.
5. Add the catch-all exception handler, CORS middleware, and environment-based docs toggling in `main.py`.
6. Add the `/health/ready` DB check.
7. Extend `.github/workflows/ci.yml`: a Postgres service (if it's missing), pip caching, and a `docker build` job.
8. Add tests for the new behavior: `/health` and `/health/ready` return 200; an unhandled error returns the generic 500 body (use a test-only route, or monkeypatch a service to raise); responses carry `X-Request-ID`.
9. Run `docker compose up --build` from a clean clone and run through the whole API in `/docs`.

## Hints
<details><summary>Non-root user in slim images</summary>
`RUN useradd --create-home --uid 1000 app` and then `USER app`, before `CMD`.
</details>
<details><summary>`connection refused` to the DB from the api container</summary>
You're using `localhost`. Inside Compose, the host is the service name: `db`.
</details>
<details><summary>Image is huge</summary>
Check `.dockerignore`, use `--no-cache-dir` on pip, and use the slim base, not the full one.
</details>

## Done when
- `docker compose down -v && docker compose up --build` gives a working API with migrated tables and no manual steps.
- `docker compose exec api whoami` prints a non-root user.
- The image is under ~250 MB (`docker images`).
- Forcing an unhandled exception returns a generic 500 to the client and a full stack trace in `docker compose logs api`.
- CI is green on a PR, with lint, tests against Postgres, and the Docker build. A deliberately failing test, or a broken Dockerfile, turns it red.

## Review questions
- Why copy `requirements.txt` before the source code?
- Why is running migrations at app startup risky with three replicas?
- What would you log for a failed login, and what must you never log?

## Ready for review
- Commit: `lesson 13: production docker, logging, ci`. CI is green.
- Reviewer looks at:
  - Dockerfile layer order and the non-root user
  - `.dockerignore`
  - migrations as a separate Compose step
  - no secrets in the image (`docker history`)
  - log lines contain no tokens or passwords
  - the catch-all handler hides the stack trace from clients
  - the CORS allow-list
  - the CI workflow
