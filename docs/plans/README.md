# Wallet API: a FastAPI course built on one project

You'll build the Wallet API from [`docs/prds/init.md`](../prds/init.md) one lesson at a time. Each lesson is a single file you can finish in one sitting (1–4 hours). Do them in order, because each lesson builds on the code from the one before.

I won't hand you full solutions. You'll get the concepts, the official docs to read, a task list, hints for when you're stuck, and a "Done when" list you can check yourself against. Writing the code yourself is how the material sticks.

## How to use a lesson

Every lesson has the same eight parts:

1. **Goal**: what you'll be able to do by the end.
2. **Read first**: official docs. Read them *before* you write code. Skimming is fine, but read the code samples.
3. **Concepts**: my explanation, with frontend comparisons where they help.
4. **Tasks**: what to build, step by step.
5. **Hints**: open these only when you're stuck.
6. **Done when**: checks you can run. From lesson 02 on, this always includes "`pytest` passes". If a check fails, the lesson isn't finished.
7. **Review questions**: answer them in your head (or in a PR description) before you move on.
8. **Ready for review**: what to commit, and what a reviewer should look at first. PRD section 8 asks for a review after every assignment, so ask for one here.

You write tests from lesson 02 onward, and CI runs them on every push. You never "add tests at the end".

## Order

| # | Lesson | PRD phase |
| --- | --- | --- |
| 00 | [Setup](00-setup.md) | – |
| 01 | [FastAPI basics](01-fastapi-basics.md) | 1 |
| 02 | [Category API (in memory)](02-category-api-in-memory.md) ⭐ first milestone | 1 |
| 03 | [Transactions (in memory)](03-transactions-in-memory.md) | 1 |
| 04 | [Docker + PostgreSQL](04-docker-postgres.md) | 2 |
| 05 | [Configuration](05-config.md) | 2 / 6 |
| 06 | [SQLAlchemy models + sessions](06-sqlalchemy-models.md) | 2 |
| 07 | [Alembic migrations](07-alembic.md) | 2 |
| 08 | [Architecture: routers, services, repositories](08-architecture.md) | 3 |
| 09 | [Authentication + ownership](09-auth.md) | 4 |
| 10 | [Pagination, filtering, sorting](10-advanced-queries.md) | 5 |
| 11 | [Financial reports](11-reports.md) | 5 |
| 11b | [Budgets](11b-budgets.md) (optional, PRD "advanced") | 5 |
| 12 | [Testing in depth](12-testing.md) | 6 |
| 13 | [Production: Docker, logging, CI](13-production.md) | 6 |
| 14 | [Final checklist + next steps](14-checklist.md) | – |

## Decisions made for you (and why)

| Decision | Why |
| --- | --- |
| All backend code lives in `backend/`, with the Python package in `backend/app/` | The repo already has `backend/` and `frontend/`. |
| `pip` + `requirements.txt`, plus a `requirements-dev.txt` for dev tools | It's already in the repo and it's the simplest choice. Once you're comfortable, `uv` is a good upgrade. |
| SQLAlchemy 2.0 **sync** with the `psycopg` 3 driver | Easier to learn and debug. FastAPI runs sync endpoints in a thread pool, so you don't lose correctness. Async is an optional upgrade (lesson 14). |
| `routers → services → repositories → models` | Each layer has one job, and you can test each layer on its own (lesson 08). |
| Money is `Decimal` in Python and `NUMERIC(12, 2)` in Postgres | Floats can't represent `0.1` exactly, and money must be exact. |
| `transaction_date` is a `Date`, not a `DateTime` (a change from the PRD) | People log expenses by day. A date-time makes monthly reports depend on time zones. `created_at` stays a time-zone-aware date-time. |
| Categories have no income/expense kind | It keeps the model simple. Enforcing a kind is an optional exercise in lesson 08. |
| `pwdlib[argon2]` + `PyJWT` | This is what the current FastAPI docs use. `passlib` and `python-jose` are unmaintained. |

## Where you'll end up

```
backend/
├── app/
│   ├── main.py              # create the app, add routers, add exception handlers
│   ├── core/
│   │   ├── config.py        # Settings (pydantic-settings)
│   │   ├── security.py      # hashing + JWT
│   │   ├── logging.py
│   │   └── exceptions.py    # domain errors (NotFound, Conflict, ...)
│   ├── db/
│   │   ├── base.py          # DeclarativeBase
│   │   └── session.py       # engine, SessionLocal, get_db
│   ├── models/              # SQLAlchemy models (DB shape)
│   ├── schemas/             # Pydantic models (API shape)
│   ├── repositories/        # SQL queries only
│   ├── services/            # business rules
│   ├── api/
│   │   ├── deps.py          # shared dependencies (db, current_user)
│   │   └── routers/         # auth, users, categories, transactions, reports
├── alembic/                 # migrations
├── alembic.ini
├── tests/
├── Dockerfile
├── requirements.txt
├── requirements-dev.txt
├── pyproject.toml           # ruff + pytest config
└── .env.example
docker-compose.yml           # at the repo root: db (+ api in lesson 13)
.github/workflows/ci.yml
```

Don't create this whole tree on day one. Each lesson adds only the parts it needs.

## Bookmarks you'll use the whole time

- FastAPI tutorial: https://fastapi.tiangolo.com/tutorial/
- SQLAlchemy 2.0 unified tutorial: https://docs.sqlalchemy.org/en/20/tutorial/index.html
- Pydantic v2 concepts: https://docs.pydantic.dev/latest/concepts/models/
- HTTP status codes (MDN): https://developer.mozilla.org/en-US/docs/Web/HTTP/Status
