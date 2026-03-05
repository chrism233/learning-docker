# Exercise 04: Networking

## Learning Objectives
- Understand Docker networking modes
- Connect containers with user-defined networks
- Use DNS for service discovery

## Tasks

### Task 1: Network Types
```bash
# List networks
docker network ls

# Bridge (default) — isolated network per host
docker network create my-network

# Inspect network
docker network inspect my-network
```

### Task 2: Container Communication
```bash
# Create a network
docker network create app-net

# Run PostgreSQL on the network
docker run -d --name db \
  --network app-net \
  -e POSTGRES_PASSWORD=secret \
  postgres:16-alpine

# Run app on the same network
docker run -d --name api \
  --network app-net \
  -e DATABASE_URL=postgresql://postgres:secret@db:5432/postgres \
  -p 3000:3000 \
  my-api

# Containers resolve each other by name via Docker DNS
# "db" resolves to the PostgreSQL container's IP
```

### Task 3: Network Isolation
```bash
# Create separate networks
docker network create frontend-net
docker network create backend-net

# API connects to both
docker run -d --name api --network frontend-net my-api
docker network connect backend-net api

# DB only on backend
docker run -d --name db --network backend-net postgres:16-alpine

# Frontend only on frontend
docker run -d --name web --network frontend-net nginx

# web → api ✅ (same frontend-net)
# api → db  ✅ (same backend-net)
# web → db  ❌ (different networks)
```

### Task 4: Host Networking
```bash
# Host mode — container shares host's network stack
docker run --network host nginx
# Nginx listens on host's port 80 directly (no port mapping needed)
# Useful for performance-sensitive workloads
```

### Task 5: Build a 3-Tier Network
Set up:
- `frontend-net`: nginx reverse proxy + React app
- `backend-net`: API server + database
- API server connected to both networks
- Verify isolation (frontend cannot reach database directly)

## Key Concepts
- **bridge**: default, isolated per container, needs port mapping for host access
- **host**: shares host network, no isolation (Linux only)
- **none**: no networking at all
- **User-defined bridge**: DNS-based service discovery by container name
- `docker network connect`: attach container to additional networks

## Success Criteria
- [ ] Create user-defined bridge network
- [ ] 2+ containers communicating via DNS names
- [ ] Network isolation between frontend and backend tiers
- [ ] Demonstrate port mapping vs host networking
- [ ] 3-tier network topology verified
