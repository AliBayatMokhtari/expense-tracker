# 02 · Category API (in memory) ⭐ First milestone

This is the PRD section 7 assignment. When you're done, **stop and get a code review** before moving to PostgreSQL (PRD section 9).

## Goal
You'll build full CRUD for categories, stored in a Python dict, with correct validation, status codes, and error cases. You'll prove it works with your first automated tests, and CI will run them on every push.

## Read first
- Bigger applications / `APIRouter`: https://fastapi.tiangolo.com/tutorial/bigger-applications/
- Partial updates with PATCH (`exclude_unset`): https://fastapi.tiangolo.com/tutorial/body-updates/
- Extra models (Create / Update / Read): https://fastapi.tiangolo.com/tutorial/extra-models/
- Response status code: https://fastapi.tiangolo.com/tutorial/response-status-code/
- UUID type in Pydantic: https://docs.pydantic.dev/latest/api/standard_library_types/#uuid
- Field validators: https://docs.pydantic.dev/latest/concepts/validators/
- FastAPI testing (`TestClient`): https://fastapi.tiangolo.com/tutorial/testing/
- pytest getting started: https://docs.pytest.org/en/stable/getting-started.html
- pytest fixtures (just the "autouse" part for now): https://docs.pytest.org/en/stable/how-to/fixtures.html
- GitHub Actions for Python: https://docs.github.com/en/actions/use-cases-and-examples/building-and-testing/building-and-testing-python

## Concepts
- **Three schemas per resource:**
  - `CategoryCreate`: `name` (required, 1–50 chars), `description` (optional, ≤ 255).
  - `CategoryUpdate`: all fields optional, for PATCH.
  - `CategoryRead`: `id` plus all the fields.

  Put shared fields in a `CategoryBase` to avoid repeating them. Note that the PRD's categories table has no `description`, but this assignment does. Keep it.
- **PATCH vs PUT.** PATCH sends only the fields that changed. `payload.model_dump(exclude_unset=True)` gives you only what the client actually sent. That's how you tell "not sent" apart from "sent as null".
- **The store is a dict, `dict[UUID, CategoryRead]`.** Lookup by id is O(1). Keep it in its own module (`app/storage.py`, or similar) so the router doesn't own the data. In lesson 08 this becomes a repository.
- **Uniqueness is a business rule.** Strip whitespace and compare case-insensitively, so "Food" and "food " count as duplicates. Apply this on create *and* update. On update, renaming a category to its *own* current name must not cause a 409.
- **`APIRouter`.** Routes live in `app/routers/categories.py` with `prefix="/categories"` and `tags=["categories"]`. `main.py` only calls `include_router`.
- **Test through HTTP.** `TestClient(app)` calls your API in-process, like Testing Library for a backend: you test what a client sees (status codes and JSON), not the internals. These same tests will keep passing through the database switch (lessons 06–07) and the refactor (lesson 08). That's how you'll *know* those changes didn't break anything.
- **Shared state leaks between tests.** The module-level dict outlives each test. An `autouse=True` fixture that clears it before every test keeps the tests independent, so they pass in any order. Lesson 12 replaces it with a database rollback after each test.
- **CI from day one.** A small GitHub Actions workflow runs `ruff` and `pytest` on every push. From now on, a red check means "not done".

## Tasks
1. Create `app/schemas/category.py` with Base / Create / Update / Read. Strip whitespace from `name` (`str_strip_whitespace` in `model_config`, or a validator) and reject empty names.
2. Create the in-memory store module.
3. Create `app/routers/categories.py` with these endpoints:

   | Method | Path | Success | Errors |
   | --- | --- | --- | --- |
   | POST | `/categories` | 201 + body | 409 duplicate name, 422 invalid |
   | GET | `/categories` | 200 list | – |
   | GET | `/categories/{category_id}` | 200 | 404 |
   | PATCH | `/categories/{category_id}` | 200 | 404, 409 |
   | DELETE | `/categories/{category_id}` | 204, no body | 404 |

4. Type `category_id` as `UUID`, so a malformed id returns 422 automatically.
5. Put the "find or 404" logic in one helper. Don't copy-paste it into three endpoints.
6. Include the router in `main.py`.
7. Add `[tool.pytest.ini_options]` with `testpaths = ["tests"]` to `pyproject.toml`. Create `tests/conftest.py` with a `client` fixture and an autouse fixture that clears the store.
8. Write `tests/test_categories.py` with one test per line in "Done when" below. Use `pytest.mark.parametrize` for the invalid-input cases.
9. Create `.github/workflows/ci.yml` at the repo root. On push and pull request it should: check out the code, set up Python 3.13, `pip install -r backend/requirements-dev.txt`, then run `ruff check`, `ruff format --check`, and `pytest`, all inside `backend/` (use `defaults.run.working-directory`).

## Hints
<details><summary>Return 204 with no body</summary>
Set `status_code=204` on the decorator and return `None`. Don't return `{}`.
</details>
<details><summary>Case-insensitive uniqueness check</summary>
Compare `existing.name.casefold() == new_name.casefold()`. On update, skip the category being updated (`existing.id != category_id`).
</details>
<details><summary>Applying a PATCH to a Pydantic object</summary>
`updated = current.model_copy(update=payload.model_dump(exclude_unset=True))`
</details>
<details><summary>The autouse fixture</summary>
A fixture marked `@pytest.fixture(autouse=True)` that calls `store.clear()` before `yield`. Every test in the directory gets it without asking for it.
</details>

## Done when
Every item below has a test, and `pytest` passes locally and in CI:
- Create "Food" → 201. Create "food" → 409. Create "" → 422.
- `GET /categories/<random-uuid>` → 404. `GET /categories/abc` → 422.
- PATCH with only `description` keeps `name` unchanged.
- PATCH renaming "Food" to "Food" → 200, not 409.
- DELETE → 204, then GET → 404.
- `ruff check .` passes.

## Review questions (bring them to the code review)
- What happens to the data when the server restarts? When you run two uvicorn workers?
- Two requests create "Food" at the same moment. Can both succeed? (Yes, with workers. Lesson 06 fixes this with a DB unique constraint.)
- Why not return 400 for a duplicate?
- Does your router know *how* data is stored? Should it?
- Remove the autouse fixture and run the tests in a different order. What fails, and why?

## Ready for review
- Commit: `lesson 02: category api + tests + ci`. Push, and confirm CI is green.
- Reviewer looks at:
  - schema split and name normalization
  - the single "find or 404" helper
  - the duplicate check on update (excluding self)
  - 204 with an empty body
  - that the tests cover every error path, not only the happy path
