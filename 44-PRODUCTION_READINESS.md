# PRODUCTION_READINESS

## Production Readiness Guide

---

## Purpose

Define production readiness standards including scaling, monitoring, alerting, disaster recovery, and SLA/SLO/SLI. Production readiness is the difference between a demo and a product.

## Scope

All production readiness practices.

## Core Principles

1. **Design for failure** — Assume things will break
2. **Monitor everything** — You can't fix what you can't see
3. **Automate recovery** — Reduce human intervention
4. **Test regularly** — Verify readiness continuously
5. **Document everything** — Know how to respond

## SLA/SLO/SLI

### Definitions

```
SLI (Service Level Indicator)
├── Metric that measures service quality
├── Examples: availability, latency, error rate
└── Measured continuously

SLO (Service Level Objective)
├── Target value for SLI
├── Internal commitment
└── Examples: 99.9% availability, <200ms latency

SLA (Service Level Agreement)
├── External commitment to customers
├── Often includes penalties
└── Must be achievable
```

### Example SLOs

```yaml
availability:
  target: 99.9%
  error_budget: 43.8 minutes/month

latency:
  target: 99% of requests < 200ms
  measurement: p99

error_rate:
  target: < 0.1%
  measurement: 5-minute window
```

## Monitoring

### Metrics to Monitor

```
Infrastructure:
├── CPU usage
├── Memory usage
├── Disk usage
├── Network traffic
└── Container health

Application:
├── Request rate
├── Error rate
├── Response time (p50, p95, p99)
├── Throughput
└── Queue depth

Business:
├── Active users
├── Conversion rate
├── Revenue
└── User satisfaction

Database:
├── Connection count
├── Query performance
├── Replication lag
├── Cache hit rate
└── Lock wait time
```

### Monitoring Stack

```
Metrics: Prometheus
├── Collects time-series data
├── PromQL for queries
└── AlertManager for alerts

Logs: ELK Stack or Loki
├── Centralized logging
├── Structured logs
└── Full-text search

Traces: Jaeger or Tempo
├── Distributed tracing
├── Request flow
└── Performance analysis

Dashboards: Grafana
├── Visualize metrics
├── Create alerts
└── Share with team
```

### Alerting

```yaml
# Alert rules
groups:
  - name: availability
    rules:
      - alert: HighErrorRate
        expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: High error rate detected

      - alert: HighLatency
        expr: histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m])) > 1
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: High latency detected

      - alert: ServiceDown
        expr: up{job="myapp"} == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: Service is down
```

## Scaling

### Horizontal Scaling

```
Stateless Services:
├── No session state in memory
├── No local file storage
├── External cache/session store
└── Load balancer distributes traffic

Auto-scaling:
├── CPU-based scaling
├── Memory-based scaling
├── Request-based scaling
└── Custom metrics
```

### Database Scaling

```
Read Replicas:
├── Distribute read queries
├── Reduce load on primary
└── Handle read-heavy workloads

Connection Pooling:
├── Reuse database connections
├── Limit concurrent connections
└── Prevent connection exhaustion

Sharding:
├── Split data across databases
├── Horizontal scaling
└── Complex to implement
```

## Disaster Recovery

### Backup Strategy

```
3-2-1 Rule:
├── 3 copies of data
├── 2 different storage types
└── 1 offsite backup

Backup Types:
├── Full backup: Complete database
├── Incremental: Only changes since last backup
└── Differential: Changes since last full backup

Recovery Objectives:
├── RPO (Recovery Point Objective): Max data loss
├── RTO (Recovery Time Objective): Max downtime
└── Define based on business requirements
```

### Recovery Procedures

```bash
# Database recovery
pg_restore -d mydb backup.sql

# Application recovery
docker-compose down
docker-compose up -d

# Full recovery
# 1. Restore database
# 2. Deploy application
# 3. Verify data integrity
# 4. Test critical paths
# 5. Monitor for issues
```

## Health Checks

```typescript
// Health check endpoint
app.get('/health', async (req, res) => {
  const checks = {
    status: 'ok',
    timestamp: new Date().toISOString(),
    uptime: process.uptime(),
    database: await checkDatabase(),
    cache: await checkCache(),
    external: await checkExternalServices(),
  };

  const healthy = Object.values(checks).every(
    check => check === 'ok' || check?.status === 'ok'
  );

  res.status(healthy ? 200 : 503).json(checks);
});

// Readiness check
app.get('/ready', async (req, res) => {
  const ready = await checkDatabase() && await checkCache();
  res.status(ready ? 200 : 503).json({ ready });
});
```

## Common Mistakes

1. **No monitoring** — Blind to issues
2. **No alerting** — Issues not detected
3. **No health checks** — Can't detect unhealthy services
4. **No auto-scaling** — Manual scaling is slow
5. **No disaster recovery** — Unprepared for failures
6. **No load testing** — Unprepared for traffic
7. **No runbooks** — Unclear how to respond
8. **No post-mortems** — Learning doesn't happen

## Anti-Patterns

1. **Alert fatigue** — Too many alerts, ignored
2. **No error budgets** — No accountability
3. **Monitoring without action** — Data collected but not used
4. **No capacity planning** — Unprepared for growth
5. **No disaster testing** — Untested recovery procedures
6. **No communication** — Stakeholders uninformed
7. **No documentation** — Knowledge lost
8. **No improvement** — Same issues repeated

## References

- Site Reliability Engineering by Google
- The Site Reliability Workbook
- Observability Engineering
- Database Reliability Engineering
