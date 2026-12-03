# 10 · Pagination, filtering, sorting

## Goal
You'll make `GET /transactions` support pagination, filters (category, date range, type), and safe sorting, backed by the right indexes.

## Read first
- Query parameter models (group query params in a Pydantic model): https://fastapi.tiangolo.com/tutorial/query-param-models/
- SQLAlchemy SELECT tutorial (where, order_by, limit/offset): https://docs.sqlalchemy.org/en/20/tutorial/data_select.html
- Counting rows: https://docs.sqlalchemy.org/en/20/tutorial/data_select.html#aggregate-functions-with-group-by-having
- Use The Index, Luke (indexing basics): https://use-the-index-luke.com/
- Why OFFSET gets slow, and keyset pagination: https://use-the-index-luke.com/no-offset
- Postgres indexes: https://www.postgresql.org/docs/current/indexes-multicolumn.html
- `EXPLAIN`: https://www.postgresql.org/docs/current/using-explain.html

## Concepts
- **Return a page object, not a bare list:** `{"items": [...], "total": 123, "limit": 20, "offset": 40}`. A generic `Page[T]` Pydantic model is a good place for generics, because it really is reused.
- **Offset pagination** is simple and fine at this scale. Know that OFFSET scans and throws away rows, and that keyset (cursor) pagination is the scalable alternative. Read the link, but don't implement it.
- **Build queries step by step.** Start with `stmt = select(Transaction).where(Transaction.user_id == user_id)` and add each filter only if it was given. The count query must use the **same filters**: build the filtered `stmt` once, then derive both `count` and `items` from it.
- **Sorting must use an allow-list.** Never pass a client string straight into `order_by`. Use `sort: Literal["transaction_date", "-transaction_date", "amount", "-amount"] = "-transaction_date"`, then map it to columns. Always add a tie-breaker (`id`) so pages are stable.
- **Validate across fields.** `date_from > date_to` → 422. Use a `model_validator` on the query model.
- **Indexes follow your queries.** The main query is "this user's transactions ordered by date", so a composite index on `(user_id, transaction_date)` covers it. Use `EXPLAIN ANALYZE` to check.
- **Date ranges include both ends.** `date_from` and `date_to` are `date`s (like `transaction_date`), and both are inclusive: `transaction_date >= date_from AND transaction_date <= date_to`. So `?date_from=2026-01-01&date_to=2026-01-31` is exactly January. Because the column is a plain date, there are no time-of-day or time-zone edge cases. Say this in the endpoint description so frontend developers don't have to guess.

## Tasks
1. Create `schemas/common.py` with `Page[T]` (`items`, `total`, `limit`, `offset`).
2. Create a `TransactionFilters` query model: `limit` (1–100, default 20), `offset` (≥ 0), `category_id`, `type`, `date_from`, `date_to`, and `sort`. Use it as `filters: Annotated[TransactionFilters, Query()]`.
3. Add a repository method `list(user_id, filters) -> tuple[list[Transaction], int]`.
4. Add a migration for the `(user_id, transaction_date)` index.
5. Add basic list pagination to categories too, if you like. It's optional, since categories are few.
6. Seed about 1,000 transactions (a small script, or `generate_series` in SQL) and run `EXPLAIN ANALYZE` on your main query.

## Hints
<details><summary>Counting with the same filters</summary>
`total = db.scalar(select(func.count()).select_from(stmt.subquery()))`
</details>
<details><summary>Mapping the sort param</summary>
A dict `{"amount": Transaction.amount, ...}`, plus `.desc()` when the value starts with `-`.
</details>

## Done when
Every item below has a test (use parametrize for the filter combinations), and `pytest` passes locally and in CI:
- A transaction dated exactly on `date_from` and one dated exactly on `date_to` are both included.
- `?limit=5&offset=5` returns items 6–10, and `total` is the full filtered count.
- Every filter combination works, and `total` matches the filters.
- `?sort=title` (not allowed) → 422. `date_from > date_to` → 422.
- `EXPLAIN ANALYZE` shows an index scan on your composite index.

## Review questions
- What breaks with offset pagination when rows are inserted while a user is paging?
- Why must the count query share the filters, and what bug appears if it doesn't?
- Why is an allow-list safer than `getattr(Transaction, sort)`?

## Ready for review
- Commit: `lesson 10: pagination, filters, sorting`. CI is green.
- Reviewer looks at:
  - one filtered statement shared by the count and the items
  - the sort allow-list plus the `id` tie-breaker
  - the `date_from <= date_to` validator
  - inclusive date bounds
  - the composite index migration
  - your `EXPLAIN ANALYZE` output (paste it in the PR)
