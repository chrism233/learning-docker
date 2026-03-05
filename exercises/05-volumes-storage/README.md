# Exercise 05: Volumes & Storage

## Learning Objectives
- Persist data with named volumes and bind mounts
- Understand volume lifecycle and drivers
- Back up and restore volume data

## Tasks

### Task 1: Named Volumes
```bash
# Create a named volume
docker volume create pgdata

# Use it with PostgreSQL
docker run -d --name db \
  -v pgdata:/var/lib/postgresql/data \
  -e POSTGRES_PASSWORD=secret \
  postgres:16-alpine

# Data persists even if container is removed
docker rm -f db
docker run -d --name db2 \
  -v pgdata:/var/lib/postgresql/data \
  -e POSTGRES_PASSWORD=secret \
  postgres:16-alpine
# Data is still there!

# Inspect volume
docker volume inspect pgdata

# List volumes
docker volume ls
```

### Task 2: Bind Mounts
```bash
# Mount host directory into container
docker run -d --name dev-api \
  -v ${PWD}/src:/app/src \
  -v ${PWD}/package.json:/app/package.json:ro \
  -p 3000:3000 \
  node:20-alpine npm run dev

# :ro = read-only mount
# Changes on host reflect immediately in container (hot reload)
```

### Task 3: tmpfs Mounts
```bash
# In-memory storage (not persisted, not written to host filesystem)
docker run -d --name cache \
  --tmpfs /tmp:size=100m \
  --tmpfs /run \
  my-app

# Use for sensitive data that shouldn't be written to disk
```

### Task 4: Backup & Restore
```bash
# Backup a volume to a tar file
docker run --rm \
  -v pgdata:/source:ro \
  -v ${PWD}:/backup \
  alpine tar czf /backup/pgdata-backup.tar.gz -C /source .

# Restore from backup
docker volume create pgdata-restored
docker run --rm \
  -v pgdata-restored:/target \
  -v ${PWD}:/backup:ro \
  alpine tar xzf /backup/pgdata-backup.tar.gz -C /target
```

### Task 5: Build a Dev Environment with Volumes
```bash
# Full dev stack with persistent data
docker run -d --name redis -v redis-data:/data redis:7-alpine
docker run -d --name postgres \
  -v pg-data:/var/lib/postgresql/data \
  -e POSTGRES_PASSWORD=dev \
  postgres:16-alpine
docker run -d --name app \
  -v ${PWD}:/app \
  -v /app/node_modules \
  -p 3000:3000 \
  node:20-alpine npm run dev

# Note: -v /app/node_modules creates anonymous volume
# This prevents host node_modules from overwriting container's
```

## Key Concepts
- **Named volumes**: managed by Docker, persist across container restarts
- **Bind mounts**: map host path into container (great for development)
- **tmpfs**: in-memory only, never written to disk (for sensitive temp data)
- `-v /app/node_modules` creates an anonymous volume (prevents host override)
- Volumes survive `docker rm` — must explicitly `docker volume rm`

## Success Criteria
- [ ] Named volume with PostgreSQL data surviving container removal
- [ ] Bind mount for hot-reload development
- [ ] Read-only mount for config files
- [ ] tmpfs mount for sensitive temporary data
- [ ] Volume backup and restore from tar file
