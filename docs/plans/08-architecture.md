# 08 · Architecture: routers, services, repositories

## Goal
You'll refactor into layers so that HTTP, business rules, and SQL each live in one place. The behavior doesn't change: every check from lessons 02–07 must still pass. This is PRD Phase 3.

## Read first
- Dependencies: https://fastapi.tiangolo.com/tutorial/dependencies/
- Classes as dependencies: https://fastapi.tiangolo.com/tutorial/dependencies/classes-as-dependencies/
- Sub-dependencies: https://fastapi.tiangolo.com/tutorial/dependencies/sub-dependencies/
- Custom exception handlers: https://fastapi.tiangolo.com/tutorial/handling-errors/#install-custom-exception-handlers
- Bigger applications: https://fastapi.tiangolo.com/tutorial/bigger-applications/
- Martin Fowler, Repository pattern: https://martinfowler.com/eaaCatalog/repository.html
- Martin Fowler, Service Layer: https://martinfowler.com/eaaCatalog/serviceLayer.html

## Concepts
Each layer has one job, and it only calls the layer below it:

| Layer | Knows about | Must NOT know about |
| --- | --- | --- |
| **Router** (`api/routers/`) | HTTP: paths, status codes, request/response schemas, `Depends` | SQL, business rules |
| **Service** (`services/`) | Business rules: "names are unique", "can't delete a used category", ownership | HTTP (`HTTPException`, status codes) |
| **Repository** (`repositories/`) | SQL / ORM queries for one aggregate | HTTP, business rules |
| **Model** (`models/`) | Table shape | everything else |

- **Domain exceptions instead of HTTPException.** Services raise `NotFoundError`, `ConflictError`, or `ValidationError` (define them in `core/exceptions.py`). One exception handler in `main.py` maps them to 404/409/422. Your services are then reusable from a CLI, a background job, or a test, with no HTTP involved.
- **Dependency injection is how you wire it together.** `get_db → CategoryRepository(db) → CategoryService(repo)`. The router asks for `CategoryService` through `Depends`. Tests can swap any piece. In frontend terms it's like a provider tree, but each request gets fresh instances.
- **Use `Annotated` aliases** so signatures stay short: `DbSession = Annotated[Session, Depends(get_db)]` and `CategoryServiceDep = Annotated[CategoryService, Depends(get_category_service)]`.
- **Who commits?** Pick one rule. I recommend that **the service commits** (it owns the unit of work), while repositories only `add` and `flush`. Then a service that touches two repositories can commit once, atomically.
- **Don't over-engineer.** No generic `BaseRepository[T]` with 20 methods. Write the queries you need. Some duplication is fine.

## Tasks
1. Create `app/core/exceptions.py` with `AppError(Exception)` and the subclasses `NotFoundError` (404), `ConflictError` (409), and `DomainValidationError` (422, used for "unknown category_id"), each carrying a message.
2. Register exception handlers in `main.py` that return `{"detail": message}` with the right status.
3. For categories and transactions, create:
   - `repositories/<x>_repository.py`: `get`, `list`, `add`, `delete`, `get_by_name`, ...
   - `services/<x>_service.py`: the rules from lessons 02–03, raising domain errors
   - `api/deps.py`: the `get_*` providers and the `Annotated` aliases
4. Move the routers to `api/routers/` and make them thin: parse, call the service, return. About 3–5 lines per endpoint.
5. Delete the old in-memory store and any leftover helper code.
6. Grep check: `HTTPException` appears nowhere except routers or deps. `select(` appears only in repositories.

## Hints
<details><summary>The transaction service needs to check a category exists</summary>
Inject `CategoryRepository` into `TransactionService` as well. A service can use several repositories. Services shouldn't call other services' routers.
</details>
<details><summary>Where does IntegrityError → ConflictError happen?</summary>
In the service, around commit. Or in the repository's `flush`, if you want the repository to translate DB errors. Pick one place.
</details>

## Optional exercise: category kinds
Add `kind: income | expense` to categories (model, migration, schemas). Then add a rule in `TransactionService`: a transaction's `type` must match its category's `kind`, otherwise raise a domain validation error (422). Notice that the rule lives in exactly one place, the service, and that neither the router nor the repository changes. That's the payoff of this lesson. If you do it, carry the rule through lessons 09–11.

## Done when
- **Your whole test suite passes without a single test change.** That's the proof the refactor kept the behavior. If you had to edit a test, ask yourself whether the behavior changed.
- The two grep checks above hold.
- You can explain the full call path of `POST /transactions` layer by layer.

## Review questions
- What do you gain by keeping `HTTPException` out of services?
- When is a repository layer *not* worth it?
- If you switched to async SQLAlchemy later, which layers would change?

## Ready for review
- Commit: `lesson 08: layered architecture`. CI is green, with no test changes.
- Reviewer looks at:
  - thin routers
  - no `HTTPException` in services
  - no `select(` outside repositories
  - one consistent rule for who commits
  - the domain-error → HTTP handlers
  - no premature generic base classes
