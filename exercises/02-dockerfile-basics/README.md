# Exercise 02: Dockerfile Basics

## Learning Objectives
- Write Dockerfiles from scratch
- Understand layer caching and build context
- Use .dockerignore to exclude files

## Tasks

### Task 1: Python App
```dockerfile
# Dockerfile
FROM python:3.12-slim

WORKDIR /app

# Copy requirements first (layer caching)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Then copy source
COPY . .

EXPOSE 8000

CMD ["python", "-m", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Task 2: Node.js App
```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .

EXPOSE 3000

CMD ["node", "server.js"]
```

### Task 3: .dockerignore
```
# .dockerignore
node_modules
.git
.gitignore
.env
.env.local
*.md
dist
coverage
.next
__pycache__
*.pyc
.venv
```

### Task 4: Build & Run
```bash
# Build image
docker build -t my-python-app .

# Build with tag
docker build -t my-python-app:v1.0 .

# Run the image
docker run -d -p 8000:8000 --name app my-python-app:v1.0
curl http://localhost:8000/health
```

### Task 5: ENTRYPOINT vs CMD
```dockerfile
# CMD — default command, can be overridden
CMD ["python", "app.py"]
# docker run myimage python other.py  ← overrides CMD

# ENTRYPOINT — always runs, CMD provides default args
ENTRYPOINT ["python"]
CMD ["app.py"]
# docker run myimage other.py  ← runs: python other.py

# Best practice: ENTRYPOINT for the executable, CMD for default args
ENTRYPOINT ["uvicorn"]
CMD ["main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Task 6: Build a Go App Image
```dockerfile
FROM golang:1.22-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o /server .

FROM scratch
COPY --from=builder /server /server
EXPOSE 8080
ENTRYPOINT ["/server"]
```

## Key Concepts
- `WORKDIR` sets the working directory (creates if missing)
- Copy dependency files first, then source → maximises layer cache
- `COPY . .` sends build context → use `.dockerignore` to exclude junk
- `EXPOSE` documents the port (doesn't publish it — still need `-p`)
- `RUN` creates a new layer; chain commands with `&&` to reduce layers

## Success Criteria
- [ ] Dockerfile for Python and Node.js apps
- [ ] .dockerignore excluding node_modules, .git, .env
- [ ] Layer caching — dependencies installed before source copy
- [ ] ENTRYPOINT vs CMD understood and demonstrated
- [ ] Image builds and runs successfully
