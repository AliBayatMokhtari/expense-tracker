# 14 · Final checklist + next steps

## Goal
You'll confirm the API is production ready and choose what to learn next.

## Read first
- OWASP API Security Top 10 (2023): https://owasp.org/API-Security/editions/2023/en/0x11-t10/
- FastAPI deployment overview: https://fastapi.tiangolo.com/deployment/
- The Twelve-Factor App: https://12factor.net/

## Production-readiness checklist

### API and correctness
- [ ] Every PRD endpoint exists (section 4), plus `GET /categories/{id}`, `PATCH /users/me`, `POST /users/me/password`, and `/reports/by-category`.
- [ ] `/reports/monthly` supports `?year` and an optional `?month`.
- [ ] Budgets (lesson 11b), if you did it: CRUD plus `/reports/budgets`.
- [ ] Correct status codes: 201 create, 204 delete, 400, 401, 404, 409, 422.
- [ ] Money is `Decimal` end to end and `NUMERIC(12,2)` in the DB.
- [ ] `transaction_date` is a `Date`. `created_at` is a time-zone-aware UTC date-time.
- [ ] Deleting a category that's in use returns 409. Reassign-and-delete is atomic.
- [ ] List endpoints are paginated with a capped `limit`.

### Security
- [ ] Passwords are hashed with argon2. No hashes in any response.
- [ ] Every query on user data filters by `user_id` (BOLA), and there's a parametrized test that proves it.
- [ ] The JWT secret comes from env, is long and random, and has a short expiry.
- [ ] Login errors don't reveal whether the email exists.
- [ ] Changing the password requires the current password. `PATCH /users/me` can't change the password.
- [ ] CORS is an explicit allow-list.
- [ ] No secrets in git (`git log -p | grep -i secret` is clean). `.env.example` contains only dummy values.
- [ ] The container runs as non-root.

### Data
- [ ] The schema comes only from Alembic. `alembic check` is clean.
- [ ] Constraints live in the DB: unique per user, foreign keys, a check on budget month.
- [ ] Indexes support the main queries (checked with `EXPLAIN`).
- [ ] Multi-step writes are atomic.

### Operations
- [ ] Config comes only from env, validated at startup.
- [ ] Logs go to stdout, include a request id, and contain no sensitive data.
- [ ] Health and readiness endpoints exist.
- [ ] Migrations run as a separate step.
- [ ] CI runs lint, tests against Postgres, and a Docker build on every PR.
- [ ] Tests are isolated (rollback per test), pass in random order, and include the ownership matrix.
- [ ] A clean clone runs with `docker compose up --build`.

## Next steps (pick one at a time)
| Topic | Why | Start here |
| --- | --- | --- |
| Refresh tokens + logout | Short access tokens without re-login, and revoking old tokens after a password change | https://auth0.com/docs/secure/tokens/refresh-tokens |
| Rate limiting on `/auth/login` | Brute-force protection | https://slowapi.readthedocs.io/ |
| Async SQLAlchemy + asyncpg | Higher concurrency for I/O-heavy loads | https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html |
| Keyset pagination | Fast deep paging | https://use-the-index-luke.com/no-offset |
| Observability (OpenTelemetry, Sentry) | Traces and error tracking (both are already in your requirements) | https://opentelemetry.io/docs/languages/python/ |
| Background jobs (monthly email report) | Work outside the request | https://fastapi.tiangolo.com/tutorial/background-tasks/ |
| `uv` for dependency management | Faster installs, a real lockfile | https://docs.astral.sh/uv/ |
| Deploy (Fly.io / Railway / a VPS) | Real production | https://fastapi.tiangolo.com/deployment/ |

## Final review question
If a new developer joined tomorrow, could they clone the repo, read the README, and have the API plus tests running in 10 minutes? If not, fix that first.

## Ready for review
- Open one final PR, or tag a release (`v1.0.0`), with this checklist pasted into the description and every box ticked or explained.
- Reviewer looks at: the whole repo from a clean clone, following only the README.
