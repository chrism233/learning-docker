# Exercise 03: Multi-Stage Builds

## Learning Objectives
- Use multi-stage builds to minimise image size
- Separate build dependencies from runtime
- Compare image sizes across strategies

## Tasks

### Task 1: Node.js Multi-Stage
```dockerfile
# Stage 1: Build
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Production
FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production

# Non-root user
RUN addgroup --system --gid 1001 appgroup
RUN adduser --system --uid 1001 appuser

COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./

USER appuser
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

### Task 2: Go Multi-Stage (Minimal)
```dockerfile
FROM golang:1.22-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /server .

# Final: scratch (empty image — ~5MB total)
FROM scratch
COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
COPY --from=builder /server /server
EXPOSE 8080
ENTRYPOINT ["/server"]
```

### Task 3: Rust Multi-Stage
```dockerfile
FROM rust:1.77-slim AS builder
WORKDIR /app
COPY Cargo.toml Cargo.lock ./
RUN mkdir src && echo "fn main() {}" > src/main.rs
RUN cargo build --release  # cache dependencies
COPY src ./src
RUN touch src/main.rs && cargo build --release

FROM gcr.io/distroless/cc-debian12
COPY --from=builder /app/target/release/myapp /
EXPOSE 8080
ENTRYPOINT ["/myapp"]
```

### Task 4: Python Multi-Stage
```dockerfile
FROM python:3.12-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --user --no-cache-dir -r requirements.txt

FROM python:3.12-slim
WORKDIR /app
COPY --from=builder /root/.local /root/.local
ENV PATH=/root/.local/bin:$PATH
COPY . .
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0"]
```

### Task 5: Compare Image Sizes
```bash
# Build all variants
docker build -t app:single -f Dockerfile.single .
docker build -t app:multi  -f Dockerfile.multi  .
docker build -t app:distroless -f Dockerfile.distroless .

# Compare
docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.Size}}" | grep app
# Expected:
# app    single      ~1.2GB (includes build tools)
# app    multi       ~200MB (runtime only)
# app    distroless  ~30MB  (minimal runtime)
```

## Key Concepts
- Multi-stage builds separate build tools from runtime → smaller, more secure images
- `FROM ... AS name` + `COPY --from=name` to copy artifacts between stages
- `scratch` = empty image (for static binaries like Go)
- `distroless` = minimal runtime (no shell, package manager)
- `-ldflags="-s -w"` strips debug info from Go binaries

## Success Criteria
- [ ] Multi-stage Dockerfile for Node.js, Go, and Python
- [ ] Go image under 15MB using scratch
- [ ] Rust image under 30MB using distroless
- [ ] Size comparison table (single vs multi-stage vs distroless)
- [ ] Non-root user in production stage
