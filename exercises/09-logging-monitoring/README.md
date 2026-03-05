# Exercise 09: Logging & Monitoring

## Learning Objectives
- Configure container log drivers
- Monitor containers with Prometheus and cAdvisor
- Implement health checks

## Tasks

### Task 1: Container Logs
```bash
# View logs
docker logs my-app
docker logs --tail 50 my-app      # last 50 lines
docker logs -f --since 5m my-app  # follow, last 5 minutes
docker logs --timestamps my-app   # with timestamps

# Log drivers
docker run -d \
  --log-driver json-file \
  --log-opt max-size=10m \
  --log-opt max-file=3 \
  my-app
```

### Task 2: Structured Logging
```typescript
// Application should log JSON to stdout
const log = (level: string, message: string, meta?: object) => {
  console.log(JSON.stringify({
    timestamp: new Date().toISOString(),
    level,
    message,
    ...meta,
  }));
};

log('info', 'Server started', { port: 3000 });
log('error', 'Database connection failed', { host: 'db', retries: 3 });
```

### Task 3: Health Checks
```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD curl -f http://localhost:3000/health || exit 1
```

```typescript
// /health endpoint
app.get('/health', (req, res) => {
  const health = {
    status: 'ok',
    uptime: process.uptime(),
    timestamp: new Date().toISOString(),
    checks: {
      database: dbConnected ? 'ok' : 'fail',
      redis: redisConnected ? 'ok' : 'fail',
    },
  };

  const statusCode = Object.values(health.checks).every(c => c === 'ok') ? 200 : 503;
  res.status(statusCode).json(health);
});
```

### Task 4: cAdvisor + Prometheus
```yaml
# docker-compose.monitoring.yml
services:
  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    ports:
      - "8080:8080"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro

  prometheus:
    image: prom/prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro

  grafana:
    image: grafana/grafana
    ports:
      - "3001:3000"
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin
```

```yaml
# prometheus.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'cadvisor'
    static_configs:
      - targets: ['cadvisor:8080']

  - job_name: 'api'
    static_configs:
      - targets: ['api:3000']
```

### Task 5: Build a Monitored Stack
- API with `/health` and `/metrics` endpoints
- Container health checks in Dockerfile
- cAdvisor for container resource metrics
- Prometheus scraping both cAdvisor and app
- Grafana dashboard showing CPU, memory, request rate

## Key Concepts
- Docker captures stdout/stderr as container logs
- `json-file` log driver with size rotation prevents disk fill
- Health checks mark containers as healthy/unhealthy
- cAdvisor exposes container resource metrics to Prometheus
- `depends_on: condition: service_healthy` uses health check status

## Success Criteria
- [ ] Container logs with size rotation
- [ ] Structured JSON logging from application
- [ ] Dockerfile HEALTHCHECK with /health endpoint
- [ ] cAdvisor + Prometheus monitoring
- [ ] Grafana dashboard with container metrics
