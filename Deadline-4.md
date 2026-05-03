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

## Resources allocation

| Task | Student | Estimated Time |
|---|---|---|
| OpenAPI spec — auth, user, project endpoints | Faisal | 4 h |
| OpenAPI spec — experience, verification, share endpoints | Fajr | 4 h |
| OpenAPI validation & fixing spec errors | Faisal | 2 h |
| Azure VM setup & SSH configuration | Sillah | 2 h |
| Gunicorn configuration & systemd/supervisor setup | Sillah | 2 h |
| Nginx reverse proxy configuration | Sillah | 2 h |
| Swagger UI static deployment | Sillah | 1 h |
| Environment variables & .env production setup | Sillah | 1 h |
| Architecture diagram | Fajr | 1 h |
| Tools description & wiki report | Faisal | 2 h |
| Deployment testing & debugging | Sillah | 3 h |

## Reflections
## DL4 Reflection — Sillah Babar

My main contribution for this deadline was the full deployment of the API
to the Azure VM. This was my first time setting up a production Linux server
from scratch and it involved more moving parts than I expected.

The biggest lesson was understanding why the development server cannot be
used in production. Flask's built-in server is single-threaded, which means
it can only handle one request at a time. If two users hit the API
simultaneously, the second one waits until the first finishes. Gunicorn
solves this by running multiple worker processes in our deployment, 3
workers so concurrent requests are handled in parallel. I had read this
in the course material but it did not fully click until I saw the difference
in practice when testing with two browser tabs open at the same time.

Nginx was also something I had to learn from scratch. The key insight is the
separation of responsibilities: Nginx serves static files (the Swagger UI
HTML and the openapi.yaml spec) directly from disk without involving the
Flask application at all, and only forwards requests that start with /api/
to Gunicorn. This means documentation browsing never consumes an application
worker process. 

Supervisor was straightforward once I understood what problem it solves: if
Gunicorn crashes (due to an out-of-memory error, an unhandled exception in
a worker, etc.), Supervisor automatically restarts it without any human
intervention. Without this, a crash at 3am would mean the API is down until
someone notices. I configured both the main API process and the reminder
service as Supervisor programs so both restart automatically.

The hardest debugging session was when the API returned 502 Bad Gateway
through Nginx but worked fine when accessed directly on port 5000. The
cause was that Gunicorn was bound to 127.0.0.1 (localhost only) but I had
written the Nginx proxy_pass pointing to the wrong socket path. Reading
the Nginx error log (/var/log/nginx/error.log) directly on the VM was what
finally pointed me to the problem, before that I was checking the wrong
logs entirely.

If I did this again I would set up the deployment environment in the first
week of the project rather than the last. Several hours were spent fixing
issues that only appeared on the server (file permissions on the instance
folder, the DATABASE_URL pointing to a path that did not exist on the VM).
All of these would have been caught much earlier if the server had been
running from the start.

