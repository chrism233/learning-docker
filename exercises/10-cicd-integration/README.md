# Exercise 10: CI/CD Integration

## Learning Objectives
- Build and push images in CI pipelines
- Use build cache in GitHub Actions
- Push to container registries (Docker Hub, GHCR, ECR)

## Tasks

### Task 1: GitHub Actions Build
```yaml
# .github/workflows/docker.yml
name: Docker Build & Push

on:
  push:
    branches: [main]
  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to GHCR
        if: github.event_name == 'push'
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: ${{ github.event_name == 'push' }}
          tags: |
            ghcr.io/${{ github.repository }}:latest
            ghcr.io/${{ github.repository }}:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

### Task 2: Build Cache Strategies
```yaml
# Layer caching with GitHub Actions cache
- name: Build with cache
  uses: docker/build-push-action@v5
  with:
    context: .
    push: true
    tags: ghcr.io/myorg/myapp:${{ github.sha }}
    cache-from: type=gha
    cache-to: type=gha,mode=max

# Registry cache (store cache layers in registry)
- name: Build with registry cache
  uses: docker/build-push-action@v5
  with:
    context: .
    push: true
    tags: ghcr.io/myorg/myapp:latest
    cache-from: type=registry,ref=ghcr.io/myorg/myapp:buildcache
    cache-to: type=registry,ref=ghcr.io/myorg/myapp:buildcache,mode=max
```

### Task 3: Vulnerability Scanning in CI
```yaml
  scan:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Run Trivy scanner
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ghcr.io/${{ github.repository }}:${{ github.sha }}
          format: 'sarif'
          output: 'trivy-results.sarif'
          severity: 'CRITICAL,HIGH'

      - name: Upload scan results
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: 'trivy-results.sarif'
```

### Task 4: Multi-Platform in CI
```yaml
  build-multiplatform:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-qemu-action@v3
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build multi-platform
        uses: docker/build-push-action@v5
        with:
          context: .
          platforms: linux/amd64,linux/arm64
          push: true
          tags: ghcr.io/${{ github.repository }}:latest
```

### Task 5: Build a Complete CI/CD Pipeline
- Lint Dockerfile (hadolint)
- Build image with layer caching
- Run tests inside container
- Scan for vulnerabilities
- Push to registry (only on main)
- Deploy to staging

```yaml
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: hadolint/hadolint-action@v3.1.0
        with:
          dockerfile: Dockerfile

  test:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Run tests in container
        run: |
          docker run --rm ghcr.io/${{ github.repository }}:${{ github.sha }} npm test
```

## Key Concepts
- `docker/build-push-action` is the standard for GitHub Actions Docker builds
- `cache-from: type=gha` uses GitHub Actions cache for Docker layers
- Trivy in CI catches new CVEs before deployment
- Multi-platform builds with QEMU produce ARM64 + AMD64 images
- Hadolint lints Dockerfiles for best practices

## Success Criteria
- [ ] GitHub Actions workflow building and pushing images
- [ ] Build cache reducing rebuild time by 50%+
- [ ] Trivy vulnerability scan in CI
- [ ] Hadolint Dockerfile linting
- [ ] Image tagged with git SHA and latest
- [ ] Push only on main branch (not PRs)
