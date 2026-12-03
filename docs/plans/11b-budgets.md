# 11b · Budgets (optional, PRD "advanced")

You can skip this lesson and come back later. If you do it, it's the best practice run on everything so far: a new resource built end to end through every layer, with a model, migration, constraints, ownership, a service, aggregation, and tests.

## Goal
You'll let users set a monthly spending limit per category and see how much they've spent against it.

## Read first
- SQLAlchemy `CheckConstraint` and `UniqueConstraint`: https://docs.sqlalchemy.org/en/20/core/constraints.html
- Postgres check constraints: https://www.postgresql.org/docs/current/ddl-constraints.html
- SQLAlchemy outer joins: https://docs.sqlalchemy.org/en/20/tutorial/data_select.html#explicit-from-clauses-and-joins
- Upserts in Postgres (`ON CONFLICT`), optional: https://docs.sqlalchemy.org/en/20/dialects/postgresql.html#insert-on-conflict-upsert

## Concepts
- **The model follows PRD section 3:** `id`, `user_id`, `category_id`, `monthly_limit` (`Numeric(12, 2)`, > 0), `month` (int), and `year` (int).
- **Rules go in the database:**
  - `UniqueConstraint("user_id", "category_id", "year", "month")`: one budget per category per month
  - `CheckConstraint("month BETWEEN 1 AND 12")` and `CheckConstraint("monthly_limit > 0")`

  Also validate these in Pydantic, so clients get a 422 instead of a DB error.
- **A budget never blocks spending.** Going over a limit is information, not an error. Creating a transaction never fails because of a budget. Whether to block spending is a product decision, not a backend one.
- **Ownership again.** The budget's `category_id` must belong to the current user (422 otherwise), and every query filters by `user_id`. Deleting a user cascades to their budgets. Deleting a category with budgets is blocked (409), the same as for transactions.
- **"Spent" is computed, not stored.** Storing a running total means keeping it in sync with every transaction create, update, and delete, and that drifts. Compute it at read time with `SUM` over that month's expense transactions, the same as in lesson 11.
- **Outer join.** A budget with no spending yet must still appear, with `spent = 0`. That needs a `LEFT OUTER JOIN` from budgets to transactions (with the month filter in the join condition, not the `WHERE`), plus `COALESCE`.

## Tasks
1. Create the `Budget` model with its constraints, then the migration. Read the migration before applying it.
2. Schemas:
   - `BudgetCreate`: `category_id`, `monthly_limit > 0`, `month` 1–12, `year`
   - `BudgetUpdate`: only `monthly_limit`. Changing the month or category means a new budget.
   - `BudgetRead`
3. Repository + service + router `/budgets`: POST (201; 409 if a budget for that category and month already exists), GET list (filterable by `year` and `month`), GET by id, PATCH, DELETE (204). Same 404 rules for other users' budgets.
4. `GET /reports/budgets?year=2026&month=12` (both required) → a list of `{budget_id, category_id, category_name, monthly_limit, spent, remaining, over_budget}`, in one query. `remaining` can be negative, and `over_budget` is `spent > monthly_limit`.
5. Write `tests/test_budgets.py`.

## Hints
<details><summary>Join condition vs WHERE for the month filter</summary>
If you put the transaction date filter in `WHERE`, budgets with no transactions disappear, because NULL fails the filter. Put it in the `ON` clause of the outer join: `.outerjoin(Transaction, and_(Transaction.category_id == Budget.category_id, Transaction.type == "expense", Transaction.transaction_date >= start, Transaction.transaction_date < end))`.
</details>
<details><summary>Computing `remaining` and `over_budget`</summary>
Compute them in SQL (`Budget.monthly_limit - spent`), or in the Pydantic model with a `computed_field`. Either is fine; pick one.
</details>

## Done when
Every item below has a test, and `pytest` passes locally and in CI:
- A duplicate budget for the same category, month, and year → 409. `month: 13` → 422. `monthly_limit: 0` → 422.
- A budget on another user's category → 422. Another user's budget by id → 404.
- A budget with no spending shows `spent: "0.00"` and `over_budget: false`.
- Spending past the limit: creating the transaction still succeeds, and the report shows `over_budget: true` with a negative `remaining`.
- Income transactions and other months' expenses don't count toward `spent`.

## Review questions
- Why compute `spent` instead of storing it?
- Why does `BudgetUpdate` only allow `monthly_limit`?
- What goes wrong if the month filter is in `WHERE` instead of the join?

## Ready for review
- Commit: `lesson 11b: budgets`. CI is green.
- Reviewer looks at:
  - DB constraints match the Pydantic validation
  - category ownership check
  - the outer join + `COALESCE`
  - no stored totals
  - the report is one query
