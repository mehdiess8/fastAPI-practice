# FastAPI Practice Project — Simple Social Feed

A small full-stack practice project built to refresh my knowledge of **FastAPI**. It's a simple social-style app where users can register, log in, upload images/videos, and browse a shared feed.

The backend is a FastAPI API with JWT auth and SQLite. Media is stored via **ImageKit**. The frontend is a lightweight **Streamlit** client.

## Features

- User registration and JWT login (via [FastAPI Users](https://fastapi-users.github.io/fastapi-users/))
- Upload images and videos to ImageKit
- View a shared feed with captions
- Delete your own posts
- ImageKit URL transformations for consistent media display in the feed

## Tech Stack

- **FastAPI** — REST API
- **FastAPI Users** — authentication and user management
- **SQLAlchemy + aiosqlite** — async SQLite database
- **ImageKit** — media upload and CDN delivery
- **Streamlit** — simple frontend UI
- **uv** — dependency and environment management

## Project Structure

```
fastapi/
├── app/
│   ├── app.py        # FastAPI routes (upload, feed, delete)
│   ├── db.py         # SQLAlchemy models and database setup
│   ├── users.py      # Auth configuration (JWT, user manager)
│   ├── images.py     # ImageKit client setup
│   ├── schemas.py    # Pydantic schemas
│   └── frontend.py   # Streamlit UI
├── main.py           # Entry point to run the API server
├── pyproject.toml
├── uv.lock
└── .env.example
```

## Prerequisites

- Python 3.12+
- [uv](https://docs.astral.sh/uv/) installed
- An [ImageKit](https://imagekit.io/) account with API keys

## Setup

1. **Clone the repo**

   ```bash
   git clone https://github.com/mehdiess8/fastAPI-practice.git
   cd fastapi
   ```

2. **Install dependencies**

   ```bash
   uv sync
   ```

3. **Configure environment variables**

   Copy the example env file and fill in your values:

   ```bash
   cp .env.example .env
   ```

   Required variables:

   | Variable | Description |
   |----------|-------------|
   | `IMAGEKIT_PRIVATE_KEY` | ImageKit private API key |
   | `IMAGEKIT_PUBLIC_KEY` | ImageKit public API key |
   | `IMAGEKIT_URL_ENDPOINT` | Your ImageKit URL endpoint (e.g. `https://ik.imagekit.io/your_id`) |
   | `SECRET` | Secret key used for JWT signing |

## Running the App

You need **two terminals** — one for the API, one for the frontend.

**Terminal 1 — API server** (runs on port 8080):

```bash
uv run main.py
```

Or:

```bash
uv run uvicorn app.app:app --host 0.0.0.0 --port 8080 --reload
```

**Terminal 2 — Streamlit frontend**:

```bash
uv run streamlit run app/frontend.py
```

Then open the Streamlit URL in your browser (usually `http://localhost:8501`).

## API Endpoints

### Auth (FastAPI Users)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/auth/register` | Register a new user |
| POST | `/auth/jwt/login` | Log in and get a JWT token |
| GET | `/users/me` | Get current user (requires auth) |

### App

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/upload` | Upload media (requires auth) |
| GET | `/feed` | Get all posts (requires auth) |
| DELETE | `/posts/{post_id}` | Delete a post (owner only) |

Interactive API docs are available at `http://localhost:8080/docs` when the server is running.

## Notes

- The SQLite database (`test.db`) is created automatically on startup and is gitignored.
- `.env` is gitignored — never commit real API keys or secrets.
- This is a **learning/practice project**, not production-ready. Things like migrations (Alembic), tests, and proper deployment config are intentionally kept minimal.

## What I Practiced

- FastAPI routing, dependencies, and lifespan events
- Async SQLAlchemy with SQLite
- JWT authentication with FastAPI Users
- File uploads with `UploadFile`
- Integrating a third-party SDK (ImageKit v4)
- Connecting a simple frontend to a FastAPI backend
