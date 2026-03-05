# Exercise 08: Build Optimisation

## Learning Objectives
- Optimise Docker build speed with layer caching
- Use BuildKit features for faster builds
- Reduce final image size

## Tasks

### Task 1: Layer Cache Strategy
```dockerfile
# ❌ Bad: any source change invalidates everything
COPY . .
RUN npm ci
RUN npm run build

# ✅ Good: dependency layer cached separately
COPY package*.json ./
RUN npm ci            # cached unless package.json changes
COPY . .
RUN npm run build     # only this re-runs on source changes
```

### Task 2: BuildKit Cache Mounts
```dockerfile
# syntax=docker/dockerfile:1

FROM python:3.12-slim

WORKDIR /app

# Cache pip downloads across builds
COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install -r requirements.txt

COPY . .
CMD ["python", "main.py"]
```

```dockerfile
# Node.js with npm cache
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci
COPY . .
RUN npm run build
```

```dockerfile
# Go with module cache
FROM golang:1.22-alpine
WORKDIR /app
COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod \
    go mod download
COPY . .
RUN --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 go build -o /server .
```

### Task 3: Parallel Builds
```dockerfile
# syntax=docker/dockerfile:1

# These stages build in parallel (BuildKit)
FROM node:20-alpine AS frontend
WORKDIR /app
COPY frontend/package*.json ./
RUN npm ci
COPY frontend/ .
RUN npm run build

FROM golang:1.22-alpine AS backend
WORKDIR /app
COPY backend/go.* ./
RUN go mod download
COPY backend/ .
RUN CGO_ENABLED=0 go build -o /api .

# Final stage combines both
FROM alpine:3.19
COPY --from=frontend /app/dist /static
COPY --from=backend /api /api
EXPOSE 8080
CMD ["/api"]
```

### Task 4: Reduce Layer Count
```dockerfile
# ❌ Many layers
RUN apt-get update
RUN apt-get install -y curl
RUN apt-get install -y git
RUN apt-get clean
RUN rm -rf /var/lib/apt/lists/*

# ✅ Single layer — also cleans up in same layer
RUN apt-get update && \
    apt-get install -y --no-install-recommends curl git && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
```

### Task 5: Measure Build Performance
```bash
# Enable BuildKit (default in Docker Desktop)
export DOCKER_BUILDKIT=1

# Build with timing
time docker build -t myapp .

# Build with progress detail
docker build --progress=plain -t myapp .

# Analyse image layers
docker history myapp

# Dive — interactive layer explorer
# brew install dive / choco install dive
dive myapp
```

## Key Concepts
- Layer ordering matters — put least-changing files first
- `--mount=type=cache` persists download caches across builds
- BuildKit builds independent stages in parallel
- Chain `RUN` commands with `&&` to reduce layers
- Use `docker history` and `dive` to analyse layer sizes

## Success Criteria
- [ ] Optimised layer ordering (deps before source)
- [ ] BuildKit cache mounts for pip/npm/go
- [ ] Parallel multi-stage build with 2+ independent stages
- [ ] Single-layer package installation with cleanup
- [ ] Build time comparison (before/after optimisation)
