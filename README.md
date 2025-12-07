Calculations App
=================

Overview
--------
This FastAPI project delivers a full-stack calculations manager featuring user authentication, BREAD (Browse, Read, Edit, Add, Delete) operations for calculations, and an HTML front-end backed by REST endpoints. The stack includes FastAPI, SQLAlchemy, PostgreSQL (via Docker), Redis opt-in support, and a Tailwind-inspired UI theme.

Prerequisites
-------------
- Python 3.12+
- Docker Desktop with Docker Compose v2
- Node.js is **not** required

Local Development
-----------------
1. Create a virtual environment and install dependencies:
	```bash
	python3 -m venv .venv
	source .venv/bin/activate           # On Windows PowerShell: .venv\Scripts\Activate.ps1
	pip install --upgrade pip
	pip install -r requirements.txt
	```
2. Apply database migrations/tables (auto-executed on startup) and run the dev server:
	```bash
	uvicorn app.main:app --reload
	```
3. Browse the UI:
	- App home: http://localhost:8000/
	- Docs: http://localhost:8000/docs

Running Tests
-------------
```bash
source .venv/bin/activate
python -m pytest
```
The suite produces coverage output in `htmlcov/`. Open `htmlcov/index.html` for detailed reports.

Docker Workflow
---------------
Build and run the entire stack (FastAPI, PostgreSQL, pgAdmin):
```bash
docker compose up --build -d
```
Key endpoints while containers run:
- App UI: http://localhost:8080/
- Health: http://localhost:8080/health
- Swagger UI: http://localhost:8080/docs
- pgAdmin: http://localhost:5055/ (login with `admin@example.com` / `admin`)

To stop containers:
```bash
docker compose down
```

Docker Hub
----------
- Repository: https://hub.docker.com/r/<<docker-hub-username>>/assignmentlmlm
- Push workflow:
  ```bash
  docker build -t <<docker-hub-username>>/assignmentlmlm:latest .
  docker push <<docker-hub-username>>/assignmentlmlm:latest
  ```

GitHub Actions
--------------
- Workflow runs live in `.github/workflows`. Ensure the latest pipeline completes successfully before submission.

Additional Notes
----------------
- Default app credentials: register a new account via the `/register` page.
- Environment variables in `docker-compose.yml` configure database URLs and JWT secrets.
- For Redis features, supply a running Redis instance and configure `REDIS_URL` accordingly.
