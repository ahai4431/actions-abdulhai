# Todo App: Containerization and CI/CD with GitHub Actions

## Application Overview

A full-stack Todo application: create, edit, complete, search, filter and delete tasks.

- **Frontend:** React, TypeScript, Vite (served by nginx in its container)
- **Backend:** Spring Boot (Java 21), JPA, Flyway migrations, REST API
- **Database:** PostgreSQL (container locally, Neon in production)
- **Deployment:** Vercel (frontend and backend as two separate projects), deployed only through GitHub Actions using the Vercel CLI

## Repository Structure

```
.
├── .github/
│   └── workflows/
│       ├── frontend-cicd.yaml    # frontend pipeline
│       └── backend-cicd.yaml     # backend pipeline
├── frontend/
│   ├── src/
│   ├── Dockerfile
│   ├── .dockerignore
│   └── vercel.json
├── backend/
│   ├── src/
│   ├── Dockerfile
│   ├── .dockerignore
│   └── vercel.json
├── compose.yaml                  # frontend + backend + PostgreSQL
├── .env.example                  # template for local environment variables
└── README.md
```

## Docker Setup and Execution

### Prerequisites

- Docker with Docker Compose v2

### Run the full stack locally

```bash
cp .env.example .env        # then set DB_PASSWORD in .env
docker compose up --build
```

| Service | URL |
| --- | --- |
| Frontend | http://localhost:5173 |
| Backend | http://localhost:8080/api/todos |
| Health | http://localhost:8080/actuator/health |

Database files live in the named volume `pgdata`, so data survives restarts.

```bash
docker compose down        # stop, keep database data
docker compose down -v     # stop and delete database data
```

### Container notes

- Both Dockerfiles are multi-stage. The backend runtime image runs as a non-root user.
- The backend connects to PostgreSQL through environment variables, and waits for the database healthcheck before starting.

## CI/CD Pipeline Architecture

Two independent workflows, one per application. Each one validates first and deploys last.

```
 PR to main / push to main / manual run
                 |
          +------+------+
          |   CI job    |  install -> lint/test -> build
          +------+------+
                 |
          +------+------+
          | Docker job  |  build image (no push) + validate
          +------+------+
                 |   only on main, only if all above passed
          +------+------+
          |  Deploy job |  Vercel CLI -> Vercel project
          +-------------+
```

### Frontend pipeline (`frontend-cicd.yaml`)

1. Set up Node.js 22 with npm cache
2. `npm ci`
3. `npm run lint`
4. `npm test --if-present`
5. `npm run build`
6. Build the Docker image (not pushed), run it and check that nginx responds
7. Deploy with `vercel pull`, `vercel build --prod`, `vercel deploy --prebuilt --prod`

### Backend pipeline (`backend-cicd.yaml`)

1. Set up Java 21 with Maven cache
2. Resolve dependencies and run tests against a PostgreSQL service container
3. Package the Spring Boot application
4. Build the Docker image (not pushed) to validate it
5. Deploy to the backend Vercel project (Container runtime) with the Vercel CLI

Automatic Git-based deployments are disabled in both `frontend/vercel.json` and `backend/vercel.json` (`"git": { "deploymentEnabled": false }`), so GitHub Actions is the only deployment path.

## Workflow Triggers and Deployment Process

| Event | Frontend pipeline | Backend pipeline |
| --- | --- | --- |
| Pull request to `main` | CI and Docker validation only | CI and Docker validation only |
| Push / merge to `main` | CI, Docker validation, then deploy | CI, Docker validation, then deploy |
| Manual (`workflow_dispatch`) | Runs; deploys only from `main` | Runs; deploys only from `main` |
- **Path filtering:** the frontend workflow runs only for changes under `frontend/**` (or its own workflow file). The backend workflow runs only for `backend/**` (or its own workflow file).
- **Gates:** the deploy job uses `needs:` on the CI and Docker jobs and an `if: github.ref == 'refs/heads/main'` condition, so a failed build or test never deploys and pull requests never deploy.
- **Concurrency:** a concurrency group per workflow cancels superseded runs on the same ref.
- **Caching:** npm cache (frontend) and Maven cache (backend) via the setup actions.

## Required Environment Variables

### Local Docker Compose (`.env`, git-ignored)

| Variable | Purpose |
| --- | --- |
| `DB_HOST` | Database host (`db` inside Compose) |
| `DB_PORT` | Database port (`5432`) |
| `DB_NAME` | Database name |
| `DB_USERNAME` | Database user |
| `DB_PASSWORD` | Database password |
| `SERVER_ADDRESS` | Backend bind address (`0.0.0.0`) |
| `SERVER_PORT` | Backend port (`8080`) |

### Vercel backend project (Production)

| Variable | Purpose |
| --- | --- |
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USERNAME`, `DB_PASSWORD` | Neon PostgreSQL connection |
| `SPRING_DATASOURCE_URL` | Full JDBC URL with `sslmode=require` (overrides the default URL) |
| `SERVER_ADDRESS` | `0.0.0.0` |
| `SERVER_PORT`, `PORT` | `8080` (non-root container cannot bind port 80) |

### GitHub Actions secrets

| Secret | Purpose |
| --- | --- |
| `VERCEL_TOKEN` | Vercel access token |
| `VERCEL_ORG_ID` | Vercel team / account ID |
| `VERCEL_FRONTEND_PROJECT_ID` | Frontend Vercel project ID |
| `VERCEL_BACKEND_PROJECT_ID` | Backend Vercel project ID |

No credentials are stored in the repository.

## API

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/todos` | List tasks, newest first |
| GET | `/api/todos/{id}` | Get one task |
| POST | `/api/todos` | Create a task |
| PUT | `/api/todos/{id}` | Update a task |
| PATCH | `/api/todos/{id}/completion` | Change completion |
| DELETE | `/api/todos/{id}` | Delete a task |

## Deployed URLs

- **Frontend:** https://todo-frontend-abdhai.vercel.app
- **Backend:** https://todo-backend-abdhai-smoky.vercel.app
    - **API:** https://todo-backend-abdhai-smoky.vercel.app/api/todos
    - **Health:** https://todo-backend-abdhai-smoky.vercel.app/actuator/health

