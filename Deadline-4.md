# Tech Stack & Architecture

## Infrastructure Overview

| Tool | Role |
|------|------|
| **Azure VM** (Ubuntu 22.04) | Cloud virtual machine hosting all services. Provides a public IP (`74.241.132.64`) accessible over the internet. |
| **Nginx 1.24** | Web server and reverse proxy. Serves Swagger UI static files at `/docs/` and the OpenAPI spec at `/openapi.yaml` directly without hitting the app server. Forwards all `/api/*` requests to Gunicorn. Chosen for its high performance with static content and lightweight reverse proxy capability. |
| **Gunicorn 22.0** | WSGI application server running the Flask app with 3 worker processes. Chosen because Flask's built-in development server is not suitable for production — Gunicorn handles concurrent requests, worker management, and graceful restarts. It is the standard WSGI server for Python web applications in production. |
| **Flask 3.0** | Python web framework providing the REST API. Handles routing, request validation, JWT authentication, and JSON serialisation. |
| **Flask-SQLAlchemy** | ORM layer mapping Python model classes to SQLite database tables. Handles all database queries and schema creation. |
| **SQLite** | Lightweight file-based relational database storing all users, projects, experiences, verification requests, and share links. Suitable for this scale of application. |
| **Flask-Caching** | In-memory cache (SimpleCache) that caches GET responses for projects and experiences for 300 seconds, reducing database load. |
| **Supervisor** | Process control system that starts, monitors, and automatically restarts both Gunicorn and the reminder service if they crash. Configured via `.conf` files in `/etc/supervisor/conf.d/`. |
| **APScheduler** | Python scheduling library used inside the reminder service to run two jobs every 15 minutes: sending reminder emails and expiring stale verification tokens. |
| **Mailroo** | Transactional email HTTP API used to send verification request emails and reminder emails to verifiers. |
| **PyJWT** | Library for creating and verifying signed JWT tokens used for user authentication (Bearer tokens). |
| **python-dotenv** | Loads environment variables from the `.env` file into the application at startup, keeping secrets out of source code. |
| **Swagger UI** | Static JavaScript UI served by Nginx that renders the OpenAPI spec as interactive documentation, allowing live API testing from the browser. |

---

## Architecture Decisions


**Gunicorn** was chosen as the WSGI application server because Flask's built-in server is single-threaded and not safe for production use. Gunicorn runs multiple worker processes (3 in this deployment), handles concurrent requests safely, and integrates directly with Flask via the standard WSGI interface.

**Nginx** was chosen as the web server because it efficiently serves static files (Swagger UI, OpenAPI spec) without involving the application server, reducing load on Gunicorn. It also acts as a reverse proxy, forwarding only API requests to Gunicorn, which is the standard production pattern for Python web applications.
```
Internet
   │
   ▼
 Nginx  ──── /docs/ & /openapi.yaml ──▶ Static Files
   │
   └──── /api/* ──▶ Gunicorn (3 workers) ──▶ Flask App ──▶ SQLite
```
<img width="1296" height="477" alt="Screenshot 2026-04-05 at 23 23 39" src="https://github.com/user-attachments/assets/80a2fee0-0025-45e8-bb6b-bb0654a6bec4" />

Declaration of AI:

- Used for formatting and fixing grammer
- Used for debugging when deploying