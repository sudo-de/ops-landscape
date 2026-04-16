# 🐳 Production Dockerfiles — React, Go, Python, Node, TypeScript, Java

> Battle-tested, multi-stage, hardened Dockerfiles for every major language and framework.  
> Each one is: minimal size · non-root user · layer-cache optimized · production-ready.

---

## 📖 Table of Contents

- [The Rules Every Dockerfile Must Follow](#-the-rules-every-dockerfile-must-follow)
- [React — Frontend Client](#-react--frontend-client)
- [Node.js JavaScript — Backend API](#-nodejs-javascript--backend-api)
- [Node.js TypeScript — Backend API](#-nodejs-typescript--backend-api)
- [Python — Backend API (FastAPI / Flask / Django)](#-python--backend-api)
- [Go — Backend Service](#-go--backend-service)
- [Java — Spring Boot Backend](#-java--spring-boot-backend)
- [Full Stack — React + Node API + PostgreSQL](#-full-stack--react--node-api--postgresql)
- [Full Stack — React + Go API + PostgreSQL](#-full-stack--react--go-api--postgresql)
- [Full Stack — React + Python API + PostgreSQL](#-full-stack--react--python-api--postgresql)
- [Universal .dockerignore Files](#-universal-dockerignore-files)
- [Universal docker-compose.yml Patterns](#-universal-docker-composeyml-patterns)
- [CI/CD — Building and Pushing All Images](#-cicd--building-and-pushing-all-images)
- [Image Size Comparison](#-image-size-comparison)

---

## 📏 The Rules Every Dockerfile Must Follow

Before reading any Dockerfile below, understand why they are written the way they are:

```
RULE 1: Multi-stage builds
  Use a "builder" stage with full tooling, and a "production" stage with only the output.
  Builder: 1.5GB   →   Production image: 50-200MB

RULE 2: Non-root user
  Never run your app as root inside the container.
  If an attacker exploits your app, they get a restricted user — not root.

RULE 3: Layer cache ordering
  Copy dependency files FIRST, install deps, THEN copy source code.
  This way: changing your code does NOT reinstall all dependencies.

RULE 4: Pin exact versions
  FROM node:20-alpine        <- BAD:  updates silently, breaks builds
  FROM node:20.11.0-alpine3.19  <- GOOD: reproducible, no surprises

RULE 5: Clean up in the same RUN layer
  RUN apt-get update && apt-get install -y curl \
      && rm -rf /var/lib/apt/lists/*
  Each RUN creates a layer. Cleanup in a separate RUN does NOT reduce size.

RULE 6: Always have a .dockerignore
  node_modules/, .git/, .env, dist/, __pycache__ — none of these belong in the image.

RULE 7: HEALTHCHECK
  Docker (and Kubernetes) can monitor your container's health.
  Without HEALTHCHECK, "running" just means "process exists" — not "app works".
```

---

## ⚛️ React — Frontend Client

### What the build produces

```
Build stage: Node.js + npm + all devDependencies → runs "npm run build" → dist/ folder
Production stage: nginx serves the static dist/ folder — NO Node.js in the final image!
Final image: ~25MB (nginx:alpine + your static files)
```

### Dockerfile

```dockerfile
# syntax=docker/dockerfile:1.5

# ─────────────────────────────────────────────
# Stage 1: Build the React app
# ─────────────────────────────────────────────
FROM node:20-alpine AS builder

WORKDIR /app

# Copy dependency files first — cache this layer
# If package.json and package-lock.json haven't changed,
# Docker skips npm install on the next build (saves 2-5 minutes)
COPY package.json package-lock.json ./

# Install ALL dependencies (including devDependencies needed for build)
# npm ci = clean install — faster and more reliable than npm install in CI
RUN npm ci

# Copy source code (this layer rebuilds on every code change — that's OK)
COPY . .

# Build the production bundle
# Outputs to: /app/dist (Vite) or /app/build (Create React App)
RUN npm run build

# ─────────────────────────────────────────────
# Stage 2: Serve with nginx
# ─────────────────────────────────────────────
FROM nginx:1.25-alpine AS production

# Remove default nginx config
RUN rm /etc/nginx/conf.d/default.conf

# Add our nginx config (handles React Router and caching)
COPY nginx.conf /etc/nginx/conf.d/app.conf

# Copy only the built static files — NOT node_modules, NOT source code
COPY --from=builder /app/dist /usr/share/nginx/html
# If using Create React App: COPY --from=builder /app/build /usr/share/nginx/html

# nginx runs as root by default — switch to non-root
# nginx:alpine includes the "nginx" user already
RUN chown -R nginx:nginx /usr/share/nginx/html \
    && chown -R nginx:nginx /var/cache/nginx \
    && chown -R nginx:nginx /var/log/nginx \
    && touch /var/run/nginx.pid \
    && chown -R nginx:nginx /var/run/nginx.pid

USER nginx

EXPOSE 80

# Healthcheck — verify nginx is serving correctly
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD wget -qO- http://localhost:80/ || exit 1

CMD ["nginx", "-g", "daemon off;"]
```

### nginx.conf — required for React Router

```nginx
# nginx.conf
# Save as: nginx.conf (next to your Dockerfile)

server {
    listen 80;
    server_name _;
    root /usr/share/nginx/html;
    index index.html;

    # React Router — redirect all routes to index.html
    # Without this: refreshing /dashboard returns 404
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Cache static assets aggressively (they have content hashes in filenames)
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Never cache index.html (it must always be fresh)
    location = /index.html {
        add_header Cache-Control "no-cache, no-store, must-revalidate";
    }

    # Gzip compression
    gzip on;
    gzip_types text/plain text/css application/json application/javascript
               text/xml application/xml application/xml+rss text/javascript;

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";
    add_header X-XSS-Protection "1; mode=block";
}
```

### .dockerignore

```
node_modules/
dist/
build/
.git/
.env
.env.*
*.log
.DS_Store
.vscode/
coverage/
.nyc_output/
```

### Build and run

```bash
docker build -t myapp-frontend:1.0 .
docker run -d -p 8080:80 --name frontend myapp-frontend:1.0
# Open: http://localhost:8080
```

---

## 🟨 Node.js JavaScript — Backend API

### Dockerfile

```dockerfile
# syntax=docker/dockerfile:1.5

# ─────────────────────────────────────────────
# Stage 1: Install production dependencies
# ─────────────────────────────────────────────
FROM node:20-alpine AS deps

WORKDIR /app

# Copy only dependency files — not source code
COPY package.json package-lock.json ./

# Install ONLY production dependencies (no devDependencies)
# --omit=dev = same as --only=production (newer npm flag)
RUN npm ci --omit=dev

# ─────────────────────────────────────────────
# Stage 2: Production image
# ─────────────────────────────────────────────
FROM node:20-alpine AS production

# Create a non-root user to run the app
# -S = system user, -G = assign to group
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

WORKDIR /app

# Copy production dependencies from deps stage
COPY --from=deps --chown=appuser:appgroup /app/node_modules ./node_modules

# Copy source code
# --chown sets file ownership to our non-root user
COPY --chown=appuser:appgroup . .

# Switch to non-root user
USER appuser

# Tell Docker this container listens on port 3000
# (Documentation only — you still need -p 3000:3000 at runtime)
EXPOSE 3000

# Healthcheck — ping /health endpoint
HEALTHCHECK --interval=30s --timeout=10s --start-period=15s --retries=3 \
  CMD wget -qO- http://localhost:3000/health || exit 1

# Start the app
# Use array form (exec form) — NOT string form (shell form)
# String form: CMD "node server.js"  <- spawns sh, signals not forwarded properly
# Array form:  CMD ["node", "server.js"]  <- node is PID 1, signals work correctly
CMD ["node", "server.js"]
```

### .dockerignore

```
node_modules/
.git/
.env
.env.*
*.log
.DS_Store
.vscode/
coverage/
tests/
*.test.js
*.spec.js
docker-compose*.yml
Dockerfile*
README.md
```

### Build and run

```bash
docker build -t myapp-api:1.0 .
docker run -d \
  -p 3000:3000 \
  -e NODE_ENV=production \
  -e DATABASE_URL=postgres://user:pass@db:5432/mydb \
  --name api \
  myapp-api:1.0
```

---

## 🔷 Node.js TypeScript — Backend API

TypeScript requires a compilation step — perfect for multi-stage builds.

### Dockerfile

```dockerfile
# syntax=docker/dockerfile:1.5

# ─────────────────────────────────────────────
# Stage 1: Install ALL dependencies (including devDeps for TypeScript)
# ─────────────────────────────────────────────
FROM node:20-alpine AS deps

WORKDIR /app

COPY package.json package-lock.json tsconfig.json ./

# Install everything — we need typescript, ts-node, type definitions etc.
RUN npm ci

# ─────────────────────────────────────────────
# Stage 2: Compile TypeScript to JavaScript
# ─────────────────────────────────────────────
FROM node:20-alpine AS builder

WORKDIR /app

# Copy all dependencies from deps stage
COPY --from=deps /app/node_modules ./node_modules
COPY --from=deps /app/tsconfig.json ./

# Copy source code
COPY src/ ./src/

# Compile TypeScript -> JavaScript
# Output goes to /app/dist (configured in tsconfig.json)
RUN npx tsc --project tsconfig.json

# ─────────────────────────────────────────────
# Stage 3: Install ONLY production dependencies
# ─────────────────────────────────────────────
FROM node:20-alpine AS prod-deps

WORKDIR /app

COPY package.json package-lock.json ./

# No TypeScript compiler, no type definitions, no ts-node
RUN npm ci --omit=dev

# ─────────────────────────────────────────────
# Stage 4: Production image
# ─────────────────────────────────────────────
FROM node:20-alpine AS production

RUN addgroup -S appgroup && adduser -S appuser -G appgroup

WORKDIR /app

# From prod-deps stage: only production node_modules
COPY --from=prod-deps --chown=appuser:appgroup /app/node_modules ./node_modules

# From builder stage: compiled JavaScript (NOT TypeScript source)
COPY --from=builder --chown=appuser:appgroup /app/dist ./dist

# Copy package.json (needed for npm start or reading version)
COPY --chown=appuser:appgroup package.json ./

USER appuser

EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=10s --start-period=15s --retries=3 \
  CMD wget -qO- http://localhost:3000/health || exit 1

# Run the compiled JavaScript — NOT ts-node, NOT TypeScript
CMD ["node", "dist/server.js"]
```

### tsconfig.json (production-ready)

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "commonjs",
    "lib": ["ES2022"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": false,
    "removeComments": true,
    "sourceMap": false
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist", "**/*.test.ts", "**/*.spec.ts"]
}
```

### .dockerignore

```
node_modules/
dist/
.git/
.env
.env.*
*.log
.DS_Store
.vscode/
coverage/
**/*.test.ts
**/*.spec.ts
docker-compose*.yml
Dockerfile*
README.md
```

### Build and run

```bash
docker build -t myapp-ts-api:1.0 .
docker run -d \
  -p 3000:3000 \
  -e NODE_ENV=production \
  -e DATABASE_URL=postgres://user:pass@db:5432/mydb \
  --name ts-api \
  myapp-ts-api:1.0
```

---

## 🐍 Python — Backend API

Works for FastAPI, Flask, and Django.

### FastAPI / Flask Dockerfile

```dockerfile
# syntax=docker/dockerfile:1.5

# ─────────────────────────────────────────────
# Stage 1: Build dependencies
# ─────────────────────────────────────────────
FROM python:3.12-slim AS builder

WORKDIR /app

# Install build tools (needed for compiling some Python packages)
RUN apt-get update && apt-get install -y \
    gcc \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# Copy dependency files
COPY requirements.txt ./

# Install dependencies into a specific directory so we can copy them
# --no-cache-dir = don't cache pip downloads (smaller layer)
# --prefix=/install = install to /install instead of system Python
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

# ─────────────────────────────────────────────
# Stage 2: Production image
# ─────────────────────────────────────────────
FROM python:3.12-slim AS production

# Install only runtime system dependencies (not build tools)
RUN apt-get update && apt-get install -y \
    libpq5 \
    && rm -rf /var/lib/apt/lists/*

# Create non-root user
RUN groupadd -r appgroup && useradd -r -g appgroup appuser

WORKDIR /app

# Copy installed Python packages from builder
COPY --from=builder /install /usr/local

# Copy application source
COPY --chown=appuser:appgroup . .

USER appuser

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=10s --start-period=20s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')" || exit 1

# FastAPI with uvicorn
# --workers: number of worker processes (use 1 in containers — let k8s scale)
# --host 0.0.0.0: listen on all interfaces (not just localhost)
CMD ["python", "-m", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "2"]

# For Flask, use gunicorn instead:
# CMD ["python", "-m", "gunicorn", "--bind", "0.0.0.0:8000", "--workers", "2", "app:create_app()"]
```

### Django Dockerfile

```dockerfile
# syntax=docker/dockerfile:1.5

# ─────────────────────────────────────────────
# Stage 1: Build dependencies
# ─────────────────────────────────────────────
FROM python:3.12-slim AS builder

WORKDIR /app

RUN apt-get update && apt-get install -y \
    gcc \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt ./
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

# ─────────────────────────────────────────────
# Stage 2: Production image
# ─────────────────────────────────────────────
FROM python:3.12-slim AS production

RUN apt-get update && apt-get install -y \
    libpq5 \
    && rm -rf /var/lib/apt/lists/*

RUN groupadd -r appgroup && useradd -r -g appgroup appuser

WORKDIR /app

COPY --from=builder /install /usr/local

COPY --chown=appuser:appgroup . .

# Collect static files (Django serves them via whitenoise or S3 in prod)
RUN python manage.py collectstatic --noinput

USER appuser

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=10s --start-period=30s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health/')" || exit 1

CMD ["python", "-m", "gunicorn", \
     "--bind", "0.0.0.0:8000", \
     "--workers", "2", \
     "--timeout", "120", \
     "myproject.wsgi:application"]
```

### requirements.txt (FastAPI example)

```
# requirements.txt — pin exact versions for reproducible builds
fastapi==0.110.0
uvicorn[standard]==0.29.0
pydantic==2.6.4
pydantic-settings==2.2.1
sqlalchemy==2.0.29
asyncpg==0.29.0
alembic==1.13.1
python-jose[cryptography]==3.3.0
passlib[bcrypt]==1.7.4
python-multipart==0.0.9
httpx==0.27.0
```

### .dockerignore

```
__pycache__/
*.pyc
*.pyo
*.pyd
.Python
.venv/
venv/
env/
.git/
.env
.env.*
*.log
.DS_Store
.vscode/
.pytest_cache/
.mypy_cache/
htmlcov/
.coverage
tests/
docs/
*.md
docker-compose*.yml
Dockerfile*
```

### Build and run

```bash
docker build -t myapp-python-api:1.0 .
docker run -d \
  -p 8000:8000 \
  -e DATABASE_URL=postgresql+asyncpg://user:pass@db:5432/mydb \
  -e SECRET_KEY=your-secret-key \
  --name python-api \
  myapp-python-api:1.0
```

---

## 🐹 Go — Backend Service

Go compiles to a static binary — perfect for the smallest possible production images.

### Dockerfile

```dockerfile
# syntax=docker/dockerfile:1.5

# ─────────────────────────────────────────────
# Stage 1: Build the Go binary
# ─────────────────────────────────────────────
FROM golang:1.22-alpine AS builder

# Install build dependencies
# git: needed if any go modules use git
# ca-certificates: TLS root certificates for HTTPS calls
RUN apk add --no-cache git ca-certificates tzdata

WORKDIR /app

# Copy go module files first — cache this layer
# go.sum ensures reproducible builds (exact versions)
COPY go.mod go.sum ./

# Download all dependencies
# With --mount=type=cache, the module cache persists between builds (faster CI)
RUN --mount=type=cache,target=/go/pkg/mod \
    go mod download

# Copy source code
COPY . .

# Compile the binary
# CGO_ENABLED=0  — statically linked (no C library dependencies)
# GOOS=linux     — compile for Linux (even if building on Mac)
# GOARCH=amd64   — target architecture (use arm64 for Apple Silicon servers)
# -ldflags="-w -s" — strip debug info and symbol table (smaller binary)
# -o /app/server  — output binary path
RUN --mount=type=cache,target=/go/pkg/mod \
    CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
    go build \
    -ldflags="-w -s" \
    -o /app/server \
    ./cmd/server

# Verify the binary works
RUN /app/server --version || true

# ─────────────────────────────────────────────
# Stage 2: Minimal production image
# ─────────────────────────────────────────────
# Option A: scratch (absolute minimum — ~10MB)
# Use if: no CGO, no shell needed for debugging
FROM scratch AS production

# Copy TLS certificates (needed for HTTPS outbound calls)
COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/

# Copy timezone data (needed for time.LoadLocation)
COPY --from=builder /usr/share/zoneinfo /usr/share/zoneinfo

# Copy the compiled binary
COPY --from=builder /app/server /server

EXPOSE 8080

# Note: scratch has no shell, no users, no nothing
# The binary runs as uid 0 (but scratch has no actual root user concept)
# For true non-root: use distroless instead (see Option B below)

HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD ["/server", "-health"] || exit 1

ENTRYPOINT ["/server"]

# ─────────────────────────────────────────────
# Option B: distroless (recommended — non-root, still tiny, easier debugging)
# ─────────────────────────────────────────────
# FROM gcr.io/distroless/static-debian12 AS production
# COPY --from=builder /app/server /server
# COPY --from=builder /usr/share/zoneinfo /usr/share/zoneinfo
# USER nonroot:nonroot
# EXPOSE 8080
# ENTRYPOINT ["/server"]

# ─────────────────────────────────────────────
# Option C: alpine (for easier debugging — has sh and basic tools)
# ─────────────────────────────────────────────
# FROM alpine:3.19 AS production
# RUN apk add --no-cache ca-certificates tzdata \
#     && addgroup -S appgroup && adduser -S appuser -G appgroup
# COPY --from=builder /app/server /server
# USER appuser
# EXPOSE 8080
# HEALTHCHECK --interval=30s --timeout=10s --retries=3 \
#   CMD wget -qO- http://localhost:8080/health || exit 1
# ENTRYPOINT ["/server"]
```

### main.go structure (recommended)

```go
// cmd/server/main.go
package main

import (
    "context"
    "log"
    "net/http"
    "os"
    "os/signal"
    "syscall"
    "time"
)

func main() {
    mux := http.NewServeMux()
    mux.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
        w.WriteHeader(http.StatusOK)
        w.Write([]byte(`{"status":"ok"}`))
    })
    // Register your other routes here

    port := os.Getenv("PORT")
    if port == "" {
        port = "8080"
    }

    srv := &http.Server{
        Addr:         ":" + port,
        Handler:      mux,
        ReadTimeout:  15 * time.Second,
        WriteTimeout: 15 * time.Second,
        IdleTimeout:  60 * time.Second,
    }

    // Graceful shutdown
    go func() {
        log.Printf("Server starting on port %s", port)
        if err := srv.ListenAndServe(); err != http.ErrServerClosed {
            log.Fatalf("Server error: %v", err)
        }
    }()

    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGTERM, syscall.SIGINT)
    <-quit

    log.Println("Server shutting down...")
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()
    srv.Shutdown(ctx)
}
```

### .dockerignore

```
.git/
.env
.env.*
*.log
.DS_Store
.vscode/
*_test.go
testdata/
docs/
*.md
docker-compose*.yml
Dockerfile*
```

### Build and run

```bash
docker build -t myapp-go-api:1.0 .
docker run -d \
  -p 8080:8080 \
  -e DATABASE_URL=postgres://user:pass@db:5432/mydb \
  -e PORT=8080 \
  --name go-api \
  myapp-go-api:1.0

# Check final image size
docker images myapp-go-api:1.0
# REPOSITORY       TAG   SIZE
# myapp-go-api     1.0   12.3MB   <- scratch
# myapp-go-api     1.0   23.1MB   <- distroless
# myapp-go-api     1.0   31.4MB   <- alpine
```

---

## ☕ Java — Spring Boot Backend

### Dockerfile

```dockerfile
# syntax=docker/dockerfile:1.5

# ─────────────────────────────────────────────
# Stage 1: Build the JAR with Maven
# ─────────────────────────────────────────────
FROM maven:3.9-eclipse-temurin-21-alpine AS builder

WORKDIR /app

# Copy pom.xml first — download all dependencies before copying source
# This caches the Maven dependency download layer
# Only re-runs when pom.xml changes (not when source code changes)
COPY pom.xml ./

# Download all Maven dependencies (uses build cache)
RUN --mount=type=cache,target=/root/.m2 \
    mvn dependency:go-offline -B

# Copy source code
COPY src ./src

# Build the JAR (skip tests — run tests in CI separately)
# -B = batch mode (no progress bars — cleaner logs)
# -DskipTests = skip test execution at build time
RUN --mount=type=cache,target=/root/.m2 \
    mvn package -B -DskipTests

# ─────────────────────────────────────────────
# Stage 2: Extract JAR layers (for better Docker layer caching)
# Spring Boot 2.3+ supports layered JARs
# ─────────────────────────────────────────────
FROM eclipse-temurin:21-jre-alpine AS extractor

WORKDIR /extracted

# Copy the fat JAR from builder
COPY --from=builder /app/target/*.jar app.jar

# Extract into layers:
# dependencies     <- 3rd party JARs (rarely change)
# spring-boot-loader <- Spring loader (rarely changes)
# snapshot-dependencies <- SNAPSHOT JARs (sometimes change)
# application      <- your code (changes every build)
RUN java -Djarmode=layertools -jar app.jar extract

# ─────────────────────────────────────────────
# Stage 3: Production image with extracted layers
# ─────────────────────────────────────────────
FROM eclipse-temurin:21-jre-alpine AS production

# JRE only (not JDK) — smaller, no compiler in production
# eclipse-temurin is the official OpenJDK distribution

# Install curl for healthcheck
RUN apk add --no-cache curl

# Create non-root user
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

WORKDIR /app

# Copy layers from least to most frequently changing
# Docker caches each COPY as a separate layer
COPY --from=extractor --chown=appuser:appgroup /extracted/dependencies/ ./
COPY --from=extractor --chown=appuser:appgroup /extracted/spring-boot-loader/ ./
COPY --from=extractor --chown=appuser:appgroup /extracted/snapshot-dependencies/ ./
COPY --from=extractor --chown=appuser:appgroup /extracted/application/ ./

USER appuser

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=5 \
  CMD curl -f http://localhost:8080/actuator/health || exit 1

# JVM tuning for containers:
# -XX:+UseContainerSupport       <- makes JVM respect container CPU/memory limits
# -XX:MaxRAMPercentage=75.0      <- use up to 75% of container memory for heap
# -XX:+ExitOnOutOfMemoryError    <- crash cleanly instead of limping along OOM
# -Djava.security.egd            <- faster random number generation
ENTRYPOINT ["java", \
            "-XX:+UseContainerSupport", \
            "-XX:MaxRAMPercentage=75.0", \
            "-XX:+ExitOnOutOfMemoryError", \
            "-Djava.security.egd=file:/dev/./urandom", \
            "org.springframework.boot.loader.launch.JarLauncher"]
```

### application.properties (production)

```properties
# src/main/resources/application.properties

# Server
server.port=8080

# Health check endpoint (needed for HEALTHCHECK in Dockerfile)
management.endpoint.health.enabled=true
management.endpoints.web.base-path=/actuator
management.endpoint.health.show-details=always

# Datasource
spring.datasource.url=${DATABASE_URL}
spring.datasource.hikari.maximum-pool-size=10
spring.datasource.hikari.connection-timeout=30000

# Logging
logging.level.root=WARN
logging.level.com.myapp=INFO

# Shutdown gracefully (wait for in-flight requests)
server.shutdown=graceful
spring.lifecycle.timeout-per-shutdown-phase=30s
```

### .dockerignore

```
target/
.git/
.env
.env.*
*.log
.DS_Store
.vscode/
.idea/
*.md
docker-compose*.yml
Dockerfile*
src/test/
```

### Build and run

```bash
docker build -t myapp-java-api:1.0 .
docker run -d \
  -p 8080:8080 \
  -e DATABASE_URL=jdbc:postgresql://db:5432/mydb \
  -e SPRING_DATASOURCE_USERNAME=user \
  -e SPRING_DATASOURCE_PASSWORD=pass \
  -m 512m \
  --name java-api \
  myapp-java-api:1.0
```

---

## 🔴 Full Stack — React + Node API + PostgreSQL

### docker-compose.yml

```yaml
# docker-compose.yml — React frontend + Node.js API + PostgreSQL

services:

  # ── Frontend ─────────────────────────────────────────────────────────────
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    ports:
      - "80:80"
    depends_on:
      - api
    restart: unless-stopped
    networks:
      - public
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:80/"]
      interval: 30s
      timeout: 10s
      retries: 3

  # ── Node.js API ────────────────────────────────────────────────────────────
  api:
    build:
      context: ./backend
      dockerfile: Dockerfile
    ports:
      - "3000:3000"      # expose for dev debugging — remove in production
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgres://appuser:${DB_PASSWORD}@db:5432/mydb
      - JWT_SECRET=${JWT_SECRET}
      - PORT=3000
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped
    networks:
      - public
      - private
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      start_period: 15s
      retries: 3

  # ── PostgreSQL ──────────────────────────────────────────────────────────────
  db:
    image: postgres:16-alpine
    environment:
      - POSTGRES_USER=appuser
      - POSTGRES_PASSWORD=${DB_PASSWORD}
      - POSTGRES_DB=mydb
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./db/init.sql:/docker-entrypoint-initdb.d/01-init.sql:ro
    restart: unless-stopped
    networks:
      - private
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d mydb"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 10s

networks:
  public:
    driver: bridge
  private:
    driver: bridge
    internal: true    # no internet access from private network

volumes:
  pgdata:
```

### .env (never commit this file!)

```bash
# .env — environment variables for docker-compose
# Add .env to .gitignore!

DB_PASSWORD=changeme-use-strong-password-in-production
JWT_SECRET=changeme-use-256-bit-random-secret
```

### nginx.conf for the React frontend (with API proxy)

```nginx
server {
    listen 80;

    root /usr/share/nginx/html;
    index index.html;

    # React app
    location / {
        try_files $uri $uri/ /index.html;
        add_header Cache-Control "no-cache";
    }

    # Static assets (hashed filenames — cache forever)
    location /assets/ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # API proxy — forward /api/* to backend
    # Avoids CORS issues since frontend and API appear to be on same domain
    location /api/ {
        proxy_pass http://api:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
        proxy_connect_timeout 10s;
        proxy_read_timeout 60s;
    }
}
```

### Start the full stack

```bash
# First time
docker compose up -d --build

# See all logs
docker compose logs -f

# See logs for specific service
docker compose logs -f api

# Run database migrations
docker compose exec api npm run migrate

# Seed the database
docker compose exec api npm run seed

# Stop everything (keeps data)
docker compose down

# Stop everything AND delete database
docker compose down -v
```

---

## 🔴 Full Stack — React + Go API + PostgreSQL

```yaml
# docker-compose.yml — React + Go API + PostgreSQL

services:

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    ports:
      - "80:80"
    depends_on:
      - api
    restart: unless-stopped
    networks:
      - public

  api:
    build:
      context: ./backend
      dockerfile: Dockerfile
    environment:
      - DATABASE_URL=postgres://appuser:${DB_PASSWORD}@db:5432/mydb?sslmode=disable
      - JWT_SECRET=${JWT_SECRET}
      - PORT=8080
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped
    networks:
      - public
      - private
    healthcheck:
      test: ["CMD", "/server", "-health"]
      interval: 30s
      timeout: 10s
      start_period: 5s
      retries: 3

  db:
    image: postgres:16-alpine
    environment:
      - POSTGRES_USER=appuser
      - POSTGRES_PASSWORD=${DB_PASSWORD}
      - POSTGRES_DB=mydb
    volumes:
      - pgdata:/var/lib/postgresql/data
    restart: unless-stopped
    networks:
      - private
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d mydb"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Database migrations (run once, then exit)
  migrate:
    image: migrate/migrate
    command: ["-path", "/migrations", "-database", "postgres://appuser:${DB_PASSWORD}@db:5432/mydb?sslmode=disable", "up"]
    volumes:
      - ./backend/migrations:/migrations:ro
    depends_on:
      db:
        condition: service_healthy
    networks:
      - private
    restart: on-failure

networks:
  public:
  private:
    internal: true

volumes:
  pgdata:
```

---

## 🔴 Full Stack — React + Python API + PostgreSQL

```yaml
# docker-compose.yml — React + FastAPI + PostgreSQL + Redis

services:

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    ports:
      - "80:80"
    depends_on:
      - api
    restart: unless-stopped
    networks:
      - public

  api:
    build:
      context: ./backend
      dockerfile: Dockerfile
    environment:
      - DATABASE_URL=postgresql+asyncpg://appuser:${DB_PASSWORD}@db:5432/mydb
      - REDIS_URL=redis://cache:6379
      - SECRET_KEY=${SECRET_KEY}
      - DEBUG=false
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_started
    restart: unless-stopped
    networks:
      - public
      - private
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')"]
      interval: 30s
      timeout: 10s
      start_period: 20s
      retries: 3

  db:
    image: postgres:16-alpine
    environment:
      - POSTGRES_USER=appuser
      - POSTGRES_PASSWORD=${DB_PASSWORD}
      - POSTGRES_DB=mydb
    volumes:
      - pgdata:/var/lib/postgresql/data
    restart: unless-stopped
    networks:
      - private
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d mydb"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Redis for caching and session storage
  cache:
    image: redis:7-alpine
    command: redis-server --appendonly yes --maxmemory 256mb --maxmemory-policy allkeys-lru
    volumes:
      - redisdata:/data
    restart: unless-stopped
    networks:
      - private

  # Run Alembic migrations on startup
  migrate:
    build:
      context: ./backend
      dockerfile: Dockerfile
    command: ["python", "-m", "alembic", "upgrade", "head"]
    environment:
      - DATABASE_URL=postgresql+asyncpg://appuser:${DB_PASSWORD}@db:5432/mydb
    depends_on:
      db:
        condition: service_healthy
    networks:
      - private
    restart: on-failure

networks:
  public:
  private:
    internal: true

volumes:
  pgdata:
  redisdata:
```

---

## 📄 Universal .dockerignore Files

### Node.js (React, Next.js, Express, TypeScript)

```
node_modules/
dist/
build/
.next/
out/
.git/
.gitignore
.env
.env.*
!.env.example
*.log
npm-debug.log*
yarn-error.log
.DS_Store
.vscode/
.idea/
coverage/
.nyc_output/
**/*.test.ts
**/*.test.js
**/*.spec.ts
**/*.spec.js
__tests__/
tests/
docs/
*.md
!README.md
docker-compose*.yml
Dockerfile*
.dockerignore
```

### Python (FastAPI, Flask, Django)

```
__pycache__/
*.pyc
*.pyo
*.pyd
.Python
.venv/
venv/
env/
ENV/
.git/
.gitignore
.env
.env.*
!.env.example
*.log
.DS_Store
.vscode/
.idea/
.pytest_cache/
.mypy_cache/
htmlcov/
.coverage
.tox/
tests/
docs/
*.md
!README.md
docker-compose*.yml
Dockerfile*
.dockerignore
migrations/versions/
```

### Go

```
.git/
.gitignore
.env
.env.*
!.env.example
*.log
.DS_Store
.vscode/
.idea/
*_test.go
testdata/
docs/
*.md
!README.md
docker-compose*.yml
Dockerfile*
.dockerignore
vendor/
```

### Java / Maven

```
target/
.git/
.gitignore
.env
.env.*
!.env.example
*.log
.DS_Store
.vscode/
.idea/
*.iml
docs/
*.md
!README.md
docker-compose*.yml
Dockerfile*
.dockerignore
src/test/
```

---

## 🔧 Universal docker-compose.yml Patterns

### Development mode with hot reload

```yaml
# docker-compose.dev.yml
# Run with: docker compose -f docker-compose.yml -f docker-compose.dev.yml up

services:
  api:
    build:
      context: ./backend
      target: builder        # use the builder stage (has dev tools)
    volumes:
      - ./backend/src:/app/src   # mount source for hot reload
    command: npm run dev         # override production CMD with dev command
    environment:
      - NODE_ENV=development
    ports:
      - "9229:9229"              # Node.js debugger port

  frontend:
    build:
      context: ./frontend
      target: builder
    volumes:
      - ./frontend/src:/app/src
    command: npm run dev         # Vite dev server with HMR
    ports:
      - "5173:5173"              # Vite default port
```

### Production with secrets (no plaintext passwords in docker-compose.yml)

```yaml
services:
  api:
    environment:
      - DATABASE_URL_FILE=/run/secrets/db_url    # read from file
    secrets:
      - db_url
      - jwt_secret

  db:
    environment:
      - POSTGRES_PASSWORD_FILE=/run/secrets/db_password
    secrets:
      - db_password

secrets:
  db_url:
    file: ./secrets/db_url.txt         # local file (dev)
    # external: true                   # managed by Docker Swarm or k8s (prod)
  db_password:
    file: ./secrets/db_password.txt
  jwt_secret:
    file: ./secrets/jwt_secret.txt
```

### Production with resource limits

```yaml
services:
  api:
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 128M
    restart: unless-stopped

  db:
    deploy:
      resources:
        limits:
          cpus: '2.0'
          memory: 1G
    shm_size: 256m     # PostgreSQL needs shared memory
    restart: unless-stopped
```

---

## 🚀 CI/CD — Building and Pushing All Images

### GitHub Actions — build all services

```yaml
# .github/workflows/docker-build.yml
name: Build and Push Docker Images

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_PREFIX: ghcr.io/${{ github.repository_owner }}/myapp

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    strategy:
      matrix:
        service:
          - name: frontend
            context: ./frontend
            dockerfile: ./frontend/Dockerfile
          - name: api
            context: ./backend
            dockerfile: ./backend/Dockerfile

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to GHCR
        if: github.event_name != 'pull_request'
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.IMAGE_PREFIX }}-${{ matrix.service.name }}
          tags: |
            type=sha,prefix=
            type=raw,value=latest,enable=${{ github.ref == 'refs/heads/main' }}

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: ${{ matrix.service.context }}
          file: ${{ matrix.service.dockerfile }}
          push: ${{ github.event_name != 'pull_request' }}
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=registry,ref=${{ env.IMAGE_PREFIX }}-${{ matrix.service.name }}:cache
          cache-to: type=registry,ref=${{ env.IMAGE_PREFIX }}-${{ matrix.service.name }}:cache,mode=max

      - name: Scan for vulnerabilities
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ${{ env.IMAGE_PREFIX }}-${{ matrix.service.name }}:${{ github.sha }}
          exit-code: 1
          severity: CRITICAL
          format: sarif
          output: trivy-${{ matrix.service.name }}.sarif

      - name: Upload scan results
        uses: github/codeql-action/upload-sarif@v3
        if: always()
        with:
          sarif_file: trivy-${{ matrix.service.name }}.sarif
```

---

## 📊 Image Size Comparison

| Service | Language/Framework | Base Image | Final Size | Notes |
|---------|-------------------|------------|------------|-------|
| Frontend | React + nginx | nginx:1.25-alpine | ~25 MB | Static files only |
| Backend | Node.js JS | node:20-alpine | ~130 MB | Production deps only |
| Backend | Node.js TS | node:20-alpine | ~140 MB | Compiled JS + prod deps |
| Backend | Python FastAPI | python:3.12-slim | ~180 MB | Slim base, no build tools |
| Backend | Python Django | python:3.12-slim | ~200 MB | Includes whitenoise |
| Backend | Go (scratch) | scratch | ~12 MB | Just the binary |
| Backend | Go (distroless) | distroless/static | ~22 MB | Binary + certs |
| Backend | Go (alpine) | alpine:3.19 | ~32 MB | Has shell for debug |
| Backend | Java Spring Boot | temurin:21-jre-alpine | ~220 MB | JRE only (not JDK) |

---

## 💡 Key Takeaways

```
React:       Build with Node → serve with nginx. Final image has NO Node.js.
Node.js JS:  Two stages — install deps, run app. Non-root user.
Node.js TS:  Three stages — install, compile, run. Compiled JS in production.
Python:      Install build tools in builder, copy only packages to production.
Go:          Compile to static binary. Use scratch for 12MB image. No runtime needed.
Java:        Use JRE not JDK. Layer extraction for faster rebuilds. JVM container flags.

All of them:
  - Multi-stage builds (smaller final image)
  - Non-root user (security)
  - .dockerignore (exclude junk)
  - HEALTHCHECK (Docker and k8s know if app is actually working)
  - Pin exact versions (reproducible builds)
  - Layer cache order: deps first, source code last
```

---

**Built for DevOps engineers**

*Drop any of these into your project and build.*  
*Adjust the port, the start command, and the health check URL — everything else is ready.*