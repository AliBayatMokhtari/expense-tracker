# 05 · Configuration

## Goal
You'll have one typed `Settings` object that loads configuration from environment variables and `.env`, injected wherever it's needed. No more `os.getenv` scattered through the code.

## Read first
- FastAPI settings guide: https://fastapi.tiangolo.com/advanced/settings/
- pydantic-settings: https://docs.pydantic.dev/latest/concepts/pydantic_settings/
- The Twelve-Factor App, Config: https://12factor.net/config
- `SecretStr`: https://docs.pydantic.dev/latest/api/types/#pydantic.types.SecretStr

## Concepts
- **Config lives in the environment, not the code.** The same Docker image runs in dev, CI, and prod. Only the env vars change. It's the backend version of `import.meta.env` / `process.env`, except it's validated.
- **`BaseSettings` is a Pydantic model that reads env vars.** Missing required vars crash the app *at startup* with a clear error. That beats crashing on the first request.
- **Cache it.** Wrap it in `@lru_cache def get_settings() -> Settings`. Then `.env` is parsed once, and tests can override `get_settings` through FastAPI's dependency overrides.
- **Mark secrets.** Typing `SecretStr` keeps the value out of logs and reprs. Call `.get_secret_value()` only where you really need it.
- **Build the DB URL from parts, or accept a full URL?** Accept a full `DATABASE_URL`. That's what every hosting platform gives you.

## Tasks
1. Create `app/core/config.py` with a `Settings(BaseSettings)` class:
   - `app_name: str = "Wallet API"`
   - `environment: Literal["local", "test", "production"] = "local"`
   - `debug: bool = False`
   - `database_url: str` (required)
   - `jwt_secret_key: SecretStr` (required; used in lesson 09)
   - `jwt_algorithm: str = "HS256"`
   - `access_token_expire_minutes: int = 30`
   - `cors_origins: list[str] = []`
   - `log_level: str = "INFO"`
   - `model_config = SettingsConfigDict(env_file=".env", extra="ignore")`
2. Add `get_settings()` with `@lru_cache`.
3. Fill in `backend/.env.example` with every variable, using dummy values, and create your real `backend/.env`.
4. Use `settings.app_name` in `FastAPI(title=...)`.
5. Generate a real secret with `python -c "import secrets; print(secrets.token_urlsafe(64))"`.

## Hints
<details><summary>Which .env does the API read: root or backend?</summary>
`env_file=".env"` is relative to the **working directory**, and you run the app from `backend/`. Keep `backend/.env` for the app and the root `.env` for Compose. In lesson 13, Compose passes the env to the container directly.
</details>
<details><summary>How do I pass a list in an env var?</summary>
As JSON: `CORS_ORIGINS='["http://localhost:5173"]'`.
</details>

## Done when
- Removing `DATABASE_URL` from `.env` makes the app fail at startup with a clear validation error.
- `print(get_settings())` doesn't show the JWT secret.
- `.env` is git-ignored and `.env.example` is committed.

## Review questions
- Why `lru_cache` instead of a module-level `settings = Settings()`? (Hint: tests.)
- What should happen if `ENVIRONMENT=production` and `DEBUG=true`? Would you validate against that?

## Ready for review
- Commit: `lesson 05: typed settings`.
- `pytest` passes. CI has no `.env`, so set the required vars in the workflow's `env:` block with dummy values. That's your first taste of "config comes from the environment".
- Reviewer looks at:
  - required vs defaulted fields
  - `SecretStr` on the JWT secret
  - `lru_cache`
  - that nothing calls `os.getenv` directly
