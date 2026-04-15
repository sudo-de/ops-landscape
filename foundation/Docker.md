# Docker

> Package your app and everything it needs into a single unit that runs identically everywhere. Docker is how modern software is shipped.

---

## Why Docker

- "Works on my machine" dies here — containers are the machine
- Faster than VMs — shares the host kernel, starts in milliseconds
- Every major CI/CD pipeline builds Docker images
- Kubernetes runs containers — Docker is the on-ramp

---

## Beginner

### Core concepts

```
Image       — a read-only template (your app + dependencies + OS layer)
Container   — a running instance of an image
Dockerfile  — instructions to build an image
Registry    — where images are stored (Docker Hub, GHCR, ECR)
Layer       — each Dockerfile instruction creates a cached layer
Volume      — persistent storage that survives container restarts
Network     — how containers talk to each other
```

### First container

```bash
docker run hello-world              # pull and run the hello-world image
docker run -it ubuntu bash          # interactive Ubuntu shell
docker run -d -p 8080:80 nginx      # nginx in background, port 8080 → 80

docker ps                           # running containers
docker ps -a                        # all containers including stopped
docker stop <container_id>          # graceful stop
docker rm <container_id>            # remove container
docker images                       # list local images
docker rmi nginx                    # remove image
docker logs <container_id>          # view logs
docker exec -it <container_id> bash # shell into running container
```

### Writing a Dockerfile

```dockerfile
# Start from an official base image
FROM node:20-alpine

# Set working directory inside the container
WORKDIR /app

# Copy dependency files first (layer cache optimization)
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy application code
COPY . .

# Expose the port your app listens on
EXPOSE 3000

# Command to run when container starts
CMD ["node", "server.js"]
```

```bash
docker build -t myapp:1.0 .         # build image tagged myapp:1.0
docker build -t myapp:latest .      # build with latest tag
docker run -p 3000:3000 myapp:1.0   # run it
```

### Docker Compose — multi-container apps

```yaml
# docker-compose.yml
services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgres://user:pass@db:5432/mydb
    depends_on:
      - db
    volumes:
      - ./logs:/app/logs

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: mydb
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

```bash
docker compose up -d                # start all services in background
docker compose down                 # stop and remove containers
docker compose logs -f app          # follow app logs
docker compose exec app bash        # shell into app container
docker compose ps                   # status of all services
```

### Project — beginner

Containerise a simple web app (any language):
1. Write a `Dockerfile` for it
2. Add a database service in `docker-compose.yml`
3. Make it start with `docker compose up`
4. Verify the app talks to the database
5. Push the image to Docker Hub

---

## Advanced

### Multi-stage builds

Keep final images small by using build stages:

```dockerfile
# Stage 1: build
FROM node:20 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: production image — only the output
FROM node:20-alpine AS production
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

```bash
# Result: ~150MB instead of ~1.2GB
docker build --target production -t myapp:prod .
```

### Image hardening

```dockerfile
FROM node:20-alpine

# Run as non-root user
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

WORKDIR /app
COPY --chown=appuser:appgroup . .

# No shell in production image
RUN npm ci --only=production

# Read-only filesystem
# (enforce at runtime: docker run --read-only)

EXPOSE 3000
CMD ["node", "server.js"]
```

```bash
# Scan image for vulnerabilities
trivy image myapp:prod

# Run with security constraints
docker run \
  --read-only \
  --tmpfs /tmp \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  -p 3000:3000 \
  myapp:prod
```

### Registry management

```bash
# Docker Hub
docker login
docker tag myapp:1.0 username/myapp:1.0
docker push username/myapp:1.0
docker pull username/myapp:1.0

# GitHub Container Registry
docker login ghcr.io -u USERNAME --password-stdin <<< "$GITHUB_TOKEN"
docker tag myapp:1.0 ghcr.io/org/myapp:1.0
docker push ghcr.io/org/myapp:1.0

# AWS ECR
aws ecr get-login-password | docker login --username AWS --password-stdin $ECR_URI
docker push $ECR_URI/myapp:1.0
```

### BuildKit — faster builds

```bash
# Enable BuildKit (default in Docker 23+)
DOCKER_BUILDKIT=1 docker build .

# Build cache from registry (useful in CI)
docker buildx build \
  --cache-from type=registry,ref=ghcr.io/org/myapp:cache \
  --cache-to type=registry,ref=ghcr.io/org/myapp:cache,mode=max \
  -t ghcr.io/org/myapp:latest \
  --push .
```

### Networking deep dive

```bash
# Bridge network (default)
docker network ls
docker network create mynet
docker run --network mynet --name app myapp
docker run --network mynet --name db postgres
# containers on same network resolve each other by name

# Inspect container network
docker inspect myapp --format '{{.NetworkSettings.IPAddress}}'

# Host network (container shares host's network stack)
docker run --network host nginx
```

### Project — advanced

Build a production-ready multi-stage Docker setup:
1. Multi-stage build — dev image with hot reload, prod image minimal
2. Non-root user in prod image
3. `.dockerignore` to exclude `node_modules`, `.git`, tests
4. Vulnerability scan with Trivy in CI, fail on CRITICAL
5. Push to GHCR with BuildKit cache enabled
6. Image size under 100MB

---

## Pro

### Rootless Docker

```bash
# Run Docker daemon without root
dockerd-rootless-setuptool.sh install
export DOCKER_HOST=unix://$XDG_RUNTIME_DIR/docker.sock
docker run hello-world
```

### Container runtime internals

```bash
# Docker uses containerd under the hood
systemctl status containerd

# runc — the actual container runner
runc list                   # list running containers

# Namespaces a container uses
docker inspect <id> --format '{{.State.Pid}}'
ls -la /proc/<pid>/ns/

# cgroups — resource limits
cat /sys/fs/cgroup/system.slice/docker-<id>.scope/memory.max
```

### gVisor — sandboxed containers

```bash
# gVisor adds a user-space kernel between container and host kernel
# Useful for running untrusted code
docker run --runtime=runsc hello-world
```

### SBOM and attestations

```bash
# Generate Software Bill of Materials
docker sbom myapp:prod

# Sign image with Cosign (sigstore)
cosign sign ghcr.io/org/myapp:latest

# Verify signature
cosign verify ghcr.io/org/myapp:latest \
  --certificate-identity=https://github.com/org/repo \
  --certificate-oidc-issuer=https://token.actions.githubusercontent.com
```

### Distroless images

```dockerfile
# No shell, no package manager — minimal attack surface
FROM gcr.io/distroless/nodejs20-debian12
COPY --from=builder /app/dist /app
EXPOSE 3000
CMD ["/app/server.js"]
```

### Project — pro

Build a zero-trust container supply chain:
1. Distroless base image
2. Multi-stage build with reproducible output (locked deps, deterministic build)
3. SBOM generated and attached to image
4. Image signed with Cosign via GitHub Actions OIDC (no long-lived keys)
5. Admission policy in Kubernetes that rejects unsigned images
6. Trivy scan results posted as PR comment

---

## Cheat sheet

```bash
# Build
docker build -t name:tag .
docker buildx build --platform linux/amd64,linux/arm64 -t name:tag --push .

# Run
docker run -d --name myapp -p 8080:80 -e ENV=prod myapp:latest
docker run --rm -it ubuntu bash          # ephemeral container

# Debug
docker logs -f myapp
docker exec -it myapp sh
docker inspect myapp
docker stats                             # live resource usage
docker system df                         # disk usage

# Cleanup
docker system prune -af                  # remove everything unused
docker volume prune                      # remove unused volumes
docker image prune -a                    # remove unused images
```

---

## Resources

| Resource | Type | Level |
|---|---|---|
| [Docker docs — Get started](https://docs.docker.com/get-started/) | Official | Beginner |
| [Play with Docker](https://labs.play-with-docker.com/) | Interactive | Beginner |
| [Dockerfile best practices](https://docs.docker.com/develop/dev-best-practices/) | Guide | Advanced |
| [Docker security cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html) | Reference | Advanced |
| [Trivy](https://trivy.dev) | Tool | Advanced |
| [Cosign / Sigstore](https://sigstore.dev) | Tool | Pro |
| [gVisor](https://gvisor.dev) | Tool | Pro |
