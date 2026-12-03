# Project: Wallet API

A Personal Expense Tracker API built with FastAPI.

## 1. Project Overview

Build a REST API that allows users to manage their personal finances, track expenses, organize transactions into categories, and generate financial reports.

The goal is to learn backend development through a practical project, starting with basic APIs and gradually introducing real-world backend concepts.

## 2. Core Features

### Users

- Register a new account.
- Login and authenticate.
- Get user profile.
- Update user profile.

### Categories

- Create expense categories (Food, Transport, Shopping, etc.).
- Update categories.
- Delete categories.
- List categories.

### Transactions

- Create income transactions.
- Create expense transactions.
- Update transactions.
- Delete transactions.
- List transactions with pagination.
- Filter by category, date range, and transaction type.

### Financial Reports

- Get total income.
- Get total expenses.
- Calculate current balance.
- Get monthly expenses.
- Group expenses by category.

## 3. Database Design

Start with these four tables.

### Users

| Column          | Type     |
| --------------- | -------- |
| id              | UUID     |
| email           | String   |
| hashed_password | String   |
| created_at      | DateTime |

### Categories

| Column  | Type      |
| ------- | --------- |
| id      | UUID      |
| name    | String    |
| user_id | UUID (FK) |

### Transactions

| Column           | Type             |
| ---------------- | ---------------- |
| id               | UUID             |
| title            | String           |
| amount           | Decimal          |
| type             | income / expense |
| category_id      | UUID (FK)        |
| user_id          | UUID (FK)        |
| transaction_date | DateTime         |
| created_at       | DateTime         |

### Budgets (Advanced Feature)

| Column        | Type      |
| ------------- | --------- |
| id            | UUID      |
| user_id       | UUID (FK) |
| category_id   | UUID (FK) |
| monthly_limit | Decimal   |
| month         | Integer   |
| year          | Integer   |

## 4. API Endpoints

| Method | Endpoint           | Purpose            |
| ------ | ------------------ | ------------------ |
| POST   | /auth/register     | Register           |
| POST   | /auth/login        | Login              |
| GET    | /users/me          | Current user       |
| GET    | /categories        | List categories    |
| POST   | /categories        | Create category    |
| PATCH  | /categories/{id}   | Update category    |
| DELETE | /categories/{id}   | Delete category    |
| GET    | /transactions      | List transactions  |
| POST   | /transactions      | Create transaction |
| GET    | /transactions/{id} | Get transaction    |
| PATCH  | /transactions/{id} | Update transaction |
| DELETE | /transactions/{id} | Delete transaction |
| GET    | /reports/summary   | Financial summary  |
| GET    | /reports/monthly   | Monthly report     |

## 5. Technology Stack

| Technology     | Purpose              |
| -------------- | -------------------- |
| FastAPI        | Web framework        |
| PostgreSQL     | Database             |
| SQLAlchemy 2.0 | ORM                  |
| Pydantic       | Validation           |
| Alembic        | Database migrations  |
| JWT            | Authentication       |
| pytest         | Testing              |
| Docker Compose | Local infrastructure |

Introduce each technology gradually instead of installing everything immediately.

## 6. Learning Roadmap

### Phase 1 - Basic API

Learn:

- FastAPI application setup.
- Path and query parameters.
- Request bodies.
- Pydantic schemas.
- HTTP status codes.
- Exception handling.

Deliverable: Category and transaction APIs using in-memory data.

### Phase 2 - Database

Learn:

- PostgreSQL.
- SQLAlchemy models.
- Relationships (one-to-many).
- Database sessions.
- CRUD operations.
- Alembic migrations.

Deliverable: Persist all data in PostgreSQL.

### Phase 3 - Architecture

Learn:

- Routers.
- Services.
- Repositories.
- Dependency injection.
- Separation of concerns.

Deliverable: Refactor your application into a maintainable architecture.

### Phase 4 - Authentication

Learn:

- Password hashing.
- JWT access tokens.
- OAuth2 password bearer.
- Authentication dependencies.
- Authorization and ownership.

Deliverable: Each user can only access their own transactions and categories.

### Phase 5 - Advanced Queries

Learn:

- Pagination.
- Filtering.
- Sorting.
- Aggregations.
- Database transactions.
- Efficient SQL queries.

Deliverable: Financial reports and advanced transaction filtering.

### Phase 6 - Production Readiness

Learn:

- pytest.
- Integration testing.
- Docker.
- Environment configuration.
- Logging.
- Error handling.

Deliverable: A Dockerized, tested API ready for deployment.

## 7. First Assignment: Category API

### Objective

Build a Category API using FastAPI without connecting to a database.

### Requirements

1. Create a category.
2. Each category must have:
   - ID
   - Name
   - Description
3. Return all categories.
4. Get a category by ID.
5. Update a category.
6. Delete a category.
7. Return HTTP 404 when a category doesn't exist.
8. Return HTTP 409 if a category with the same name already exists.

### Constraints

- Don't use a database yet.
- Store categories in a Python list or dictionary.
- Use Pydantic for request validation.
- Use appropriate HTTP status codes.
- Keep your code organized.

### Expected API

| Method | Endpoint         | Description     |
| ------ | ---------------- | --------------- |
| POST   | /categories      | Create category |
| GET    | /categories      | List categories |
| GET    | /categories/{id} | Get category    |
| PATCH  | /categories/{id} | Update category |
| DELETE | /categories/{id} | Delete category |

## 8. Mentorship and Code Review

The goal is to learn backend engineering, not just FastAPI syntax.

After completing each assignment, review your implementation based on:

- Architecture and code organization.
- Python and FastAPI best practices.
- API design.
- Database design.
- Edge cases and potential bugs.
- Code quality and maintainability.

Prefer hints and explanations over immediately providing complete solutions.

## 9. First Milestone

Complete the Category API without using a database.

Once the implementation is ready, review it before moving to PostgreSQL.
