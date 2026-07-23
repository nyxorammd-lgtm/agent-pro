# Performance Benchmarks

## Web Application Benchmarks

### Core Web Vitals Targets

| Metric | Good | Needs Improvement | Poor |
|--------|------|-------------------|------|
| LCP (Largest Contentful Paint) | < 2.5s | 2.5s - 4.0s | > 4.0s |
| INP (Interaction to Next Paint) | < 200ms | 200ms - 500ms | > 500ms |
| CLS (Cumulative Layout Shift) | < 0.1 | 0.1 - 0.25 | > 0.25 |

### API Response Time Targets

| Endpoint Type | Target | Acceptable | Unacceptable |
|---------------|--------|------------|--------------|
| Health Check | < 50ms | < 100ms | > 100ms |
| Simple Read | < 100ms | < 200ms | > 200ms |
| Complex Query | < 200ms | < 500ms | > 500ms |
| Write Operation | < 150ms | < 300ms | > 300ms |
| Search | < 300ms | < 1s | > 1s |

### Database Performance Targets

| Metric | Target | Acceptable | Unacceptable |
|--------|--------|------------|--------------|
| Query Time (Simple) | < 10ms | < 50ms | > 50ms |
| Query Time (Complex) | < 50ms | < 200ms | > 200ms |
| Connection Time | < 100ms | < 500ms | > 500ms |
| Transaction Time | < 100ms | < 300ms | > 300ms |

### Frontend Performance Targets

| Metric | Target | Acceptable | Unacceptable |
|--------|--------|------------|--------------|
| First Contentful Paint | < 1.0s | < 1.8s | > 1.8s |
| Largest Contentful Paint | < 2.5s | < 4.0s | > 4.0s |
| Time to Interactive | < 3.0s | < 5.0s | > 5.0s |
| Total Blocking Time | < 200ms | < 600ms | > 600ms |
| Cumulative Layout Shift | < 0.1 | < 0.25 | > 0.25 |
| Speed Index | < 2.0s | < 3.5s | > 3.5s |

### Bundle Size Targets

| Bundle Type | Target | Acceptable | Unacceptable |
|-------------|--------|------------|--------------|
| Initial JS | < 100KB | < 200KB | > 200KB |
| Total JS | < 300KB | < 500KB | > 500KB |
| CSS | < 50KB | < 100KB | > 100KB |
| Images (per page) | < 500KB | < 1MB | > 1MB |

## Infrastructure Benchmarks

### Server Performance

| Metric | Target | Acceptable | Unacceptable |
|--------|--------|------------|--------------|
| CPU Usage | < 70% | < 85% | > 85% |
| Memory Usage | < 70% | < 85% | > 85% |
| Disk Usage | < 70% | < 85% | > 85% |
| Network I/O | < 70% | < 85% | > 85% |

### Database Performance

| Metric | Target | Acceptable | Unacceptable |
|--------|--------|------------|--------------|
| Connection Count | < 80% | < 90% | > 90% |
| Query Cache Hit | > 95% | > 85% | < 85% |
| Replication Lag | < 100ms | < 1s | > 1s |
| Deadlocks | 0 | < 5/hour | > 5/hour |

### Cache Performance

| Metric | Target | Acceptable | Unacceptable |
|--------|--------|------------|--------------|
| Hit Rate | > 90% | > 75% | < 75% |
| Response Time | < 1ms | < 5ms | > 5ms |
| Memory Usage | < 70% | < 85% | > 85% |
| Eviction Rate | < 1% | < 5% | > 5% |

## Load Testing Results

### Expected Throughput

| Scenario | Users | Requests/sec | Response Time |
|----------|-------|--------------|---------------|
| Light Load | 100 | 100 | < 100ms |
| Normal Load | 500 | 500 | < 200ms |
| Heavy Load | 1000 | 1000 | < 500ms |
| Stress Test | 2000 | 1500 | < 1s |

### Scalability Targets

| Metric | Vertical | Horizontal |
|--------|----------|------------|
| Max Users | 1000 | 10,000+ |
| Max Requests | 1000/s | 10,000/s |
| Max Data | 1TB | 100TB+ |

## Monitoring Setup

### Prometheus Metrics

```typescript
// Key metrics to monitor
const metrics = {
  // Request metrics
  http_requests_total: Counter,
  http_request_duration_seconds: Histogram,
  http_request_size_bytes: Histogram,
  http_response_size_bytes: Histogram,
  
  // Application metrics
  active_connections: Gauge,
  queued_requests: Gauge,
  error_rate: Counter,
  
  // Database metrics
  db_query_duration_seconds: Histogram,
  db_connections_active: Gauge,
  db_connections_idle: Gauge,
  
  // Cache metrics
  cache_hits_total: Counter,
  cache_misses_total: Counter,
  cache_size: Gauge,
};
```

### Alert Thresholds

```yaml
# Alert rules
groups:
  - name: performance
    rules:
      - alert: HighResponseTime
        expr: histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m])) > 1
        for: 5m
        labels:
          severity: warning
        
      - alert: HighErrorRate
        expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.05
        for: 5m
        labels:
          severity: critical
        
      - alert: HighCPU
        expr: cpu_usage > 0.85
        for: 5m
        labels:
          severity: warning
        
      - alert: HighMemory
        expr: memory_usage > 0.85
        for: 5m
        labels:
          severity: warning
```

## References

- Web.dev Performance
- Core Web Vitals
- Lighthouse Documentation
- k6 Load Testing
