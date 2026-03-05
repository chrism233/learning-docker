# Exercise 07: Image Security

## Learning Objectives
- Build secure container images
- Scan for vulnerabilities with Trivy
- Use non-root users and read-only filesystems

## Tasks

### Task 1: Non-Root User
```dockerfile
FROM node:20-alpine

WORKDIR /app

# Create non-root user
RUN addgroup --system --gid 1001 appgroup && \
    adduser --system --uid 1001 --ingroup appgroup appuser

COPY --chown=appuser:appgroup package*.json ./
RUN npm ci --only=production

COPY --chown=appuser:appgroup . .

# Switch to non-root
USER appuser

EXPOSE 3000
CMD ["node", "server.js"]
```

### Task 2: Vulnerability Scanning
```bash
# Install Trivy
# macOS: brew install trivy
# Linux: sudo apt install trivy

# Scan an image
trivy image my-app:latest

# Scan with severity filter
trivy image --severity HIGH,CRITICAL my-app:latest

# Scan and fail CI if critical CVEs found
trivy image --exit-code 1 --severity CRITICAL my-app:latest

# Scan Dockerfile for misconfigurations
trivy config Dockerfile
```

### Task 3: Minimal Base Images
```dockerfile
# ❌ Bad: full OS image (~1GB, many CVEs)
FROM ubuntu:22.04

# ⚡ Better: Alpine (~5MB)
FROM node:20-alpine

# ⚡ Best: Distroless (no shell, no package manager)
FROM gcr.io/distroless/nodejs20-debian12

# ⚡ Best for Go/Rust: scratch (empty — 0 bytes base)
FROM scratch
```

### Task 4: Secrets Management
```dockerfile
# ❌ NEVER put secrets in Dockerfile
ENV API_KEY=sk-12345

# ✅ Use build-time secrets (BuildKit)
# syntax=docker/dockerfile:1
FROM node:20-alpine
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci

# Build with:
# docker build --secret id=npmrc,src=.npmrc .
```

```yaml
# ✅ Docker Compose secrets
services:
  api:
    build: .
    secrets:
      - db_password
    environment:
      DB_PASSWORD_FILE: /run/secrets/db_password

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

### Task 5: Read-Only Filesystem
```bash
docker run --read-only \
  --tmpfs /tmp \
  --tmpfs /var/run \
  my-app

# Or in Compose:
services:
  api:
    image: my-app
    read_only: true
    tmpfs:
      - /tmp
      - /var/run
```

### Task 6: Security Checklist
Build a Dockerfile that passes all checks:
- [ ] Non-root user
- [ ] Alpine or distroless base
- [ ] No secrets in image layers
- [ ] Read-only filesystem with tmpfs for writable paths
- [ ] Specific image tags (not `:latest`)
- [ ] Trivy scan with zero CRITICAL/HIGH CVEs
- [ ] `COPY` instead of `ADD` (ADD can untar and fetch URLs)

## Key Concepts
- Always run as non-root user in production
- Use minimal base images (Alpine, distroless, scratch)
- Scan images with Trivy in CI — fail builds on critical CVEs
- Never embed secrets in Dockerfiles or image layers
- Read-only filesystems prevent runtime tampering

## Success Criteria
- [ ] Non-root user in all Dockerfiles
- [ ] Trivy scan with zero critical vulnerabilities
- [ ] Build-time secrets with `--mount=type=secret`
- [ ] Read-only filesystem with tmpfs exceptions
- [ ] Comparison of base image sizes and CVE counts
