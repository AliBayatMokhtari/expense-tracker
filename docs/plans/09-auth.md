# 09 · Authentication + ownership

## Goal
You'll add user accounts, password hashing, JWT login, and a rule that **every user only ever sees their own categories and transactions**. This is PRD Phase 4.

## Read first
- FastAPI security intro: https://fastapi.tiangolo.com/tutorial/security/
- OAuth2 with password flow: https://fastapi.tiangolo.com/tutorial/security/simple-oauth2/
- OAuth2 with password hashing + JWT: https://fastapi.tiangolo.com/tutorial/security/oauth2-jwt/
- JWT introduction: https://jwt.io/introduction
- PyJWT usage: https://pyjwt.readthedocs.io/en/stable/usage.html
- pwdlib: https://frankie567.github.io/pwdlib/
- OWASP Password Storage Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
- OWASP Broken Object Level Authorization (BOLA): https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/

## Concepts
- **Hashing is not encryption.** You never store or recover a password, you only verify it. Argon2 is slow on purpose, to resist brute force. `pwdlib`'s `PasswordHash.recommended()` handles the salt and parameters.
- **A JWT is a signed claim, not a secret.** Anyone can base64-decode the payload, so never put sensitive data in it. Payload: `sub` (the user id as a string), `exp`, and optionally `iat`. The signature proves the server issued it. As a frontend dev you've stored these tokens; now you're the one issuing them.
- **`OAuth2PasswordBearer(tokenUrl="/auth/login")`** reads `Authorization: Bearer <token>` and makes the Swagger "Authorize" button work. Login uses `OAuth2PasswordRequestForm` (form fields `username` + `password`, where username = email). That's the OAuth2 spec, and it's why Swagger can log you in.
- **`get_current_user` is a dependency**: decode the token, load the user, raise 401 if anything fails. Every protected router depends on it. `CurrentUser = Annotated[User, Depends(get_current_user)]`.
- **Authentication vs authorization.** AuthN asks "who are you?" (401). AuthZ asks "may you touch this?". For another user's resource, return **404, not 403**, so you don't reveal that the id exists.
- **Ownership goes in every query, not in an `if` after the fetch.** The repository's `get(id, user_id)` filters `WHERE id = :id AND user_id = :user_id`. If you forget one place, that's the #1 API vulnerability (BOLA). Passing `user_id` explicitly through the service into the repository makes it hard to forget.
- **Uniqueness becomes per user.** Two users can both have a "Food" category: `UniqueConstraint("user_id", "name")` (or your `lower(name)` index plus `user_id`).
- **Same error for login failures.** "Wrong email" and "wrong password" both return the same 401 message, so attackers can't enumerate emails.
- **Migrating existing data.** Your tables already have rows with no `user_id`. In dev, the simplest option is `docker compose down -v` and recreating the DB. Know the real-world approach too: add the column as nullable, backfill it, then set NOT NULL, in one migration or across several.
- **The profile and the password are separate actions.** `PATCH /users/me` edits profile data (`full_name`, `email`). Changing the password is a security action: it gets its own endpoint, `POST /users/me/password`, which requires the current password, so a stolen token alone can't lock the owner out. Mixing the two in one PATCH is a common design mistake.
- **Existing tokens survive a password change.** A stateless JWT stays valid until `exp`. That's an accepted limitation for now. Revocation comes with refresh tokens (lesson 14).

## Tasks
1. Add `pwdlib[argon2]`, `pyjwt`, and `email-validator` (already installed) to requirements.
2. Create the model `User`: `id`, `email` (unique, store it lowercased), `hashed_password`, `created_at` (PRD section 3), and `full_name` (optional, `String(100)`, nullable). `full_name` is an addition to the PRD, so that "update profile" has something to update.
3. Add `user_id` (FK → users, `ondelete="CASCADE"`, indexed) to categories and transactions. Change the category uniqueness to per user. Write the migration and **read it**.
4. Create `core/security.py` with `hash_password`, `verify_password`, `create_access_token(sub)`, and `decode_token(token)`. Use the settings from lesson 05.
5. Schemas:
   - `UserCreate`: `EmailStr`, password with `min_length=8`, optional `full_name`
   - `UserRead`: `id`, `email`, `full_name`, `created_at`, and no password!
   - `UserUpdate`: optional `full_name` and `email`, with **no password field**
   - `PasswordChange`: `current_password`, `new_password` (`min_length=8`)
   - `Token`: `access_token`, `token_type="bearer"`
6. Endpoints:
   | Method | Path | Notes |
   | --- | --- | --- |
   | POST | `/auth/register` | 201 `UserRead`; 409 if the email exists |
   | POST | `/auth/login` | form data → `Token`; 401 on bad credentials |
   | GET | `/users/me` | needs auth |
   | PATCH | `/users/me` | update `full_name` and/or `email`; 409 if the new email belongs to someone else |
   | POST | `/users/me/password` | 204; 400 if `current_password` is wrong or `new_password` equals the current one |
7. Create `get_current_user` in `api/deps.py`. Protect the categories and transactions routers (`dependencies=` at the router level, or `CurrentUser` per endpoint).
8. Pass `current_user.id` through every service → repository call. Creating a transaction must also check that the `category_id` belongs to **this** user.
9. Update your tests. Every category and transaction test now needs a logged-in user. Add a `user` fixture and an `auth_client` fixture (a client with the `Authorization` header already set) to `conftest.py`, and switch the existing tests to it. Then write `tests/test_auth.py` and `tests/test_users.py`.

## Hints
<details><summary>Decode errors</summary>
Catch `jwt.InvalidTokenError`. It's the base class for expired tokens, bad signatures, and malformed tokens. Return 401 with the header `WWW-Authenticate: Bearer`.
</details>
<details><summary>Checking "new password equals the current one"</summary>
You can't compare it to the hash directly. Use `verify_password(new_password, user.hashed_password)`: if that returns true, it's the same password.
</details>
<details><summary>Changing the email to your own current email</summary>
Same trap as category renames in lesson 02: exclude yourself from the uniqueness check, so that's a 200, not a 409.
</details>

## Done when
Every item below has a test, and `pytest` passes locally and in CI:
- Register → login in Swagger → the "Authorize" padlock works → `/users/me` returns you.
- User A creates a category. User B calls `GET /categories/{A's id}` → **404**. User B creates a transaction using A's `category_id` → 422.
- No token, an expired token, or a tampered token → 401.
- `PATCH /users/me` with another user's email → 409. With only `full_name` → the email is unchanged.
- `PATCH /users/me` with a `password` field doesn't change the password (the field is ignored or rejected).
- Password change with a wrong current password → 400. With the same password → 400. A valid change → 204, after which login works with the new password and fails with the old one.
- The `users` table holds only argon2 hashes (`$argon2id$...`).
- `UserRead` never includes `hashed_password` (check the `/docs` schema).

## Review questions
- Why 404 instead of 403 for someone else's resource?
- Where would a missing `user_id` filter hurt the most? How would a test catch it? (Lesson 12.)
- What are the tradeoffs of a 30-minute access token with no refresh token? (Lesson 14.)
- Why is the JWT secret a `SecretStr`, and what happens to every token if you rotate it?
- Why does the password change require the current password, even though the user is already authenticated?

## Ready for review
- Commit: `lesson 09: auth + ownership`. CI is green.
- This is the most security-sensitive review. The reviewer looks at:
  - the `user_id` filter in **every** repository query (go through them one by one)
  - 404, not 403, for other users' data
  - identical login error messages
  - no password field on `UserUpdate`
  - the current-password check on the password change
  - no hash in any response
  - the migration that added `user_id`
