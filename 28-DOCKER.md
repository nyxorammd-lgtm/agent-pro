# DOCKER

## Docker and Container Best Practices

---

## Purpose

Define Docker best practices for Dockerfile creation, Docker Compose, multi-stage builds, security, and optimization. Docker provides consistent environments from development to production.

## Scope

All containerization practices.

## Core Principles

1. **Minimal images** — Smaller attack surface, faster pulls
2. **Security scanning** — No known vulnerabilities
3. **Layer optimization** — Minimize image layers
4. **Non-root user** — Don't run as root
5. **Multi-stage builds** — Separate build and runtime

## Dockerfile Best Practices

### Node.js Application

```dockerfile
# Stage 1: Build
FROM node:20-alpine AS builder

WORKDIR /app

# Copy package files first (better caching)
COPY package.json package-lock.json ./
RUN npm ci --only=production

COPY . .
RUN npm run build

# Stage 2: Production
FROM node:20-alpine AS production

# Security: non-root user
RUN addgroup -g 1001 -S appgroup && \
    adduser -S appuser -u 1001 -G appgroup

WORKDIR /app

# Copy only production dependencies and built files
COPY --from=builder --chown=appuser:appgroup /app/node_modules ./node_modules
COPY --from=builder --chown=appuser:appgroup /app/dist ./dist
COPY --from=builder --chown=appuser:appgroup /app/package.json ./

USER appuser

EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://localhost:3000/health || exit 1

CMD ["node", "dist/index.js"]
```

### Multi-Stage Build Optimization

```dockerfile
# Development stage
FROM node:20-alpine AS development
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm install
COPY . .
CMD ["npm", "run", "dev"]

# Build stage
FROM node:20-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production stage
FROM node:20-alpine AS production
WORKDIR /app
RUN addgroup -g 1001 -S nodejs && adduser -S nodejs -u 1001
COPY --from=build --chown=nodejs:nodejs /app/dist ./dist
COPY --from=build --chown=nodejs:nodejs /app/node_modules ./node_modules
COPY --from=build --chown=nodejs:nodejs /app/package.json ./
USER nodejs
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

## Docker Compose

```yaml
# docker-compose.yml
version: '3.8'

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
      target: production
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://postgres:password@db:5432/myapp
      - REDIS_URL=redis://redis:6379
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "wget", "--spider", "-q", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
    deploy:
      resources:
        limits:
          cpus: '2'
          memory: 1G
        reservations:
          cpus: '0.5'
          memory: 512M

  db:
    image: postgres:16-alpine
    volumes:
      - postgres_data:/var/lib/postgresql/data
    environment:
      - POSTGRES_DB=myapp
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=password
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5
    deploy:
      resources:
        limits:
          memory: 1G

  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
    deploy:
      resources:
        limits:
          memory: 256M

volumes:
  postgres_data:
  redis_data:
```

## Security Best Practices

```dockerfile
# Security checklist in Dockerfile
# 1. Use specific versions (not latest)
FROM node:20.11.1-alpine3.19

# 2. Run as non-root
RUN addgroup -g 1001 -S appgroup && \
    adduser -S appuser -u 1001 -G appgroup
USER appuser

# 3. Don't store secrets in image
# Use environment variables or secrets management

# 4. Scan for vulnerabilities
# Run: docker scout cves <image>

# 5. Use .dockerignore
# Exclude: node_modules, .git, .env, *.md
```

### .dockerignore

```
node_modules
npm-debug.log
.git
.gitignore
.env
.env.local
.env.production
*.md
docker-compose.yml
Dockerfile
.dockerignore
.vscode
.idea
coverage
.nyc_output
```

## Optimization

### Layer Caching

```dockerfile
# BAD: Copy everything, then install
COPY . .
RUN npm install

# GOOD: Copy package files first, then install, then copy rest
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
```

### Multi-Stage Benefits

```
Development image: Full Node.js + dev dependencies
├── npm install (includes devDependencies)
├── Full source code
└── Development tools

Production image: Minimal runtime only
├── Only production dependencies
├── Built artifacts only
└── No dev tools
```

## Common Mistakes

1. **Using latest tag** — Unpredictable builds
2. **Running as root** — Security risk
3. **No health check** — Can't detect unhealthy containers
4. **No resource limits** — Container can consume all resources
5. **No .dockerignore** — Unnecessary files in image
6. **Large images** — Slow pulls, large attack surface
7. **Secrets in image** — Exposed in layers
8. **No multi-stage builds** — Dev tools in production

## Anti-Patterns

1. **One container, one process** — Not following container philosophy
2. **Storing data in containers** — Use volumes
3. **No restart policy** — Container stays down
4. **No logging** — Can't debug issues
5. **No monitoring** — Blind to container health
6. **No backup strategy** — Data loss risk
7. **No security scanning** — Known vulnerabilities
8. **No version pinning** — Unpredictable behavior

## References

- Docker Documentation
- Dockerfile Best Practices
- Docker Compose Documentation
- Docker Security Best Practices
- Docker Scout
