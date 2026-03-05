# Docker Learning Roadmap

## Overview
Docker is the foundation underneath Kubernetes, CI/CD pipelines, and modern deployment. This roadmap covers container fundamentals through production patterns — beyond "just running containers" to building secure, optimised images for enterprise workloads.

**Timeline**: 5-7 weeks  
**Exercises**: 14 hands-on projects  
**Estimated Hours**: 50-65 hours  

## Phase 1: Container Fundamentals (Weeks 1-2)

### Core Concepts
| # | Exercise | Key Concepts | Est. Hours |
|---|----------|-------------|------------|
| 01 | First Container | docker run, images, containers, exec, logs, ps | 3-4 |
| 02 | Dockerfile Basics | FROM, COPY, RUN, CMD, ENTRYPOINT, .dockerignore | 3-4 |
| 03 | Multi-Stage Builds | Build vs runtime stages, minimising image size, layer caching | 4-5 |
| 04 | Networking | Bridge, host, overlay networks, DNS, port mapping, container linking | 3-4 |
| 05 | Volumes & Storage | Named volumes, bind mounts, tmpfs, volume drivers, backup/restore | 3-4 |

### Phase 1 Outcomes
- [ ] Build custom images from Dockerfiles
- [ ] Multi-stage builds producing <100MB images
- [ ] Container networking and DNS resolution
- [ ] Persistent storage with volumes

## Phase 2: Compose & Production (Weeks 3-5)

### Orchestration & Optimisation
| # | Exercise | Key Concepts | Est. Hours |
|---|----------|-------------|------------|
| 06 | Docker Compose | services, depends_on, healthchecks, profiles, environment | 4-5 |
| 07 | Image Security | Non-root users, distroless/alpine, Trivy scanning, secrets | 4-5 |
| 08 | Build Optimisation | Layer cache, BuildKit, cache mounts, parallel builds | 4-5 |
| 09 | Logging & Monitoring | Log drivers, Prometheus metrics, cAdvisor, health checks | 3-4 |
| 10 | CI/CD Integration | GitHub Actions, build cache, multi-platform builds, registries | 4-5 |

### Phase 2 Outcomes
- [ ] Multi-service apps with Docker Compose
- [ ] Secure images passing Trivy scan with zero critical CVEs
- [ ] Optimised builds with layer caching
- [ ] Container monitoring and health checks

## Phase 3: Advanced Patterns (Weeks 6-7)

### Enterprise Docker
| # | Exercise | Key Concepts | Est. Hours |
|---|----------|-------------|------------|
| 11 | Development Environments | Dev containers, hot reload, debugger attach, compose watch | 3-4 |
| 12 | Multi-Platform Builds | buildx, ARM64/AMD64, QEMU, manifest lists | 3-4 |
| 13 | Production Patterns | Graceful shutdown, init systems, resource limits, restart policies | 4-5 |
| 14 | Complete Platform | Full microservices stack — API, worker, DB, cache, reverse proxy | 5-7 |

### Phase 3 Outcomes
- [ ] Developer-friendly containerised environments
- [ ] Multi-architecture images (ARM + AMD64)
- [ ] Production-hardened containers
- [ ] Complete microservices platform

## Connections to Other Learning Paths

| Path | Connection |
|------|-----------|
| Kubernetes | K8s runs Docker/OCI images — Docker is the prerequisite |
| CI/CD | Every pipeline builds and pushes Docker images |
| Go | Multi-stage builds producing tiny static binaries |
| Rust | Distroless images for Rust microservices |
| Next.js | Standalone output mode for containerised Next.js |
| Kafka | Confluent Docker images for local development |
| PostgreSQL | Official Postgres images, initdb scripts, volume persistence |
| Observability | Container metrics, log aggregation, health endpoints |

## Resources

### Documentation
- [Docker Docs](https://docs.docker.com/)
- [Dockerfile Best Practices](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)
- [Docker Compose Specification](https://docs.docker.com/compose/compose-file/)

### Books
- *Docker Deep Dive* — Nigel Poulton
- *Docker in Practice* — Ian Miell, Aidan Hobson Sayers

### UK Market Relevance
- Required for every DevOps/Platform/Backend role in UK
- Foundation for Kubernetes (CKAD, CKA certifications)
- Used by UK banks for build reproducibility and compliance
- Gov.uk, NHS Digital — containerised microservices on AWS/Azure
