# Exercise 11: Development Environments

## Learning Objectives
- Create dev containers for consistent environments
- Use Docker Compose watch for hot reload
- Attach debuggers to containerised apps

## Tasks

### Task 1: Dev Container (VS Code)
```json
// .devcontainer/devcontainer.json
{
  "name": "Node.js Dev",
  "image": "mcr.microsoft.com/devcontainers/javascript-node:20",
  "features": {
    "ghcr.io/devcontainers/features/docker-in-docker:2": {},
    "ghcr.io/devcontainers/features/kubectl-helm-minikube:1": {}
  },
  "customizations": {
    "vscode": {
      "extensions": [
        "dbaeumer.vscode-eslint",
        "esbenp.prettier-vscode",
        "bradlc.vscode-tailwindcss"
      ]
    }
  },
  "postCreateCommand": "npm install",
  "forwardPorts": [3000, 5432],
  "remoteUser": "node"
}
```

### Task 2: Docker Compose Watch (Hot Reload)
```yaml
# docker-compose.yml
services:
  api:
    build: ./api
    ports:
      - "3000:3000"
    develop:
      watch:
        # Sync source files for hot reload
        - action: sync
          path: ./api/src
          target: /app/src
        # Rebuild on dependency changes
        - action: rebuild
          path: ./api/package.json
        # Sync + restart on config changes
        - action: sync+restart
          path: ./api/config
          target: /app/config

  frontend:
    build: ./frontend
    ports:
      - "5173:5173"
    develop:
      watch:
        - action: sync
          path: ./frontend/src
          target: /app/src
```

```bash
docker compose watch
# Watches for file changes and syncs/rebuilds automatically
```

### Task 3: Debugger Attach (Node.js)
```dockerfile
# Dockerfile.dev
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
# Expose debug port
EXPOSE 3000 9229
CMD ["node", "--inspect=0.0.0.0:9229", "src/server.js"]
```

```json
// .vscode/launch.json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Docker: Attach to Node",
      "type": "node",
      "request": "attach",
      "port": 9229,
      "address": "localhost",
      "localRoot": "${workspaceFolder}/api/src",
      "remoteRoot": "/app/src",
      "restart": true
    }
  ]
}
```

### Task 4: Database Seed Container
```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: dev
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s

  seed:
    build: ./api
    command: ["npm", "run", "db:seed"]
    depends_on:
      db:
        condition: service_healthy
    profiles: ["setup"]
```

```bash
# Seed database
docker compose --profile setup run --rm seed
```

### Task 5: Build a Complete Dev Environment
Create a dev setup with:
- API container with hot reload (compose watch)
- Frontend container with HMR
- PostgreSQL with persistent volume
- Redis for caching
- Seed script as a profile
- VS Code debugger config
- One-command startup: `docker compose watch`

## Key Concepts
- Dev containers give every developer the same environment
- `docker compose watch` replaces manual bind mounts for dev
- `action: sync` for hot reload, `action: rebuild` for dependency changes
- Node.js `--inspect=0.0.0.0:9229` allows remote debugging
- Profiles isolate one-time setup tasks (migrations, seeds)

## Success Criteria
- [ ] Dev container config for VS Code
- [ ] Docker Compose watch with sync and rebuild actions
- [ ] Debugger attached to containerised Node.js
- [ ] Database seed via compose profile
- [ ] Complete dev stack starting with one command
