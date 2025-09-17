# 🚀 URL Shortener (FastAPI + Base62 + Redis + Postgres + Docker)

A scalable URL shortener (TinyURL clone).

## Features
- Shorten long URLs using **Base62 encoding**
- Redirect short code → original URL
- Track analytics (click count, last accessed)
- **Redis caching** for fast lookups
- **Postgres** for persistent storage
- **Dockerized** for easy deployment

## Run Locally
```bash
docker-compose up --build
```
Then open [http://localhost:8000/docs](http://localhost:8000/docs) for Swagger UI.
