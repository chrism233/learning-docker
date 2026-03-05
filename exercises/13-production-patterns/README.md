# Exercise 13: Production Patterns

## Learning Objectives
- Handle graceful shutdown in containers
- Configure resource limits and restart policies
- Use init systems for process management

## Tasks

### Task 1: Graceful Shutdown
```typescript
// Node.js: handle SIGTERM properly
const server = app.listen(3000);

process.on('SIGTERM', () => {
  console.log('SIGTERM received, shutting down gracefully');

  server.close(() => {
    console.log('HTTP server closed');
    // Close database connections
    prisma.$disconnect().then(() => {
      console.log('Database disconnected');
      process.exit(0);
    });
  });

  // Force shutdown after 30s
  setTimeout(() => {
    console.error('Forced shutdown after timeout');
    process.exit(1);
  }, 30_000);
});
```

```dockerfile
# Use exec form for CMD (receives signals directly)
# ✅ exec form — PID 1, receives SIGTERM
CMD ["node", "server.js"]

# ❌ shell form — wraps in /bin/sh, signals may not reach app
CMD node server.js
```

### Task 2: Init System (tini)
```dockerfile
# Install tini — proper init for containers
FROM node:20-alpine

RUN apk add --no-cache tini

ENTRYPOINT ["/sbin/tini", "--"]
CMD ["node", "server.js"]

# Tini:
# - Runs as PID 1
# - Forwards signals to child process
# - Reaps zombie processes
```

```bash
# Or use Docker's built-in init
docker run --init my-app
```

### Task 3: Resource Limits
```bash
# Memory limit
docker run -d --memory=256m --memory-swap=256m my-app

# CPU limit
docker run -d --cpus=0.5 my-app  # half a CPU core
docker run -d --cpu-shares=512 my-app  # relative weight

# Combined
docker run -d \
  --memory=512m \
  --cpus=1 \
  --pids-limit=100 \
  my-app
```

```yaml
# Docker Compose resource limits
services:
  api:
    image: my-app
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 128M
```

### Task 4: Restart Policies
```bash
# Never restart (default)
docker run --restart=no my-app

# Always restart
docker run --restart=always my-app

# Restart on failure (with max attempts)
docker run --restart=on-failure:5 my-app

# Restart unless manually stopped
docker run --restart=unless-stopped my-app
```

```yaml
# Compose
services:
  api:
    image: my-app
    restart: unless-stopped
    stop_grace_period: 30s
```

### Task 5: Production Compose File
```yaml
# docker-compose.prod.yml
services:
  api:
    image: ghcr.io/myorg/api:${VERSION}
    restart: unless-stopped
    init: true
    read_only: true
    tmpfs:
      - /tmp
    deploy:
      resources:
        limits:
          cpus: '2.0'
          memory: 1G
        reservations:
          cpus: '0.5'
          memory: 256M
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
    stop_grace_period: 30s
    security_opt:
      - no-new-privileges:true
```

### Task 6: Production Checklist
Verify all production patterns:
- [ ] Graceful shutdown handling SIGTERM
- [ ] Init system (tini or `--init`)
- [ ] Resource limits (memory + CPU)
- [ ] Restart policy (unless-stopped)
- [ ] Health check in Dockerfile or Compose
- [ ] Log rotation configured
- [ ] Read-only filesystem
- [ ] Non-root user
- [ ] `no-new-privileges` security option
- [ ] Stop grace period configured

## Key Concepts
- Use exec form `CMD ["node", "server.js"]` for proper signal handling
- Tini as PID 1 init handles zombie process reaping and signal forwarding
- Resource limits prevent one container from starving others
- `stop_grace_period` gives app time to drain connections before SIGKILL
- `no-new-privileges` prevents privilege escalation inside container

## Success Criteria
- [ ] Graceful shutdown handling in application code
- [ ] Tini or `--init` for proper PID 1 behaviour
- [ ] Memory and CPU limits in compose file
- [ ] Restart policies configured
- [ ] Production compose file passing all checklist items
