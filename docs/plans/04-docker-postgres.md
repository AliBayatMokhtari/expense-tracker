# 04 · Docker + PostgreSQL

## Goal
You'll have PostgreSQL running locally in Docker Compose, keeping its data across restarts, and you'll be able to connect to it from your shell and from Python.

## Read first
- Docker Compose quickstart: https://docs.docker.com/compose/gettingstarted/
- Compose file reference (services, volumes, healthcheck): https://docs.docker.com/reference/compose-file/services/
- Control startup order with healthchecks: https://docs.docker.com/compose/how-tos/startup-order/
- Official Postgres image (env vars, init scripts): https://hub.docker.com/_/postgres
- Postgres tutorial (basics): https://www.postgresql.org/docs/current/tutorial.html
- psql cheat sheet: https://www.postgresql.org/docs/current/app-psql.html

## Concepts
- **Only the infrastructure goes in Docker for now.** Run Postgres in Docker and the API on your machine with `fastapi dev` (fast reload, easy debugging). In lesson 13 the API joins Compose too.
- **Named volume = persistent data.** Without a volume, `docker compose down` wipes your database. `docker compose down -v` deletes the volume on purpose. Remember that flag: it's your "reset the DB" button.
- **Healthcheck.** `pg_isready` tells Compose when Postgres actually accepts connections, not just when the container started. The API container depends on it later.
- **Credentials come from env, never hard-coded.** Compose reads a `.env` file next to `docker-compose.yml` automatically. Use `${POSTGRES_PASSWORD}` in the compose file.
- **Connection URL format:** `postgresql+psycopg://user:password@host:5432/dbname`. The `+psycopg` part tells SQLAlchemy to use the psycopg 3 driver.
- **Two databases:** `wallet` for dev, and `wallet_test` for tests (lesson 12). You can create the second one with an init script in `/docker-entrypoint-initdb.d/`. That script only runs on the very first start, when the volume is empty.

## Tasks
1. Create `docker-compose.yml` at the repo root with one service, `db`:
   - image `postgres:17-alpine`
   - env `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` taken from `.env`
   - port `5432:5432`
   - named volume `pgdata:/var/lib/postgresql/data`
   - a healthcheck running `pg_isready -U $${POSTGRES_USER}` (the double `$$` escapes Compose interpolation), with an interval and retries
2. Create a root `.env` (git-ignored) and a root `.env.example` (committed) with the three POSTGRES_* vars.
3. Add `docker/postgres/init.sql` that runs `CREATE DATABASE wallet_test;` and mount it into `/docker-entrypoint-initdb.d/`.
4. Run `docker compose up -d`, then `docker compose ps` (it should say *healthy*), then `docker compose exec db psql -U <user> -d wallet` and try `\l`, `\dt`, `\q`.
5. Add `psycopg[binary]` and `sqlalchemy` to `backend/requirements.txt` and install them. (`[binary]` is fine for dev and slim Docker images. See the psycopg install docs: https://www.psycopg.org/psycopg3/docs/basic/install.html)

## Hints
<details><summary>Port 5432 already in use</summary>
You have a local Postgres running. Stop it, or map `5433:5432` and use port 5433 in your URL.
</details>
<details><summary>The init script didn't run</summary>
It only runs when the volume is empty. Run `docker compose down -v && docker compose up -d`.
</details>

## Done when
- `docker compose ps` shows `db` as healthy.
- `\l` in psql lists both `wallet` and `wallet_test`.
- Running `docker compose down` and then `up` keeps your data. Running `down -v` wipes it.

## Review questions
- Why expose port 5432 in dev? Would you expose it in production?
- What's the difference between a bind mount and a named volume?
- Why does the compose file use variables instead of literal passwords?

## Ready for review
- Commit: `lesson 04: postgres in docker compose`. `pytest` is still green, because the app doesn't use the DB yet.
- Reviewer looks at:
  - no literal passwords in `docker-compose.yml`
  - the healthcheck
  - the named volume
  - that `.env` is ignored and `.env.example` is committed
