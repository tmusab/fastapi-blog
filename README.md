# FastAPI Blog Platform

A full-stack blog application built with **FastAPI** and **async SQLAlchemy 2.0**. It exposes a REST API for users and posts and also serves server-rendered HTML pages.

## Features

- **REST API:** full CRUD for users and posts, with pagination
- **Authentication:** JWT access tokens, Argon2 password hashing
- **Password reset:** time-limited reset tokens sent by email (async, via aiosmtplib)
- **Profile pictures:** image processing with Pillow, storage on AWS S3 (boto3), upload size limit
- **Database:** SQLite or PostgreSQL, schema managed with Alembic migrations
- **Frontend:** Jinja2 templates, Bootstrap 5, vanilla JavaScript
- **Tests:** pytest with an async HTTP client (httpx); S3 is mocked with moto

## Tech Stack

Python · FastAPI · Pydantic · SQLAlchemy (async) · Alembic · SQLite / PostgreSQL · PyJWT · pwdlib (Argon2) · aiosmtplib · Pillow · boto3 · Jinja2 · pytest · uv

## Project Structure

```
main.py          # App setup, HTML page routes, error handlers
routers/         # API routes: users.py, posts.py
models.py        # SQLAlchemy models
schemas.py       # Pydantic schemas
auth.py          # JWT creation and verification, password hashing
database.py      # Async engine and session
config.py        # Settings loaded from .env
email_utils.py   # Password-reset emails
image_utils.py   # Image processing and S3 upload
alembic/         # Database migrations
templates/       # Jinja2 pages and email templates
static/          # CSS, JS, icons
tests/           # pytest suite
```

## Getting Started

Requires Python 3.14 and [uv](https://docs.astral.sh/uv/).

1. Install dependencies:
   ```bash
   uv sync
   ```
2. Create a `.env` file in the project root:
   ```env
   DATABASE_URL=sqlite+aiosqlite:///./blog.db
   SECRET_KEY=change-me
   S3_BUCKET_NAME=your-bucket
   S3_ACCESS_KEY_ID=...
   S3_SECRET_ACCESS_KEY=...
   ```
   Mail settings (`MAIL_SERVER`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_FROM`) are optional; see `config.py` for all options.
3. Apply database migrations:
   ```bash
   uv run alembic upgrade head
   ```
4. Start the server:
   ```bash
   uv run fastapi dev main.py
   ```
   The site runs at http://localhost:8000 and the interactive API docs at http://localhost:8000/docs.

## Running Tests

```bash
uv run pytest
```
