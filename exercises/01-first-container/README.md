# Exercise 01: First Container

## Learning Objectives
- Run, inspect, and manage Docker containers
- Understand images vs containers
- Use basic Docker CLI commands

## Tasks

### Task 1: Run Your First Container
```bash
# Pull and run
docker run hello-world

# Run an interactive container
docker run -it ubuntu:22.04 bash
# Inside: cat /etc/os-release, exit

# Run a background container
docker run -d --name my-nginx -p 8080:80 nginx:alpine
curl http://localhost:8080
```

### Task 2: Container Lifecycle
```bash
# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# Stop, start, restart
docker stop my-nginx
docker start my-nginx
docker restart my-nginx

# Remove
docker stop my-nginx && docker rm my-nginx

# Remove all stopped containers
docker container prune
```

### Task 3: Inspect & Debug
```bash
# View logs
docker logs my-nginx
docker logs -f my-nginx  # follow

# Execute command in running container
docker exec -it my-nginx sh
docker exec my-nginx cat /etc/nginx/nginx.conf

# Inspect container details
docker inspect my-nginx
docker inspect --format='{{.NetworkSettings.IPAddress}}' my-nginx

# Resource usage
docker stats
```

### Task 4: Working with Images
```bash
# List local images
docker images

# Pull specific version
docker pull python:3.12-slim

# Image details
docker image inspect python:3.12-slim

# Remove unused images
docker image prune -a
```

### Task 5: Environment Variables & Ports
```bash
# Pass environment variables
docker run -d --name my-pg \
  -e POSTGRES_PASSWORD=mysecret \
  -e POSTGRES_DB=testdb \
  -p 5432:5432 \
  postgres:16-alpine

# Verify
docker exec my-pg psql -U postgres -d testdb -c "SELECT 1"
```

## Key Concepts
- **Image**: read-only template (blueprint)
- **Container**: running instance of an image
- `-d`: detached (background), `-it`: interactive terminal
- `-p host:container`: port mapping
- `-e KEY=VALUE`: environment variables
- `docker exec`: run commands in running containers

## Success Criteria
- [ ] Run nginx, postgres, and ubuntu containers
- [ ] Map ports and access services from host
- [ ] View logs and exec into running containers
- [ ] Pass environment variables to configure services
- [ ] Clean up stopped containers and unused images
