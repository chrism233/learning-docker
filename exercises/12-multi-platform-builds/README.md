# Exercise 12: Multi-Platform Builds

## Learning Objectives
- Build images for multiple architectures (AMD64, ARM64)
- Use Docker Buildx and QEMU
- Create and push manifest lists

## Tasks

### Task 1: Buildx Setup
```bash
# Create a buildx builder with multi-platform support
docker buildx create --name multibuilder --use --bootstrap

# List builders
docker buildx ls

# Inspect builder capabilities
docker buildx inspect multibuilder
```

### Task 2: Multi-Platform Build
```bash
# Build for multiple platforms
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t myorg/myapp:latest \
  --push .

# Build and load locally (single platform only)
docker buildx build \
  --platform linux/amd64 \
  -t myapp:latest \
  --load .
```

### Task 3: Platform-Aware Dockerfile
```dockerfile
FROM --platform=$BUILDPLATFORM golang:1.22-alpine AS builder

# BUILDPLATFORM = builder's native platform
# TARGETPLATFORM = what we're building for
# TARGETOS / TARGETARCH = os and arch components

ARG TARGETOS
ARG TARGETARCH

WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .

# Cross-compile for target platform
RUN GOOS=${TARGETOS} GOARCH=${TARGETARCH} CGO_ENABLED=0 \
    go build -ldflags="-s -w" -o /server .

FROM --platform=$TARGETPLATFORM alpine:3.19
COPY --from=builder /server /server
EXPOSE 8080
ENTRYPOINT ["/server"]
```

### Task 4: Node.js Multi-Platform
```dockerfile
# Node.js works on both AMD64 and ARM64 without changes
FROM --platform=$TARGETPLATFORM node:20-alpine

WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .

EXPOSE 3000
CMD ["node", "server.js"]
```

### Task 5: Verify Multi-Platform Images
```bash
# Inspect manifest list
docker buildx imagetools inspect myorg/myapp:latest

# Output shows:
# Name:      myorg/myapp:latest
# MediaType: application/vnd.oci.image.index.v1+json
# Manifests:
#   Name:   myorg/myapp:latest@sha256:abc...
#   Platform: linux/amd64
#   Name:   myorg/myapp:latest@sha256:def...
#   Platform: linux/arm64

# Run on specific platform (for testing)
docker run --platform linux/arm64 myorg/myapp:latest
```

## Key Concepts
- `docker buildx` extends Docker with multi-platform build support
- QEMU emulates foreign architectures (ARM on AMD64 and vice versa)
- `$BUILDPLATFORM` = host machine platform, `$TARGETPLATFORM` = target
- Go cross-compiles natively — just set `GOOS` and `GOARCH`
- Manifest lists let one tag serve multiple architectures

## Success Criteria
- [ ] Buildx builder with multi-platform support
- [ ] Image built for linux/amd64 and linux/arm64
- [ ] Platform-aware Dockerfile using build args
- [ ] Manifest list verified with imagetools inspect
- [ ] Go cross-compilation in multi-platform Dockerfile
