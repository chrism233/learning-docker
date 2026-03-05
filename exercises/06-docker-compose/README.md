# Exercise 06: Docker Compose

## Learning Objectives
- Define multi-service applications with Compose
- Use healthchecks, depends_on, and profiles
- Manage environments with .env files

## Tasks

### Task 1: Basic Compose File
```yaml
# docker-compose.yml
services:
  api:
    build: ./api
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgresql://postgres:secret@db:5432/myapp
      REDIS_URL: redis://cache:6379
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_started

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: myapp
      POSTGRES_PASSWORD: secret
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 3s
      retries: 5

  cache:
    image: redis:7-alpine
    volumes:
      - redis-data:/data

volumes:
  pgdata:
  redis-data:
```

### Task 2: Environment Variables
```bash
# .env (git-ignored)
POSTGRES_PASSWORD=mysecret
API_PORT=3000
NODE_ENV=development
```

```yaml
services:
  api:
    build: ./api
    ports:
      - "${API_PORT:-3000}:3000"
    environment:
      NODE_ENV: ${NODE_ENV}
      DATABASE_URL: postgresql://postgres:${POSTGRES_PASSWORD}@db:5432/myapp
```

### Task 3: Profiles
```yaml
services:
  api:
    build: ./api
    ports: ["3000:3000"]

  db:
    image: postgres:16-alpine

  # Only starts with --profile debug
  adminer:
    image: adminer
    ports: ["8080:8080"]
    profiles: ["debug"]

  # Only starts with --profile monitoring
  prometheus:
    image: prom/prometheus
    ports: ["9090:9090"]
    profiles: ["monitoring"]
```

```bash
docker compose up                         # api + db only
docker compose --profile debug up         # + adminer
docker compose --profile monitoring up    # + prometheus
docker compose --profile debug --profile monitoring up  # all
```

### Task 4: Compose Commands
```bash
# Start services
docker compose up -d

# View logs
docker compose logs -f api

# Scale a service
docker compose up -d --scale worker=3

# Rebuild after code changes
docker compose up -d --build

# Stop and remove
docker compose down

# Stop, remove, AND delete volumes
docker compose down -v
```

### Task 5: Full Stack Application
Build a compose file with:
- API server (Node.js or Python)
- PostgreSQL database with healthcheck
- Redis cache
- Nginx reverse proxy
- Worker service (same image, different command)
- Init container that runs migrations

```yaml
services:
  migrate:
    build: ./api
    command: ["npm", "run", "db:migrate"]
    depends_on:
      db:
        condition: service_healthy
    profiles: ["setup"]

  api:
    build: ./api
    command: ["npm", "start"]
    depends_on:
      db:
        condition: service_healthy

  worker:
    build: ./api
    command: ["npm", "run", "worker"]
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_started

  nginx:
    image: nginx:alpine
    ports: ["80:80"]
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - api
```

## Key Concepts
- Compose defines multi-container apps in a single YAML file
- `depends_on` with `condition: service_healthy` waits for real readiness
- Profiles let you add optional services (debug tools, monitoring)
- `.env` file provides variable substitution in compose files
- `docker compose down -v` removes volumes (use carefully!)

## Success Criteria
- [ ] 3+ services in a compose file
- [ ] Healthcheck with `depends_on` condition
- [ ] Environment variables from .env file
- [ ] Profiles for debug/monitoring tools
- [ ] Named volumes for persistence
- [ ] Full stack app running with one command
