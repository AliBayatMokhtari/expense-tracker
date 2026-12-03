# 01 · FastAPI basics

## Goal
You'll understand how a FastAPI endpoint turns an HTTP request into Python arguments and back into JSON, and how to control status codes and errors.

## Read first
- Path parameters: https://fastapi.tiangolo.com/tutorial/path-params/
- Query parameters: https://fastapi.tiangolo.com/tutorial/query-params/
- Request body: https://fastapi.tiangolo.com/tutorial/body/
- Query/path validation (`Annotated`, `Query`, `Path`): https://fastapi.tiangolo.com/tutorial/query-params-str-validations/
- Response model: https://fastapi.tiangolo.com/tutorial/response-model/
- Status codes: https://fastapi.tiangolo.com/tutorial/response-status-code/
- Handling errors: https://fastapi.tiangolo.com/tutorial/handling-errors/
- Pydantic models: https://docs.pydantic.dev/latest/concepts/models/ and fields: https://docs.pydantic.dev/latest/concepts/fields/

## Concepts
- **Type hints are the API contract.** FastAPI reads your function signature and decides where each argument comes from:
  - a name in the path such as `/{id}` becomes a **path param**
  - a simple type (`int`, `str`, `bool`) that isn't in the path becomes a **query param**
  - a Pydantic model becomes the **JSON body**

  This is like Zod + tRPC in one: the same types validate input, shape output, and generate docs.
- **Pydantic is Zod for Python.** A `BaseModel` validates and coerces input. Invalid input gets an automatic **422** with field-level error details. You don't write that code yourself.
- **Input and output are different models.** Clients send `CategoryCreate` (no `id`) and receive `CategoryRead` (with `id`). `response_model` / the return annotation *filters* the output, so a password hash can never leak by accident. Think of it as "DTOs", or the different `type`s you'd use for form values and API responses.
- **Status codes have meaning.** `201` for create, `204` for delete (no body), `404` when the resource isn't there, `409` for a conflict (duplicate), `422` for validation (automatic). Set them with `status_code=status.HTTP_201_CREATED` on the decorator and raise `HTTPException` for errors.
- **`Annotated[int, Query(ge=1, le=100)]`** is the modern way to add constraints. Prefer it over default-value style.
- **`def` vs `async def`.** Use `async def` only if you `await` something inside. A plain `def` runs in a thread pool. Since we use sync SQLAlchemy later, most of your endpoints will be plain `def`. Read https://fastapi.tiangolo.com/async/ once.

## Tasks
This is a throwaway playground. Delete it after this lesson.
1. `GET /hello/{name}` returns `{"message": "Hello <name>"}`.
2. `GET /items?skip=0&limit=10`. Constrain `limit` to 1–100 with `Annotated` + `Query`, then try `limit=500` and look at the 422 response.
3. `POST /echo` takes a Pydantic model `Echo(text: str = Field(min_length=1, max_length=50), count: int = Field(gt=0))` and returns it with status **201**.
4. `GET /fail/{n}` raises `HTTPException(404, "not found")` when `n > 10`.
5. Look at every endpoint in `/docs` and compare the schemas there to your code.

## Hints
<details><summary>Why is my body param being treated as a query param?</summary>
Only Pydantic models (or params marked with `Body()`) are read from the body. A bare `str` is a query param.
</details>
<details><summary>Where do I import status from?</summary>
`from fastapi import status`. Then use `status.HTTP_201_CREATED` instead of magic numbers.
</details>

## Done when
- You can say, without looking, where each argument of an endpoint comes from.
- `/echo` returns 201, and invalid input returns a 422 with a clear `detail`.
- `/fail/11` returns 404 with `{"detail": "not found"}`.

## Review questions
- What's the difference between 400 and 422? Who returns each one?
- Why should `response_model` differ from the input model?
- When would you return 409 instead of 400?

## Ready for review
- No commit needed. Delete the playground, or keep it on a throwaway branch.
- Self-review: for each endpoint, say out loud where every argument comes from, and which status code each outcome returns.
