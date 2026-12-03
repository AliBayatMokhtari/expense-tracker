# 06 · SQLAlchemy models + sessions

## Goal
You'll replace the in-memory dicts with PostgreSQL through SQLAlchemy 2.0: models, relationships, constraints, and a per-request DB session.

## Read first
- SQLAlchemy 2.0 ORM quickstart: https://docs.sqlalchemy.org/en/20/orm/quickstart.html
- Unified tutorial, working with ORM data: https://docs.sqlalchemy.org/en/20/tutorial/orm_data_manipulation.html
- Declarative mapping with `Mapped` / `mapped_column`: https://docs.sqlalchemy.org/en/20/orm/declarative_tables.html
- One-to-many relationships: https://docs.sqlalchemy.org/en/20/orm/basic_relationships.html#one-to-many
- Session basics (lifecycle, commit, rollback): https://docs.sqlalchemy.org/en/20/orm/session_basics.html
- FastAPI dependencies with `yield`: https://fastapi.tiangolo.com/tutorial/dependencies/dependencies-with-yield/
- Pydantic `from_attributes` (ORM mode): https://docs.pydantic.dev/latest/concepts/models/#arbitrary-class-instances
- Postgres numeric types: https://www.postgresql.org/docs/current/datatype-numeric.html

> Note: the FastAPI "SQL databases" tutorial uses SQLModel. We use plain SQLAlchemy, so follow the SQLAlchemy docs for models and FastAPI's docs for dependencies.

## Concepts
- **Engine, sessionmaker, Session.** The *engine* is the connection pool (create one per process). The *Session* is one unit of work (create one per request). Never share a Session between requests.
- **`get_db` with `yield`.** The dependency opens a session, `yield`s it to the endpoint, and closes it in `finally`. FastAPI runs the cleanup after the response. It's like a React effect with a cleanup function, scoped to one request.
- **Models describe the DB shape. Schemas describe the API shape.** Keep them separate. Set `model_config = ConfigDict(from_attributes=True)` on Read schemas so Pydantic can read ORM objects.
- **Let the database enforce rules.** Your lesson 02 uniqueness check has a race condition. A `UniqueConstraint` makes the DB the final judge. Keep the friendly pre-check for a nice error message, *and* catch `IntegrityError` and turn it into a 409.
- **Column choices:**
  - `id: Mapped[uuid.UUID] = mapped_column(primary_key=True, default=uuid.uuid4)`
  - `amount: Mapped[Decimal] = mapped_column(Numeric(12, 2))`
  - `transaction_date: Mapped[date] = mapped_column(Date)`. It's a plain date, as decided in lesson 03.
  - `type` as a SQLAlchemy `Enum(TransactionType, name="transaction_type")`
  - timestamps as `DateTime(timezone=True)` with `server_default=func.now()`
- **Foreign keys + `ondelete`.** This is where the lesson 03 decision becomes real. A plain `ForeignKey("categories.id")` (the Postgres default is `NO ACTION`) blocks deleting a category that's in use. Prefer it over `RESTRICT`. `NO ACTION` is checked at the end of the statement, so when lesson 09 adds `ON DELETE CASCADE` from users, deleting a user can still cascade through both tables. `RESTRICT` is checked immediately and can break that cascade.
- **Relationships.** `Category.transactions: Mapped[list["Transaction"]] = relationship(back_populates="category")`. Don't load them in list endpoints. That's the N+1 trap.
- **Users come later.** Leave `user_id` out of the models for now. Lesson 09 adds the `users` table and `user_id` columns through a migration. That's a realistic schema change.

## Tasks
1. Create `app/db/base.py` with `class Base(DeclarativeBase)`.
2. Create `app/db/session.py` with `engine = create_engine(settings.database_url, pool_pre_ping=True)`, `SessionLocal = sessionmaker(engine, autoflush=False, expire_on_commit=False)`, and `get_db()`.
3. Create `app/models/category.py`: `id`, `name` (String(50), unique), `description` (String(255), nullable). Note that the PRD table has no `description`, but the assignment does, so keep it.
4. Create `app/models/transaction.py`: every column from PRD section 3 except `user_id` (with `transaction_date` as `Date`), plus an index on `transaction_date`.
5. Create `app/models/__init__.py` that imports every model, so Alembic sees them all.
6. Rewrite the routers to use `db: Session = Depends(get_db)`, `db.scalars(select(...))`, `db.get(Model, id)`, `db.add`, `db.commit`, `db.refresh`, and `db.delete`.
7. Catch `IntegrityError` on create/update/delete and map it to 409 (and call `db.rollback()`).
8. **Don't** call `Base.metadata.create_all()`. Tables come from Alembic in the next lesson. Do lessons 06 and 07 back to back.

## Hints
<details><summary>Modern select syntax</summary>
`db.scalars(select(Category).order_by(Category.name)).all()`. Avoid `db.query(...)`, which is the legacy 1.x style.
</details>
<details><summary>Case-insensitive unique in Postgres</summary>
Option A: store a normalized `name` (stripped + lowercased) in addition to the display name. Option B: a functional unique index on `lower(name)` (`Index("uq_category_name_lower", func.lower(name), unique=True)`). B is cleaner. Alembic autogenerate may need help with it, so check the migration.
</details>
<details><summary>`DetachedInstanceError` after commit</summary>
That's why we set `expire_on_commit=False`. Read the session docs section on expiration.
</details>

## Done when
Check these after lesson 07 has created the tables:
- **Your lesson 02–03 tests pass unchanged against the database.** That's the point of testing through HTTP. For now, point them at the `wallet_test` DB (migrate it with `DATABASE_URL=<test url> alembic upgrade head`) and clear its tables in the autouse fixture (`DELETE FROM transactions; DELETE FROM categories;`). Lesson 12 replaces that with a faster rollback-per-test.
- CI needs a database now. Add a Postgres service container to the workflow (see the link in lesson 13's "Read first"), or mark DB tests to skip in CI until lesson 13.
- After a server restart, your categories and transactions are still there.
- Two quick creates of "Food" → exactly one 201 and one 409, never a 500.
- Deleting a category with transactions → 409, enforced by the DB.
- You can see the rows with `SELECT * FROM transactions;` in psql.

## Review questions
- Why one Session per request and one engine per process?
- Where does the 409 come from now: your code, the DB, or both? Why both?
- What does `pool_pre_ping` protect against?

## Ready for review
Review lessons 06 and 07 together, after the migration exists.
- Commit: `lesson 06-07: postgres persistence + migrations`. CI is green.
- Reviewer looks at:
  - Session lifecycle in `get_db`
  - `Numeric(12, 2)` and `Date` column types
  - the unique constraint plus the `IntegrityError` → 409 handling, including the rollback
  - the FK delete behavior
  - no `create_all`
  - no legacy `db.query`
