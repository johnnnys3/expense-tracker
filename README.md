# Expense Tracker

![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![Celery](https://img.shields.io/badge/Celery-37814A?logo=celery&logoColor=white)
![License](https://img.shields.io/badge/license-unspecified-lightgrey)

A full-stack app for logging expenses and seeing totals by month/category. Flask + PostgreSQL API with JWT auth and a Celery-based account-deletion pipeline, plus a React SPA on top.

## Features

- Expense logging with category and recurring-rule support
- JWT authentication with per-IP auth rate limiting
- Monthly/category expense summaries with pagination and filtering
- Soft-delete accounts with a 30-day grace period before an automated purge
- Input validation on all write paths
- 95 automated tests, run on every push/PR via GitHub Actions

## Tech Stack

- Flask (app-factory pattern, blueprints per resource)
- PostgreSQL + SQLAlchemy 2.0
- Alembic for schema migrations
- Flask-JWT-Extended
- Flask-Limiter (Redis-backed)
- Celery + Redis for the account-purge background job
- React 19 + Vite + React Router frontend

## Installation

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt

brew services start postgresql@17
brew services start redis
createdb expense_tracker

cp .env.example .env   # fill in SECRET_KEY, DATABASE_URL, CELERY_BROKER_URL

alembic upgrade head
```

Frontend:

```bash
cd frontend
npm install
```

## Usage

```bash
python run.py           # or: flask --app run run
```

Background worker (purges soft-deleted accounts after their grace period):

```bash
celery -A app.celery_app worker --beat --loglevel=info
```

Frontend dev server:

```bash
cd frontend
npm run dev
```

Tests (in-memory SQLite, no Postgres required):

```bash
pytest
```

API summary (all routes except `/auth/register` and `/auth/login` require `Authorization: Bearer <token>`):

| Method | Route | Notes |
|---|---|---|
| POST | `/auth/register` | Returns a token immediately (auto-login) |
| POST | `/auth/login` | |
| GET / DELETE | `/auth/me` | DELETE soft-deletes with a 30-day grace period |
| POST / GET | `/categories` | Per-user; names unique per user |
| POST / GET | `/recurring-rules` | Pattern only, doesn't pre-generate `transactions` rows |
| POST / GET | `/transactions` | Filters: `category_id`, `month=YYYY-MM`; pagination: `page`, `limit` |
| GET | `/transactions/summary` | Totals grouped by category |

## Project Structure

```text
.
├── app/                 # Flask app (blueprints, models, validation)
├── frontend/             # React SPA (Vite + React Router)
├── alembic/              # Schema migrations
├── Dockerfile
└── README.md
```

## Contributing

Contributions are welcome. Fork the repository, create a feature branch, and open a pull request describing your changes.

## License

No license specified.
