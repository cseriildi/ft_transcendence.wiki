# Environment Setup and Testing Guide

This guide explains how the ft_transcendence project handles environment configuration across different deployment modes and how to test each mode.

## Table of Contents

- [Overview](#overview)
- [Environment Configuration Strategy](#environment-configuration-strategy)
- [Deployment Modes](#deployment-modes)
  - [1. Production (Docker Compose)](#1-production-docker-compose)
  - [2. Single Service Development (VS Code Devcontainer)](#2-single-service-development-vs-code-devcontainer)
  - [3. Local Development (npm run dev)](#3-local-development-npm-run-dev)
- [Testing Each Mode](#testing-each-mode)
- [Environment Variables Reference](#environment-variables-reference)
- [Troubleshooting](#troubleshooting)

---

## Overview

The ft_transcendence project supports three distinct deployment modes:

1. **Production** - Full stack running in Docker containers via `docker-compose`
2. **Devcontainer** - Single service development in VS Code Dev Container
3. **Local Dev** - Single service running natively with `npm run dev`

Each mode uses different environment configuration files and database paths to avoid conflicts and maintain isolation.

---

## Environment Configuration Strategy

### Configuration Files

| File | Purpose | Committed to Git |
|------|---------|------------------|
| `.env.example` | Template with documentation for production Docker setup | ✅ Yes |
| `.env` | Active production configuration (created from `.env.example`) | ❌ No (in .gitignore) |
| `<service>/.env.development` | Per-service development defaults | ✅ Yes (contains only dev placeholders) |

### Key Principles

1. **No hardcoded defaults** - All services require explicit environment variables (fail-fast approach)
2. **Per-service configuration** - Each service has its own `.env.development` with service-specific variable names
3. **Path isolation** - Docker uses `/app/data/database.db`, local uses `./src/database/database.db`
4. **Automatic loading** - The `scripts/load-env.sh` script loads environment variables for local development

---

## Deployment Modes

### 1. Production (Docker Compose)

**Use Case:** Full stack deployment with all services orchestrated

**Environment Source:** Root `.env` file (created from `.env.example`)

**Database Paths:**
- Backend Database: `/app/data/database.db` (volume-mounted from `./backend_database/database/`)
- Live Chat: `/app/data/database.db` (volume-mounted from `./live-chat/data/`)

**Service Discovery:** Docker network with service names (`databank`, `backend`, `live-chat`, `frontend`, `nginx`)

#### Setup Steps

```bash
# 1. Create .env from template
cp .env.example .env

# 2. Edit .env and set your production values
# (especially OAuth credentials, JWT secrets, etc.)
nano .env

# 3. Create required directories
make setup-dirs

# 4. Build and start all services
docker compose up --build

# Or use Makefile shortcuts:
make build
make up
```

#### What Happens

- Docker Compose reads `.env` and passes variables to containers
- Each service's `Dockerfile` sets container-specific defaults (e.g., `DATABASE_PATH=/app/data/database.db`)
- Volume mounts ensure database persistence on the host
- NGINX reverse proxy routes external traffic to services

---

### 2. Single Service Development (VS Code Devcontainer)

**Use Case:** Develop one service in isolation with VS Code Remote Containers

**Environment Source:** Service-local `<service>/.env.development`

**Database Path:** `./src/database/database.db` (local to the service directory)

**Service Discovery:** `localhost` with hardcoded ports for other services

#### Setup Steps

```bash
# 1. Open VS Code in the repository
code /workspaces/ft_transcendence

# 2. Open the service you want to work on
# For example: backend_database/

# 3. VS Code will detect .devcontainer/devcontainer.json
# Click "Reopen in Container" when prompted

# 4. Once inside the devcontainer, run:
npm run dev
```

#### What Happens

- VS Code builds and starts a dev container based on `.devcontainer/devcontainer.json`
- The `npm run dev` script calls `../scripts/load-env.sh .env.development`
- Environment variables are loaded from the service's `.env.development`
- Service uses local SQLite database at `./src/database/database.db`
- Hot reload is enabled via `tsx watch`

#### Devcontainer Configuration

Each service has a `.devcontainer/devcontainer.json`:

```json
{
  "name": "Backend Database Service",
  "dockerFile": "../Dockerfile",
  "context": "..",
  "workspaceFolder": "/app",
  "forwardPorts": [3000],
  "postCreateCommand": "npm install",
  "customizations": {
    "vscode": {
      "extensions": [
        "dbaeumer.vscode-eslint",
        "esbenp.prettier-vscode"
      ]
    }
  }
}
```

---

### 3. Local Development (npm run dev)

**Use Case:** Run a single service natively on your host machine (fastest iteration)

**Environment Source:** Service-local `<service>/.env.development`

**Database Path:** `./src/database/database.db` (local to the service directory)

**Service Discovery:** `localhost` with hardcoded ports for other services

#### Setup Steps

```bash
# 1. Install Node.js dependencies for the service
cd backend_database
npm install

# 2. Run the service
npm run dev
```

#### What Happens

- The `package.json` `dev` script runs: `../scripts/load-env.sh .env.development tsx watch src/main.ts`
- `load-env.sh` sources `.env.development` and exports all variables
- `tsx watch` runs TypeScript directly with hot reload
- Service connects to local SQLite database at `./src/database/database.db`

#### Example package.json script

```json
{
  "scripts": {
    "dev": "../scripts/load-env.sh .env.development tsx watch src/main.ts"
  }
}
```

---

## Testing Each Mode

### Test 1: Production Mode (Docker Compose)

**Objective:** Verify all services start, connect to each other, and use Docker volumes for databases

```bash
# 1. Build and start all services
docker compose up --build -d

# 2. Wait for services to initialize
sleep 10

# 3. Check container logs
docker compose logs databank --tail=50
docker compose logs live-chat --tail=50
docker compose logs backend --tail=50

# Expected output:
# - "Connected to database at /app/data/database.db"
# - "Server listening at http://..."
# - No errors or missing environment variable warnings

# 4. Test health endpoints
curl http://localhost:8443/api/health        # Backend Database (via NGINX)
curl http://localhost:8443/chat/health       # Live Chat (via NGINX)
curl http://localhost:8443/game/health       # Game Server (via NGINX)

# Expected output: {"status":"healthy"} or similar for each

# 5. Test inter-service communication (from inside a container)
docker compose exec live-chat wget -qO- http://databank:3000/health

# Expected output: {"status":"healthy"}

# 6. Verify database files exist on host
ls -lh backend_database/database/database.db
ls -lh live-chat/data/database.db

# Expected: SQLite database files with size > 0

# 7. Shutdown
docker compose down
```

**Success Criteria:**
- ✅ All containers start without errors
- ✅ Logs show database connections to `/app/data/database.db`
- ✅ Health endpoints return 200 OK
- ✅ Inter-container networking works (services reach each other by name)
- ✅ Database files persist on host filesystem

---

### Test 2: Devcontainer Mode

**Objective:** Verify single service can be developed in VS Code Remote Container

```bash
# This test is performed in VS Code UI, but here's the terminal equivalent:

# 1. Open the repository in VS Code
code /workspaces/ft_transcendence

# 2. Open a service folder (e.g., backend_database)
# VS Code will prompt: "Reopen in Container"

# 3. Once inside the container, check environment
cat .env.development

# Expected: Service-specific environment variables

# 4. Start the service
npm run dev

# Expected output in terminal:
# "📦 Loading environment from .env.development"
# "Connected to database at ./src/database/database.db"
# "Server listening at http://..."

# 5. In another terminal (or VS Code's second terminal), test the service
curl http://localhost:3000/health

# Expected: {"status":"healthy"}

# 6. Verify hot reload: Edit src/main.ts, save, and watch terminal
# Expected: Service restarts automatically

# 7. Check database file location
ls -lh src/database/database.db

# Expected: SQLite database in service's src/database/ directory
```

**Success Criteria:**
- ✅ Devcontainer builds and starts
- ✅ Environment variables load from `.env.development`
- ✅ Service uses local database path `./src/database/database.db`
- ✅ Hot reload works when files are edited
- ✅ Service accessible on localhost

---

### Test 3: Local Development Mode

**Objective:** Verify service runs natively on host with local environment

```bash
# 1. Navigate to service directory
cd backend_database

# 2. Ensure dependencies are installed
npm install

# 3. Check that .env.development exists
cat .env.development

# Expected: Service-specific environment variables

# 4. Start the service
npm run dev

# Expected output in terminal:
# "📦 Loading environment from .env.development"
# "Connected to database at ./src/database/database.db"
# "Server listening at http://localhost:3000"
# "Swagger docs available at http://localhost:3000/docs"

# 5. In another terminal, test the service
curl http://localhost:3000/health

# Expected: {"status":"healthy"}

# 6. Test Swagger UI (for backend_database)
open http://localhost:3000/docs
# Or:
curl http://localhost:3000/docs/json

# Expected: OpenAPI JSON specification

# 7. Verify database file
ls -lh src/database/database.db

# Expected: SQLite database file

# 8. Test hot reload: Edit src/main.ts and save
# Expected: Terminal shows "File changed, restarting..."

# 9. Stop the service (Ctrl+C)
```

**Success Criteria:**
- ✅ Service starts without Docker
- ✅ Environment loads from `.env.development`
- ✅ Database created at `./src/database/database.db`
- ✅ Health endpoint responds
- ✅ Hot reload works on file changes
- ✅ Service stops cleanly with Ctrl+C

---

### Test 4: Multi-Service Local Development

**Objective:** Run multiple services locally simultaneously to test inter-service communication

```bash
# 1. Start backend_database in terminal 1
cd backend_database
npm run dev
# Wait for: "Server listening at http://localhost:3000"

# 2. Start live-chat in terminal 2
cd live-chat
npm run dev
# Wait for: "Server listening at http://[::]:3002"

# 3. Start backend_gamelogic in terminal 3
cd backend_gamelogic
npm run dev
# Wait for: "Game server running at http://127.0.0.1:3001"

# 4. In terminal 4, test all services
curl http://localhost:3000/health  # Backend Database
curl http://localhost:3001/health  # Game Server
curl http://localhost:3002/health  # Live Chat

# Expected: All return {"status":"healthy"}

# 5. Test inter-service call (live-chat → backend_database)
# Check live-chat logs for auth validation attempts
# Expected: live-chat contacts http://localhost:3000 for auth

# 6. Shutdown: Ctrl+C in each terminal
```

**Success Criteria:**
- ✅ All services run simultaneously on different ports
- ✅ Each service uses its own local database
- ✅ Services can communicate via localhost URLs
- ✅ No port conflicts

---

## Environment Variables Reference

### Backend Database Service

**File:** `backend_database/.env.development`

| Variable | Example Value | Description |
|----------|---------------|-------------|
| `NODE_ENV` | `development` | Environment mode |
| `HOST` | `0.0.0.0` | Server bind address |
| `PORT` | `3000` | Server port |
| `DATABASE_PATH` | `./src/database/database.db` | SQLite database location |
| `LOG_LEVEL` | `debug` | Logging verbosity |
| `JWT_SECRET` | `dev-secret-change-in-prod` | JWT signing key |
| `JWT_EXPIRY` | `7d` | JWT token lifetime |
| `OAUTH_42_CLIENT_ID` | `your-42-client-id` | 42 OAuth client ID |
| `OAUTH_42_CLIENT_SECRET` | `your-42-secret` | 42 OAuth secret |
| `OAUTH_42_CALLBACK_URL` | `http://localhost:8443/api/auth/42/callback` | OAuth redirect URL |
| `FRONTEND_URL` | `http://localhost:8443` | Frontend origin for CORS |
| `BACKEND_URL` | `http://localhost:3000` | This service's public URL |

### Live Chat Service

**File:** `live-chat/.env.development`

| Variable | Example Value | Description |
|----------|---------------|-------------|
| `NODE_ENV` | `development` | Environment mode |
| `HOST` | `0.0.0.0` | Server bind address |
| `PORT` | `3002` | Server port |
| `DATABASE_PATH` | `./src/database/database.db` | SQLite database location |
| `LOG_LEVEL` | `debug` | Logging verbosity |
| `AUTH_SERVICE_URL` | `http://localhost:3000` | Backend database service URL |

### Game Server Service

**File:** `backend_gamelogic/.env.development`

| Variable | Example Value | Description |
|----------|---------------|-------------|
| `NODE_ENV` | `development` | Environment mode |
| `HOST` | `0.0.0.0` | Server bind address |
| `PORT` | `3001` | Server port |
| `LOG_LEVEL` | `debug` | Logging verbosity |
| `GAME_WIDTH` | `4000` | Game canvas width |
| `GAME_HEIGHT` | `2000` | Game canvas height |
| `MAX_SCORE` | `10` | Winning score |
| `BALL_RADIUS` | `40` | Ball size |
| `BALL_SPEED` | `40` | Ball movement speed |
| `PADDLE_SPEED` | `40` | Paddle movement speed |
| `PHYSICS_FPS` | `60` | Physics update rate |
| `RENDER_FPS` | `30` | Network update rate |

---

## Best Practices

### Development Workflow

1. **Local development** for fastest iteration (hot reload, native debugging)
2. **Devcontainer** when you need consistent environment or Linux-specific features
3. **Docker Compose** for integration testing and production-like environment

### Environment File Management

- ✅ **DO** commit `.env.development` files (they contain safe defaults)
- ✅ **DO** commit `.env.example` (template for production)
- ❌ **DON'T** commit `.env` (contains secrets)
- ❌ **DON'T** hardcode values in source code

### Database Management

- **Development:** Use local SQLite files (easy to reset: just delete the file)
- **Production:** Ensure volume mounts are configured for persistence
- **Testing:** Create separate test databases to avoid polluting dev data

### Debugging

- Use `LOG_LEVEL=debug` in `.env.development` for verbose output
- Check service logs: `docker compose logs <service>` or terminal output
- Use Swagger UI at `http://localhost:3000/docs` for API testing (backend_database only)
- Use browser DevTools for frontend debugging

---
