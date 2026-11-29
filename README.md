# Task API

[![CI](https://github.com/rcayroc02/API-task-manager/actions/workflows/ci.yml/badge.svg)](https://github.com/rcayroc02/API-task-manager/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/python-3.12%20%7C%203.13-blue)
![Coverage](https://img.shields.io/badge/coverage-98%25-brightgreen)
![mypy](https://img.shields.io/badge/mypy-strict-blue)
[![Ruff](https://img.shields.io/badge/code%20style-ruff-261230)](https://github.com/astral-sh/ruff)
[![Live demo](https://img.shields.io/badge/demo-live%20on%20Render-46E3B7)](https://api-task-manager-rrpl.onrender.com/docs)

A RESTful task management API built with **FastAPI** and **PostgreSQL**. It features JWT authentication, per-user task isolation, pagination, filtering, database migrations, automated tests and a CI pipeline.

**[Live demo (Swagger UI)](https://api-task-manager-rrpl.onrender.com/docs)**: register, log in with *Authorize* and try the endpoints.
The free tier sleeps when idle, so the first request may take ~30 seconds.

## Features

- User registration and login with **JWT** access tokens
- Passwords hashed with **Argon2**
- Full **CRUD** for tasks, protected by authentication
- **Ownership rules:** every user can only see and modify their own tasks
- Pagination, status filtering and sorting on the task list
- Partial updates with `PATCH`
- Database migrations with **Alembic**
- Automated tests with **pytest** and coverage reporting
- Linting and formatting with **Ruff**, strict static typing with **mypy**
- **CI** with GitHub Actions on Python 3.12 and 3.13 (lint, types, migrations, tests, Docker build)
- Fully containerized with **Docker Compose**
- Interactive API documentation (Swagger UI) generated automatically

## Tech stack

| Area | Technology |
|---|---|
| Language | Python 3.12 |
| Framework | FastAPI |
| Database | PostgreSQL 16 |
| ORM / Migrations | SQLAlchemy 2.0, Alembic |
| Validation / Settings | Pydantic v2, pydantic-settings |
| Auth | PyJWT, pwdlib (Argon2) |
| Testing | pytest, pytest-cov, httpx |
| Quality | Ruff, mypy (strict) |
| DevOps | Docker, Docker Compose, GitHub Actions |

## Project structure

```
.
├── app/
│   ├── main.py             # Application entry point
│   ├── config.py           # Settings loaded from environment variables
│   ├── database.py         # Engine, session and get_db dependency
│   ├── exceptions.py       # Domain exceptions
│   ├── models/             # SQLAlchemy models (User, Task)
│   ├── schemas/            # Pydantic schemas (request / response)
│   ├── routers/            # HTTP endpoints
│   ├── services/           # Business logic and database queries
│   └── auth/               # Password hashing, JWT, current-user dependency
├── alembic/                # Database migrations
├── tests/                  # Automated tests
├── Dockerfile
├── docker-compose.yml
├── requirements.txt        # Runtime dependencies (used by the Docker image)
├── requirements-dev.txt    # Runtime + tests and quality tools
└── .github/workflows/ci.yml
```

The code follows a layered design: **routers** handle HTTP, **services** hold the business rules, and **models** map to the database. Services do not know about HTTP; they raise domain exceptions that are translated into responses in one central place.

## Getting started

### Option 1: Docker (recommended)

```bash
git clone https://github.com/rcayroc02/API-task-manager.git
cd API-task-manager
cp .env.example .env        # then set a real SECRET_KEY
docker compose up --build
```

The API will be available at <http://localhost:8000/docs>. Migrations are applied automatically on startup.

> The database credentials in `docker-compose.yml` are for local development only.

### Option 2: Local Python environment

Requires Python 3.12 or newer and a running PostgreSQL instance.

```bash
git clone https://github.com/rcayroc02/API-task-manager.git
cd API-task-manager
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt
cp .env.example .env        # set DATABASE_URL and a real SECRET_KEY
alembic upgrade head
uvicorn app.main:app --reload
```

The API will be available at <http://localhost:8000/docs>.


## API overview

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| `GET` | `/health` | Health check | No |
| `POST` | `/auth/register` | Create an account | No |
| `POST` | `/auth/login` | Get an access token | No |
| `GET` | `/auth/me` | Current user profile | Yes |
| `POST` | `/tasks` | Create a task | Yes |
| `GET` | `/tasks` | List your tasks | Yes |
| `GET` | `/tasks/{id}` | Get one task | Yes |
| `PATCH` | `/tasks/{id}` | Update a task partially | Yes |
| `DELETE` | `/tasks/{id}` | Delete a task | Yes |

### List query parameters

| Parameter | Values | Default |
|---|---|---|
| `status` | `pending`, `in_progress`, `done` | all |
| `order_by` | `created_at`, `due_date` | `created_at` |
| `direction` | `asc`, `desc` | `asc` |
| `limit` | 1 to 100 | 20 |
| `offset` | 0 or more | 0 |

When ordering by `due_date`, tasks without a due date are placed last.




## Deployment

The API is deployed for free with **Render** (Docker web service) and **Neon** (PostgreSQL). Every push to `main` redeploys automatically.

1. Create a Neon project and copy its connection string (it must end with `?sslmode=require`).
2. In Render, choose **New +, Web Service**, select this repository and use the **Docker** runtime with the **Free** plan.
3. Set the environment variables below and use `/health` as the health check path.
4. Deploy. Migrations run on startup (`alembic upgrade head`).

The same setup is described in [`render.yaml`](render.yaml), which can be used as a Render Blueprint instead of the manual steps.

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string (`postgres://` and `postgresql://` are converted automatically) |
| `SECRET_KEY` | Long random string used to sign JWTs |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Token lifetime, `30` by default |

## Running tests

```bash
pip install -r requirements-dev.txt
pytest --cov=app --cov-report=term-missing
```

Tests use an in-memory SQLite database, so no Docker or PostgreSQL is required. Each test starts with empty tables and does not depend on the others.

Current coverage: **98%** (the CI fails below 90%).

The suite covers authentication, password hashing and JWT handling, the full task CRUD, pagination, filtering, validation errors and, importantly, **isolation between users**.

## Code quality and CI

```bash
ruff check .
ruff format --check .
mypy
```

On every push to `main` and on every pull request, GitHub Actions runs these steps on Python 3.12 and 3.13:

1. Installs dependencies
2. Runs Ruff (lint and format check)
3. Runs mypy in strict mode
4. Applies the migrations to a real PostgreSQL service
5. Checks that the models and the migrations are in sync (`alembic check`)
6. Runs the tests with a minimum coverage threshold (90%)
7. Builds the Docker image


