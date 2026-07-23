# DEVOPS

## DevOps and SRE Guide

---

## Purpose

Define DevOps practices, CI/CD pipelines, monitoring, alerting, incident management, and SRE practices. DevOps is the bridge between development and operations.

## Scope

All DevOps and operational practices.

## Core Principles

1. **Automate everything** — If it can be automated, it should be
2. **Infrastructure as Code** — Version control your infrastructure
3. **Continuous improvement** — Always iterating
4. **Measure everything** — You can't improve what you don't measure
5. **Blameless culture** — Focus on systems, not individuals

## CI/CD Pipeline

### GitHub Actions

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run lint
      - run: npm run type-check
      - run: npm test
      - run: npm run build

  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: docker build -t myapp .
      - run: docker push myapp:latest
```

### Pipeline Stages

```
1. Source
   ├── Pull request created
   ├── Code pushed
   └── Manual trigger

2. Build
   ├── Install dependencies
   ├── Compile TypeScript
   ├── Build Docker image
   └── Run linters

3. Test
   ├── Unit tests
   ├── Integration tests
   ├── E2E tests
   └── Security scans

4. Deploy
   ├── Deploy to staging
   ├── Run smoke tests
   ├── Deploy to production
   └── Post-deploy verification

5. Monitor
   ├── Check error rates
   ├── Monitor performance
   ├── Alert on anomalies
   └── Collect feedback
```

## Monitoring

### Prometheus + Grafana

```yaml
# prometheus.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'myapp'
    static_configs:
      - targets: ['localhost:3000']
    metrics_path: '/metrics'
```

```typescript
// Application metrics
import { Counter, Histogram, Gauge } from 'prom-client';

const httpRequestDuration = new Histogram({
  name: 'http_request_duration_seconds',
  help: 'Duration of HTTP requests',
  labelNames: ['method', 'route', 'status'],
  buckets: [0.01, 0.05, 0.1, 0.5, 1, 5],
});

const activeConnections = new Gauge({
  name: 'active_connections',
  help: 'Number of active connections',
});

const httpRequestsTotal = new Counter({
  name: 'http_requests_total',
  help: 'Total HTTP requests',
  labelNames: ['method', 'route', 'status'],
});

// Middleware
app.use((req, res, next) => {
  const end = httpRequestDuration.startTimer();
  res.on('finish', () => {
    end({ method: req.method, route: req.route?.path || 'unknown', status: res.statusCode });
    httpRequestsTotal.inc({ method: req.method, route: req.route?.path || 'unknown', status: res.statusCode });
  });
  next();
});

// Health endpoint
app.get('/metrics', async (req, res) => {
  res.set('Content-Type', promClient.register.contentType);
  res.end(await promClient.register.metrics());
});
```

### Logging

```typescript
// Structured logging with pino
import pino from 'pino';

const logger = pino({
  level: process.env.LOG_LEVEL || 'info',
  formatters: {
    level: (label) => ({ level: label }),
  },
  serializers: {
    err: pino.stdSerializers.err,
    req: pino.stdSerializers.req,
    res: pino.stdSerializers.res,
  },
});

// Request logging
app.use((req, res, next) => {
  const start = Date.now();
  res.on('finish', () => {
    logger.info({
      method: req.method,
      url: req.url,
      statusCode: res.statusCode,
      duration: Date.now() - start,
      requestId: req.headers['x-request-id'],
    });
  });
  next();
});
```

### Alerting

```yaml
# alertmanager.yml
global:
  slack_api_url: '${SLACK_WEBHOOK_URL}'

route:
  group_by: ['alertname']
  group_wait: 10s
  group_interval: 10s
  repeat_interval: 1h
  receiver: 'slack'

receivers:
  - name: 'slack'
    slack_configs:
      - channel: '#alerts'
        title: '{{ .GroupLabels.alertname }}'
        text: '{{ .CommonAnnotations.description }}'

# Alert rules
groups:
  - name: myapp
    rules:
      - alert: HighErrorRate
        expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          description: High error rate detected

      - alert: HighLatency
        expr: histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m])) > 1
        for: 5m
        labels:
          severity: warning
        annotations:
          description: High latency detected
```

## Incident Management

### Severity Levels

```
SEV1 (Critical)
├── Complete service outage
├── Data loss or breach
├── Security incident
└── Response: Immediate, all hands

SEV2 (Major)
├── Major feature broken
├── Significant performance degradation
├── Partial outage
└── Response: Within 15 minutes

SEV3 (Minor)
├── Minor feature broken
├── Small performance issue
├── Non-critical bug
└── Response: Within 1 hour

SEV4 (Low)
├── Cosmetic issues
├── Minor inconveniences
└── Response: Next business day
```

### Incident Response Process

```
1. Detect
   ├── Monitoring alerts
   ├── User reports
   └── Automated detection

2. Triage
   ├── Assess severity
   ├── Identify impact
   ├── Assign incident commander
   └── Open incident channel

3. Mitigate
   ├── Stop the bleeding
   ├── Rollback if needed
   ├── Scale resources
   └── Communicate status

4. Resolve
   ├── Fix root cause
   ├── Verify fix
   ├── Monitor for recurrence
   └── Close incident

5. Review
   ├── Post-mortem meeting
   ├── Document timeline
   ├── Identify root causes
   ├── Create action items
   └── Share learnings
```

### Post-Mortem Template

```markdown
# Incident Post-Mortem: [Title]

## Summary
- **Date**: YYYY-MM-DD
- **Duration**: X hours Y minutes
- **Severity**: SEV1/2/3/4
- **Impact**: Description of user impact

## Timeline
- HH:MM - Incident detected
- HH:MM - Incident commander assigned
- HH:MM - Root cause identified
- HH:MM - Fix deployed
- HH:MM - Incident resolved

## Root Cause
Description of what caused the incident.

## What Went Well
- List of things that went well during response

## What Went Wrong
- List of things that didn't go well

## Action Items
- [ ] Action item 1 (Owner, Due date)
- [ ] Action item 2 (Owner, Due date)

## Lessons Learned
Key takeaways from this incident.
```

## Common Mistakes

1. **No CI/CD** — Manual deployments are error-prone
2. **No monitoring** — Blind to issues
3. **No alerting** — Issues not detected
4. **No runbooks** — Unclear how to respond
5. **No post-mortems** — Learning doesn't happen
6. **No rollback plan** — Can't recover from bad deploys
7. **No health checks** — Can't detect unhealthy services
8. **No logging** — Can't debug issues

## References

- The Site Reliability Workbook
- Google SRE Book
- The Phoenix Project
- Accelerate by Nicole Forsgren
- GitHub Actions Documentation
- Prometheus Documentation
