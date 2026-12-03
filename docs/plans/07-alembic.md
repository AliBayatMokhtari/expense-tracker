# 07 · Alembic migrations

## Goal
You'll manage the database schema with versioned migrations that you can review, apply, and roll back. This finishes PRD Phase 2.

## Read first
- Alembic tutorial: https://alembic.sqlalchemy.org/en/latest/tutorial.html
- Autogenerate (and what it can't detect): https://alembic.sqlalchemy.org/en/latest/autogenerate.html
- Naming conventions for constraints: https://alembic.sqlalchemy.org/en/latest/naming.html
- SQLAlchemy `MetaData(naming_convention=...)`: https://docs.sqlalchemy.org/en/20/core/constraints.html#configuring-constraint-naming-conventions

## Concepts
- **Migrations are git for your schema.** Each file has `upgrade()` and `downgrade()` and points to its parent revision. The `alembic_version` table in the DB records where you are.
- **Autogenerate is a draft, not the truth.** It compares your models with the live DB and writes a migration. **Always read it.** It misses some things (renames look like drop + add, and functional indexes or enum changes often need manual edits).
- **Naming conventions.** Without them, Postgres generates random constraint names and later migrations can't refer to them reliably. Set `naming_convention` on `Base.metadata` *before* your first migration.
- **Enum types.** A Postgres `ENUM` is a separate type. `downgrade()` must drop it after dropping the table, or the next upgrade fails with "type already exists".
- **Data migrations.** Sometimes you need to change data, not just schema (lesson 09 will need one). Use `op.execute(...)` inside the migration.
- **Never edit a migration that has already been applied somewhere shared.** Write a new one.

## Tasks
1. `pip install alembic`, add it to requirements, and from `backend/` run `alembic init alembic`.
2. Add a naming convention to `Base.metadata` (copy the dict from the Alembic naming docs).
3. In `alembic/env.py`:
   - import `get_settings` and set the URL from `settings.database_url` (don't hard-code it in `alembic.ini`)
   - import `app.models` and set `target_metadata = Base.metadata`
   - optionally set `compare_type=True` in `context.configure` so column type changes are detected
4. Run `alembic revision --autogenerate -m "create categories and transactions"`. **Read the file** and fix anything that's wrong (the enum, the functional index).
5. Run `alembic upgrade head`, then `alembic downgrade base`, then `alembic upgrade head` again. All three must succeed.
6. Optional: in `alembic.ini`, set `file_template` to a date-based format so files sort chronologically.

## Hints
<details><summary>`Target database is not up to date`</summary>
Run `alembic upgrade head` before you autogenerate.
</details>
<details><summary>Autogenerate produced an empty migration</summary>
`env.py` didn't import your models, or `target_metadata` is `None`.
</details>

## Done when
- `alembic upgrade head` on an empty DB creates every table.
- `downgrade base` leaves no tables and no enum types (check with `\dT` in psql).
- `alembic check` reports no differences between the models and the DB.
- `pytest` passes against the migrated `wallet_test` DB (see lesson 06 "Done when").

## Review questions
- Why not use `create_all()` in production?
- Your teammate renames a column in a model and autogenerates. What does Alembic produce, and what data gets lost?
- When do migrations run in production: at container start, or as a separate step? (Lesson 13.)

## Ready for review
Combined with lesson 06 (see its "Ready for review").
- Reviewer also looks at: the migration file itself (enum created and dropped, naming convention applied, the functional index), and that the DB URL comes from settings, not from `alembic.ini`.
