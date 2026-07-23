# DEPLOYMENT

## Deployment Strategies Guide

---

## Purpose

Define deployment strategies, blue-green deployments, canary releases, rollback procedures, and deployment automation. Deployment is the bridge between code and users.

## Scope

All deployment practices.

## Core Principles

1. **Automate everything** — Manual deploys are error-prone
2. **Deploy frequently** — Small, incremental changes
3. **Make it reversible** — Every deploy should be rollable back
4. **Test in production** — Use feature flags and canary releases
5. **Monitor continuously** — Watch for issues after deploy

## Deployment Strategies

### Blue-Green Deployment

```
Blue Environment (Current)
├── Serving production traffic
├── Stable version
└── Active monitoring

Green Environment (New)
├── Deploy new version
├── Run tests
├── Switch traffic
└── Monitor

Rollback:
├── Switch traffic back to Blue
└── Green becomes new Blue
```

### Canary Deployment

```
100% Traffic
├── 95% → Current version
└── 5% → New version (canary)

Monitor:
├── Error rates
├── Performance
├── User feedback

Progress:
├── 5% → 10% → 25% → 50% → 100%
└── Rollback if issues detected
```

### Rolling Deployment

```
Infrastructure:
├── Server 1: Old → New
├── Server 2: Old → New
├── Server 3: Old → New
└── Server 4: Old → New

Process:
├── Update one server at a time
├── Verify each update
└── Continue until all updated
```

### Feature Flags

```typescript
// Feature flag system
interface FeatureFlags {
  newCheckout: boolean;
  darkMode: boolean;
  betaFeatures: boolean;
}

const featureFlags: FeatureFlags = {
  newCheckout: process.env.FEATURE_NEW_CHECKOUT === 'true',
  darkMode: process.env.FEATURE_DARK_MODE === 'true',
  betaFeatures: process.env.FEATURE_BETA === 'true',
};

// Usage
function Checkout() {
  if (featureFlags.newCheckout) {
    return <NewCheckout />;
  }
  return <OldCheckout />;
}
```

## CI/CD Pipeline

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: npm ci
      - run: npm test
      - run: npm run build

  deploy-staging:
    needs: test
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - uses: actions/checkout@v4
      - run: docker build -t myapp:staging .
      - run: docker push myapp:staging
      - run: kubectl set image deployment/myapp myapp=myapp:staging

  deploy-production:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      - run: docker build -t myapp:production .
      - run: docker push myapp:production
      - run: kubectl set image deployment/myapp myapp=myapp:production
```

## Rollback Procedures

### Application Rollback

```bash
# Docker Compose rollback
docker-compose down
docker-compose up -d myapp:previous-version

# Kubernetes rollback
kubectl rollout undo deployment/myapp
kubectl rollout status deployment/myapp

# Database rollback
npx prisma migrate dev --name rollback
```

### Rollback Checklist

```
□ Identify issue
□ Communicate rollback
□ Execute rollback
□ Verify rollback
□ Monitor for issues
□ Investigate root cause
□ Create fix
□ Re-deploy when ready
```

## Deployment Checklist

### Pre-Deployment

```
□ All tests passing
□ Build successful
□ Code reviewed
□ Security scanned
□ Documentation updated
□ Database migrations ready
□ Environment variables set
□ Rollback plan documented
```

### During Deployment

```
□ Deploy to staging first
□ Run smoke tests
□ Monitor error rates
□ Check performance
□ Verify critical paths
□ Deploy to production
□ Monitor closely
```

### Post-Deployment

```
□ Verify deployment
□ Run smoke tests
□ Monitor error rates
□ Check performance
□ Verify critical paths
□ Communicate success
□ Update documentation
□ Clean up resources
```

## Common Mistakes

1. **Manual deployments** — Error-prone
2. **No rollback plan** — Can't recover from bad deploys
3. **Big bang deploys** — High risk
4. **No smoke tests** — Issues discovered by users
5. **No monitoring** — Can't detect issues
6. **No communication** — Stakeholders uninformed
7. **No documentation** — Knowledge lost
8. **No testing** — Untested deployments

## Anti-Patterns

1. **Deploy on Friday** — Weekend fire drills
2. **Deploy without tests** — Broken code in production
3. **Deploy without rollback** — Can't recover
4. **Deploy without monitoring** — Blind to issues
5. **Deploy without communication** — Surprised stakeholders
6. **Deploy without documentation** — Knowledge lost
7. **Deploy without review** — Missing issues
8. **Deploy without approval** — Unauthorized changes

## References

- Continuous Delivery by Jez Humble
- The Phoenix Project
- Accelerate by Nicole Forsgren
- Site Reliability Engineering by Google
