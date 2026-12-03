# 03 · Transactions (in memory)

## Goal
You'll add transaction CRUD in memory, linked to categories, with money handled correctly and covered by tests. This finishes PRD Phase 1.

## Read first
- Enums in FastAPI: https://fastapi.tiangolo.com/tutorial/path-params/#predefined-values
- Pydantic `Decimal` constraints (`max_digits`, `decimal_places`): https://docs.pydantic.dev/latest/api/standard_library_types/#decimaldecimal
- Pydantic date and datetime handling: https://docs.pydantic.dev/latest/api/standard_library_types/
- Why not float for money: https://docs.python.org/3/tutorial/floatingpoint.html
- Python `decimal` module: https://docs.python.org/3/library/decimal.html
- pytest parametrize: https://docs.pytest.org/en/stable/how-to/parametrize.html

## Concepts
- **Money is `Decimal`, never `float`.** `0.1 + 0.2 != 0.3` in float. Use `Annotated[Decimal, Field(gt=0, max_digits=12, decimal_places=2)]`. Amounts are always **positive**, and `type` (`income`/`expense`) carries the sign. This keeps reports simple.
- **`TransactionType(str, Enum)`** with `INCOME = "income"` and `EXPENSE = "expense"`. Subclassing `str` makes it JSON-friendly. Swagger shows it as a dropdown.
- **`transaction_date` is a `date`, not a `datetime`. This is a deliberate change from the PRD.** People log expenses by day ("lunch, Dec 3"), not by the exact moment. With a date-time, an expense at 01:00 in UTC+3 lands in the *previous* month in UTC reports. A plain date has no time zone, so "December" always means December. `created_at` stays a time-zone-aware `datetime` in UTC (`datetime.now(UTC)`), because it records an exact moment.
- **Any category works for either type.** Categories have no income/expense kind, so "Salary" and "Food" are both just categories. Enforcing a kind is an optional exercise in lesson 08.
- **Referential integrity, by hand for now.** Creating a transaction with a `category_id` that doesn't exist must fail. A body field that points at nothing returns **422**, not 404, because the URL itself was found. Use 422 everywhere for this case.
- **Deleting a category that's in use is blocked with 409.** Financial data shouldn't silently lose its category. The database enforces this in lesson 06, and lesson 11 adds "move the transactions to another category, then delete".
- **Server-owned fields.** `id` and `created_at` are set by the server and never accepted from the client. `transaction_date` comes from the client (the day the money moved). `created_at` is when the row was written.

## Tasks
1. Create `app/schemas/transaction.py`: `TransactionType`, plus Create / Update / Read with `title`, `amount`, `type`, `category_id`, `transaction_date: date`, and (Read only) `id` and `created_at: datetime`.
2. Create `app/routers/transactions.py`: POST, GET list, GET by id, PATCH, DELETE, with the same status-code rules as lesson 02.
3. Validate that `category_id` exists on create and on update (only when it was sent).
4. Block deleting a category that has transactions (409) in the categories router.
5. Add an optional `type` query filter on `GET /transactions`. It's a small preview of lesson 10.
6. Clear the transaction store in the same autouse fixture as categories.
7. Write `tests/test_transactions.py` covering every line in "Done when". Parametrize the invalid amounts.

## Hints
<details><summary>Decimal serializes as a string in JSON</summary>
That's intentional in Pydantic v2: `"12.50"` keeps precision. Frontends should treat money as strings or use a decimal library. Don't "fix" this. Compare against strings in your tests too.
</details>
<details><summary>How do I check a category exists from the transactions router?</summary>
Import the same store / helper you wrote in lesson 02. Notice how awkward that feels: it's the motivation for services in lesson 08.
</details>
<details><summary>A test helper to create a category</summary>
A fixture that POSTs a category and returns its JSON keeps each transaction test to one line of setup.
</details>

## Done when
Every item below has a test, and `pytest` passes locally and in CI:
- `amount: 0`, `amount: -5`, and `amount: 1.234` all return 422.
- `type: "gift"` returns 422. `transaction_date: "2026-13-01"` returns 422.
- An unknown `category_id` → 422.
- Deleting a category that has transactions → 409. Deleting an unused one → 204.
- `GET /transactions?type=expense` returns only expenses.
- An amount of `"12.50"` comes back as exactly `"12.50"`.

## Review questions
- Why keep the amount positive and put the sign in `type`?
- What's the difference between `transaction_date` and `created_at`, and which one do reports use?
- Why is a `date` safer than a `datetime` for monthly reports?
- Your routers now reach into each other's data. What's the smell, and what's the fix?

## Ready for review
- Commit: `lesson 03: transactions in memory`. CI must be green.
- Reviewer looks at:
  - Decimal constraints and string serialization
  - `date` vs `datetime` on the two date fields
  - the 422 for an unknown category
  - the 409 on deleting a used category
  - how much the routers know about each other's storage
