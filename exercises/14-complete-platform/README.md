# Exercise 14: Complete Platform

## Learning Objectives
- Build a full microservices platform with Docker
- Apply all patterns from previous exercises
- Deploy a production-ready containerised stack

## Project: UK Order Platform

### Architecture
```
                  ┌─────────────┐
                  │   Nginx     │ :80/:443
                  │ (Reverse    │
                  │  Proxy)     │
                  └──────┬──────┘
                         │
              ┌──────────┼──────────┐
              │          │          │
         ┌────┴───┐ ┌───┴────┐ ┌──┴──────┐
         │  API   │ │ Worker │ │ Frontend│
         │ :3000  │ │ (queue)│ │ (static)│
         └───┬────┘ └───┬────┘ └─────────┘
             │          │
     ┌───────┼──────────┼───────┐
     │       │          │       │
 ┌───┴──┐ ┌─┴────┐ ┌──┴───┐ ┌┴─────────┐
 │ PG   │ │Redis │ │Kafka │ │Prometheus │
 │:5432 │ │:6379 │ │:9092 │ │ + Grafana │
 └──────┘ └──────┘ └──────┘ └───────────┘
```

### Task 1: Service Dockerfiles
Create optimised Dockerfiles for each service:
- **API**: Node.js/Go multi-stage, non-root, health check
- **Worker**: Same image as API, different CMD
- **Frontend**: Multi-stage (build → nginx)

### Task 2: Docker Compose
```yaml
# docker-compose.yml
services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      api:
        condition: service_healthy
    restart: unless-stopped

  api:
    build:
      context: ./api
      dockerfile: Dockerfile
    environment:
      DATABASE_URL: postgresql://postgres:${DB_PASSWORD}@db:5432/orders
      REDIS_URL: redis://cache:6379
      KAFKA_BROKERS: kafka:9092
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_started
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 15s
    deploy:
      resources:
        limits: { cpus: '1.0', memory: 512M }
    restart: unless-stopped

  worker:
    build:
      context: ./api
      dockerfile: Dockerfile
    command: ["node", "dist/worker.js"]
    environment:
      DATABASE_URL: postgresql://postgres:${DB_PASSWORD}@db:5432/orders
      REDIS_URL: redis://cache:6379
      KAFKA_BROKERS: kafka:9092
    depends_on:
      db:
        condition: service_healthy
      kafka:
        condition: service_healthy
    deploy:
      replicas: 2
      resources:
        limits: { cpus: '0.5', memory: 256M }
    restart: unless-stopped

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: orders
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
    deploy:
      resources:
        limits: { cpus: '1.0', memory: 1G }
    restart: unless-stopped

  cache:
    image: redis:7-alpine
    volumes:
      - redis-data:/data
    restart: unless-stopped

  kafka:
    image: confluentinc/cp-kafka:7.6.0
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_LISTENERS: PLAINTEXT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka:9093
      CLUSTER_ID: 'QTnB2tAgTWa1ec_E6TlNLw'
    healthcheck:
      test: ["CMD", "kafka-topics", "--bootstrap-server", "localhost:9092", "--list"]
      interval: 10s
      start_period: 30s
    restart: unless-stopped

  prometheus:
    image: prom/prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml:ro
    profiles: ["monitoring"]

  grafana:
    image: grafana/grafana
    ports:
      - "3001:3000"
    environment:
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_PASSWORD:-admin}
    volumes:
      - grafana-data:/var/lib/grafana
    profiles: ["monitoring"]

volumes:
  pgdata:
  redis-data:
  grafana-data:
```

### Task 3: Nginx Reverse Proxy
```nginx
# nginx/nginx.conf
upstream api {
    server api:3000;
}

server {
    listen 80;

    location /api/ {
        proxy_pass http://api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        root /usr/share/nginx/html;
        try_files $uri $uri/ /index.html;
    }
}
```

### Task 4: Development Overrides
```yaml
# docker-compose.override.yml (auto-merged in dev)
services:
  api:
    build:
      target: builder  # stop at builder stage for dev
    volumes:
      - ./api/src:/app/src
    command: ["npm", "run", "dev"]
    environment:
      NODE_ENV: development
      LOG_LEVEL: debug

  adminer:
    image: adminer
    ports:
      - "8080:8080"
```

### Task 5: Makefile
```makefile
.PHONY: up down build test logs clean

up:
	docker compose up -d

up-monitoring:
	docker compose --profile monitoring up -d

down:
	docker compose down

build:
	docker compose build

test:
	docker compose run --rm api npm test

logs:
	docker compose logs -f

clean:
	docker compose down -v --rmi local
	docker system prune -f

migrate:
	docker compose run --rm api npm run db:migrate

seed:
	docker compose run --rm api npm run db:seed
```

## Deliverables
- [ ] Multi-stage Dockerfiles for API, worker, frontend
- [ ] Docker Compose with all services and dependencies
- [ ] Nginx reverse proxy configuration
- [ ] Health checks on all application services
- [ ] Resource limits on all containers
- [ ] Non-root users in all custom images
- [ ] Development overrides (docker-compose.override.yml)
- [ ] Monitoring stack (Prometheus + Grafana) via profile
- [ ] Volume persistence for database and cache
- [ ] Makefile or scripts for common operations
- [ ] .env.example with all required variables
- [ ] README with architecture diagram and setup instructions

## Cross-References
- Kubernetes → `kubernetes/exercises/` (deploy this stack to K8s)
- Kafka → `kafka/exercises/` (message queue patterns)
- Observability → `observability/exercises/` (monitoring deep dive)
- CI/CD → `ci-cd/exercises/` (automated pipeline)
- Go version → `go/exercises/07-http-server` (API in Go)
- Next.js → `nextjs/exercises/13-deployment` (frontend deployment)
