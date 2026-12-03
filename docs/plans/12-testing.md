# 12 · Testing in depth

You've written tests since lesson 02, so this lesson isn't "add tests". It makes the suite you already have **fast, isolated, and systematic**, and it closes the gaps that matter most in a money app.

## Goal
You'll have a test suite that runs against a real Postgres test database, rolls each test back instead of deleting rows, builds test data with factories, and proves ownership on every endpoint.

## Read first
- pytest fixtures (scope, yield, conftest, factories as fixtures): https://docs.pytest.org/en/stable/how-to/fixtures.html
- Parametrize: https://docs.pytest.org/en/stable/how-to/parametrize.html
- Overriding dependencies in tests: https://fastapi.tiangolo.com/advanced/testing-dependencies/
- SQLAlchemy: joining a session into an external transaction (the rollback-per-test pattern): https://docs.sqlalchemy.org/en/20/orm/session_transaction.html#joining-a-session-into-an-external-transaction-such-as-for-test-suites
- pytest-cov: https://pytest-cov.readthedocs.io/en/latest/

## Concepts
- **Where you are now.** Your tests go through HTTP against `wallet_test`, and an autouse fixture deletes rows between tests (lesson 06). That works, but it gets slower with every table. It's also easy to forget a table, which makes tests leak into each other.
- **Integration over mocks.** Keep testing through HTTP against a real Postgres, so the SQL, constraints, and migrations are all exercised. Mocking the DB would only test your mocks. This is the backend equivalent of Testing Library: test the way it's used.
- **A safety guard.** Refuse to run if `DATABASE_URL` doesn't contain `test`. That one line saves your dev data.
- **Schema once per session, rollback once per test:**
  - session-scoped fixture: run `alembic upgrade head` on the test DB once, which also tests your migrations
  - function-scoped fixture: open a connection, `begin()`, bind a Session to it with `join_transaction_mode="create_savepoint"`, override `get_db` to yield that session, and **roll back** after the test

  Your services' `commit()` calls only release savepoints, so nothing reaches the DB.
- **Factories, not copy-paste.** Use fixtures that return functions: `make_user(email=...)`, `make_category(user, name=...)`, `make_transaction(user, category, amount=..., type=..., date=...)`, and `auth_headers(user)`. Every test's setup becomes one or two readable lines.
- **The ownership matrix.** One parametrized test lists every `/{id}` endpoint (categories, transactions, budgets) × every method. It creates the resource as user A, calls it as user B, and asserts 404. When you add an endpoint, you add one line to the list. That's your BOLA guard.
- **Unit tests where logic is pure**: `security.py` (hash/verify, token encode/decode with an expiry in the past) and the month gap-filling in reports.
- **Coverage is a flashlight, not a target.** Use `--cov-report=term-missing` to find untested *risky* lines. Don't chase 100%.

## Tasks
1. Add `pytest-cov` and `pytest-randomly` to `requirements-dev.txt`.
2. Rework `tests/conftest.py`:
   - the safety guard
   - the session-scoped migration fixture
   - the rollback-per-test `db` fixture
   - a `client` fixture with `app.dependency_overrides[get_db]`
   - the factories

   Delete the lesson 06 "DELETE FROM" fixture.
3. Move your existing tests onto the factories. They should get shorter.
4. Add `tests/test_ownership.py` with the parametrized matrix.
5. Add `tests/unit/test_security.py`.
6. Run `pytest --cov=app --cov-report=term-missing` and add tests only for the risky uncovered lines.

## Hints
<details><summary>Override settings in tests</summary>
`app.dependency_overrides[get_settings] = lambda: Settings(...)`. Or set env vars before importing the app, in conftest at module level.
</details>
<details><summary>Expired-token test without sleeping</summary>
Create a token with a negative `expires_delta`, or with `exp` in the past.
</details>
<details><summary>Data leaking between tests</summary>
Your session isn't bound to the outer connection's transaction, or a code path calls `SessionLocal()` directly instead of `get_db`. Grep for `SessionLocal(`.
</details>
<details><summary>Testing the "fails halfway" case from lesson 11</summary>
Use `monkeypatch` to make the repository's delete raise after the reassign, then assert that the transactions still point at the original category.
</details>

## Done when
- `pytest` passes from a fresh `docker compose up` with no manual steps.
- The tests pass in random order. `pytest-randomly` shuffles them on every run, so run the suite 3 times.
- The ownership matrix covers every `/{id}` endpoint.
- The whole suite runs in under ~10 seconds.
- No test file contains raw `client.post("/auth/register", ...)` setup. It all goes through factories.

## Review questions
- Why roll back instead of truncating tables after each test?
- What would a mocked-DB test have missed in lessons 06–11?
- Which single test would you keep if you could keep only one?

## Ready for review
- Commit: `lesson 12: test isolation + ownership matrix`. CI is green.
- Reviewer looks at:
  - the safety guard
  - the rollback fixture (no `DELETE FROM` left)
  - the ownership matrix is complete
  - factories used everywhere
  - the coverage report on the risky modules (`security`, services, report repository)
