# Cloud Skills

## Cloud Infrastructure Skills Collection

---

## Purpose

Provide specialized skills for cloud infrastructure including Cloudflare, deployment, and cloud services.

## Skills

### Cloudflare Skill

```
Purpose: Leverage Cloudflare services effectively
Thinking Model: Edge-first, security by default
Workflow: 1. Identify needs 2. Configure services 3. Optimize 4. Monitor
Rules: Enable all security features, use edge computing, optimize caching
Checklist: CDN, Workers, Pages, R2, D1, Zero Trust, security
Decision Tree: Based on application needs and traffic patterns
Anti-Patterns: Not enabling security features, no caching, no monitoring
References: Cloudflare Documentation, Workers Docs, Pages Docs
```

### Container Orchestration Skill

```
Purpose: Manage containers effectively
Thinking Model: Containers are immutable, infrastructure is code
Workflow: 1. Containerize 2. Orchestrate 3. Scale 4. Monitor
Rules: Use multi-stage builds, non-root users, health checks
Checklist: Dockerfile, Docker Compose, Kubernetes, monitoring
Decision Task: Based on scale and complexity needs
Anti-Patterns: Large images, running as root, no health checks
References: Docker Documentation, Kubernetes Documentation
```

### CI/CD Cloud Skill

```
Purpose: Deploy to cloud environments
Thinking Model: Automate deployments, verify after deploy
Workflow: 1. Build 2. Test 3. Deploy 4. Verify 5. Monitor
Rules: Automated testing, staged deployments, rollback capability
Checklist: Build, test, deploy, verify, monitor, rollback
Decision Tree: Based on deployment frequency and risk tolerance
Anti-Patterns: Manual deployments, no testing, no rollback
References: GitHub Actions, Vercel, Cloudflare Pages
```

### Cloud Security Skill

```
Purpose: Secure cloud infrastructure
Thinking Model: Security is shared responsibility
Workflow: 1. Assess risks 2. Implement controls 3. Monitor 4. Respond
Rules: IAM, encryption, monitoring, incident response
Checklist: IAM, encryption, monitoring, logging, incident response
Decision Tree: Based on data sensitivity and compliance requirements
Anti-Patterns: Over-privileged IAM, no encryption, no monitoring
References: Cloud Security Best Practices, CIS Benchmarks
```

## Common Cloud Patterns

### Environment Variables

```typescript
// Secure environment variable handling
const config = {
  database: {
    url: process.env.DATABASE_URL,
  },
  redis: {
    url: process.env.REDIS_URL,
  },
  auth: {
    secret: process.env.JWT_SECRET,
  },
};

// Validate required variables
const required = ['DATABASE_URL', 'REDIS_URL', 'JWT_SECRET'];
for (const key of required) {
  if (!process.env[key]) {
    throw new Error(`Missing required environment variable: ${key}`);
  }
}
```

### Health Checks

```typescript
// Health check endpoint
app.get('/health', async (req, res) => {
  const checks = {
    status: 'ok',
    timestamp: new Date().toISOString(),
    uptime: process.uptime(),
    database: await checkDatabase(),
    cache: await checkCache(),
  };

  const healthy = Object.values(checks).every(
    check => check === 'ok' || check?.status === 'ok'
  );

  res.status(healthy ? 200 : 503).json(checks);
});
```

### Graceful Shutdown

```typescript
// Graceful shutdown
const signals = ['SIGTERM', 'SIGINT'];
for (const signal of signals) {
  process.on(signal, async () => {
    console.log(`Received ${signal}, shutting down gracefully`);
    await server.close();
    await db.$disconnect();
    process.exit(0);
  });
}
```

## References

- Cloudflare Documentation
- Docker Documentation
- Kubernetes Documentation
- Vercel Documentation
