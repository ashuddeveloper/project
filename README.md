# DSA Roadmap

A full-stack web application for tracking your Data Structures & Algorithms learning journey. Covers 30 curated topics from Time/Space Complexity through Network Flow and Computational Geometry, with curated YouTube resources, LeetCode problems, progress tracking, and personal notes.

## Tech Stack

| Layer    | Technology                          |
|----------|-------------------------------------|
| Frontend | Next.js 14 (App Router), TypeScript, Tailwind CSS |
| Backend  | FastAPI, SQLAlchemy 2.x (sync), Alembic |
| Database | MySQL 8.0                           |
| Auth     | JWT (OAuth2 password flow)          |
| Infra    | Docker Compose                      |

## Quick Start

```bash
git clone <repo-url>
cd dsa-roadmap-app

# Copy and adjust environment if needed (defaults work for local Docker)
# cp .env.example .env

docker compose up --build
```

Services start in this order:
1. `mysql` — MySQL 8.0 on port 3306
2. `backend` — FastAPI on port 8000 (waits for MySQL health check)
3. `seed` — one-shot container that seeds 30 topics (idempotent)
4. `frontend` — Next.js on port 3000

Open **http://localhost:3000**, register an account, and start learning.

## Project Structure

```
dsa-roadmap-app/
├── backend/
│   ├── app/
│   │   ├── main.py          # FastAPI app + lifespan
│   │   ├── database.py      # SQLAlchemy engine
│   │   ├── models.py        # ORM models (6 tables)
│   │   ├── schemas.py       # Pydantic request/response models
│   │   ├── auth.py          # JWT helpers
│   │   ├── routes/          # API routers
│   │   ├── seed.py          # DB seeder (30 topics)
│   │   └── seed_part*.py    # Topic data split across 6 files
│   ├── alembic/             # DB migrations
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/
│   ├── app/
│   │   ├── (auth)/          # login, register (no navbar)
│   │   └── (protected)/     # dashboard, roadmap, topics, profile
│   ├── components/          # Reusable UI components
│   ├── context/             # AuthContext, ProgressContext
│   ├── lib/                 # API client, TypeScript types
│   └── Dockerfile
└── docker-compose.yml
```

## API Overview

All endpoints are under `http://localhost:8000/api`.

| Method | Path                          | Description                     |
|--------|-------------------------------|---------------------------------|
| POST   | `/auth/register`              | Register new user               |
| POST   | `/auth/token`                 | Login (returns JWT)             |
| GET    | `/auth/me`                    | Current user info               |
| GET    | `/topics`                     | List all 30 topics              |
| GET    | `/topics/{id}`                | Topic detail with resources + problems |
| GET    | `/progress/summary`           | Overall + per-level stats       |
| GET    | `/progress`                   | All topic progress for user     |
| POST   | `/progress/{topic_id}/view`   | Mark topic as viewed            |
| PUT    | `/progress/{topic_id}`        | Update progress status          |
| GET    | `/notes/{topic_id}`           | Get note for topic              |
| POST   | `/notes`                      | Create note                     |
| PUT    | `/notes/{id}`                 | Update note                     |

Interactive API docs: **http://localhost:8000/docs**

## Development

### Backend only

```bash
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# Start MySQL
docker run -d --name dsa-mysql -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=dsa_roadmap -e MYSQL_USER=dsa_user \
  -e MYSQL_PASSWORD=dsa_password -p 3306:3306 mysql:8.0

# Run migrations
PYTHONPATH=. alembic upgrade head

# Seed data
DATABASE_URL="mysql+mysqlconnector://dsa_user:dsa_password@localhost/dsa_roadmap" \
  python -m app.seed

# Start server
uvicorn app.main:app --reload --port 8000
```

### Frontend only

```bash
cd frontend
npm install
NEXT_PUBLIC_API_URL=http://localhost:8000/api npm run dev
```

## Troubleshooting

**Seed container exits immediately with "Topics already seeded"**
This is expected on restart — the seed is idempotent and skips if data exists.

**Frontend shows blank page / network errors**
Check `NEXT_PUBLIC_API_URL` env var in `docker-compose.yml`. It must point to where the browser can reach the backend (default: `http://localhost:8000/api`).

**MySQL connection refused on backend startup**
The backend container has a health-check dependency on MySQL. If MySQL is slow to start, the backend will retry. If it fails consistently, run `docker compose logs mysql`.

**"Table doesn't exist" errors**
Alembic migrations run automatically at backend startup (`alembic upgrade head` in the entrypoint). Check `docker compose logs backend` for migration errors.
