# Smart Shopping Assistant

This repo provides an async, cache-backed Django API that returns product cards from Google Shopping (via SerpAPI or a lightweight HTML fallback) given a query string.

## Quick start (Docker)

1. Copy `.env.example` to `.env` and fill values (especially SERPAPI_KEY if you have one).

2. Build and run:

```bash
docker-compose up --build
```

3. Query the API:

```
GET http://localhost:8000/api/search/?q=365+WholeFoods+Peanut+Butter
```

## Without Docker (local dev)

1. Create Python venv and install requirements:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

2. Set env vars (see `.env.example`), then run Redis locally or change `REDIS_URL` to point to an existing Redis server.

3. Run the app with uvicorn:

```bash
uvicorn shopping_assistant.asgi:application --reload
```
