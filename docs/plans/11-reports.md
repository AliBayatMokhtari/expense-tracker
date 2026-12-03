# 11 · Financial reports

## Goal
You'll build `/reports/summary`, `/reports/monthly`, and `/reports/by-category` with SQL aggregations, computing totals in the database rather than in Python loops. This finishes PRD Phase 5. Budgets (PRD "advanced") have their own optional lesson: [11b](11b-budgets.md).

## Read first
- SQLAlchemy aggregates + GROUP BY: https://docs.sqlalchemy.org/en/20/tutorial/data_select.html#aggregate-functions-with-group-by-having
- SQL functions (`func.*`): https://docs.sqlalchemy.org/en/20/core/functions.html
- `case()` expressions: https://docs.sqlalchemy.org/en/20/core/sqlelement.html#sqlalchemy.sql.expression.case
- Postgres aggregate functions: https://www.postgresql.org/docs/current/functions-aggregate.html
- Postgres `date_trunc` / `extract`: https://www.postgresql.org/docs/current/functions-datetime.html
- Postgres `COALESCE`: https://www.postgresql.org/docs/current/functions-conditional.html#FUNCTIONS-COALESCE-NVL-IFNULL
- SQLAlchemy session transactions (commit / rollback): https://docs.sqlalchemy.org/en/20/orm/session_transaction.html

## Concepts
- **Aggregate in SQL, not Python.** Loading 100,000 rows to sum them in Python wastes memory and network. `SUM` in Postgres returns one row.
- **One query, several totals.** Use conditional aggregation:
  `SUM(CASE WHEN type = 'income' THEN amount ELSE 0 END)` for income, the same for expenses, and balance = income − expense. That's one round trip.
- **NULL ≠ 0.** `SUM` over zero rows returns NULL. Wrap it: `func.coalesce(func.sum(...), 0)`.
- **Monthly grouping.** Filter by year (`transaction_date >= year-01-01 AND < (year+1)-01-01`, which can use your index), then group by `extract("month", Transaction.transaction_date)`. Months with no transactions are missing from the result. Fill the gaps in Python so the response always has 12 rows (or 1 row with `?month=`), with zeros where there's no data.
- **No time-zone trap.** Because `transaction_date` is a plain `date` (lesson 03), "December" means December for every user. If it were a `datetime`, an expense at 01:00 in UTC+3 would land in the previous month. You avoided that bug by choosing the right column type, not by writing code.
- **Report schemas use `Decimal`** and return explicit, typed models such as `SummaryRead(total_income, total_expense, balance)`, not dicts.
- **Database transactions (the ACID kind).** Reports only read data. Writes that touch several rows (for example "move all transactions from category A to B, then delete A") must succeed or fail together in one `commit`. Add that endpoint as practice: `DELETE /categories/{id}?reassign_to={other_id}`. A plain `DELETE` on a used category still returns 409 (lesson 03).

## Tasks
1. Create a `ReportRepository` and `ReportService` (or methods on the transaction repository, if you prefer; justify it).
2. `GET /reports/summary?date_from&date_to` → `{total_income, total_expense, balance}`, scoped to the current user and computed in one query. The date bounds are inclusive, as in lesson 10.
3. `GET /reports/monthly?year=2026[&month=12]` → a list of `{year, month, total_income, total_expense, balance}`:
   - `year` is required (integer). `month` is optional, 1–12.
   - Without `month`, return 12 rows. With `month`, return 1 row.
   - `month` without `year` → 422, which happens automatically if `year` is required.
4. `GET /reports/by-category?date_from&date_to&type=expense` → a list of `{category_id, category_name, total}`, using a JOIN to categories and ordered by total descending. (The PRD lists "group expenses by category" as a feature without an endpoint, so this one is your design.)
5. Add the atomic "reassign and delete category" operation. `reassign_to` must be another category owned by the same user and must not equal `{id}` (422).
6. Write `tests/test_reports.py` covering every line in "Done when".

## Hints
<details><summary>Conditional sum in SQLAlchemy</summary>
`func.coalesce(func.sum(case((Transaction.type == TransactionType.INCOME, Transaction.amount), else_=0)), 0)`
</details>
<details><summary>Reading the result of a multi-column select</summary>
`row = db.execute(stmt).one()`, then `row.income` if you `.label("income")` each column.
</details>
<details><summary>Filling missing months</summary>
Turn the query result into a dict `{month: row}`, then loop over `range(1, 13)` and use zeros for missing keys.
</details>

## Done when
Every item below has a test, and `pytest` passes locally and in CI:
- A user with no transactions gets `"0.00"` for everything, never `null` or a 500.
- `/reports/monthly?year=2026` always returns 12 rows. `?year=2026&month=3` returns 1 row. `?month=3` alone → 422. `?year=2026&month=13` → 422.
- Summary totals match the sums of the transactions you created in the test.
- `/reports/by-category` is ordered by total, descending.
- User B's data never shows up in user A's reports.
- If reassign-and-delete fails halfway (simulate it by raising after the reassign), nothing changes.

## Review questions
- Why `COALESCE`, and why is it needed in SQL but not in a Python `sum()`?
- Why filter the year with a date range instead of `extract("year", ...) = 2026`? (Hint: indexes.)
- Which index helps `/reports/monthly`? Is it the same one as lesson 10?
- What would change in these queries if `transaction_date` were a time-zone-aware `datetime`?

## Ready for review
- Commit: `lesson 11: financial reports`. CI is green.
- Reviewer looks at:
  - each report is one SQL query (no Python loops over rows)
  - `COALESCE` everywhere
  - the `user_id` filter in every report query
  - a sargable year filter (one that can use an index)
  - gap-filling for months
  - the reassign-and-delete commit boundary
