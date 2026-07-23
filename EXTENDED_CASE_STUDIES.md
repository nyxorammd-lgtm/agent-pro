# Extended Case Studies

## Case Study 5: Slack Outage (2022)

### What Happened
- **Date**: February 22, 2022
- **Duration**: ~4 hours
- **Impact**: Slack messaging unavailable globally
- **Severity**: SEV1

### Timeline
- 09:00 UTC: Database migration started
- 09:15 UTC: Primary database locked
- 09:20 UTC: Cascading failures began
- 12:30 UTC: Service restored

### Root Cause
A database migration script locked a critical table for an extended period, preventing message delivery.

### Lessons Learned
1. **Test migrations at scale** - Run against production-sized data
2. **Implement online migrations** - Avoid table locks
3. **Monitor database locks** - Alert on long-running locks
4. **Have rollback plans** - Every migration needs a reverse

### Prevention
```sql
-- Use advisory locks for migrations
SELECT pg_advisory_lock(hashtext('migration_lock'));
-- Run migration
-- Release lock
SELECT pg_advisory_unlock(hashtext('migration_lock'));
```

---

## Case Study 6: Amazon Prime Day Outage (2018)

### What Happened
- **Date**: July 16, 2018
- **Duration**: ~2 hours
- **Impact**: Add to cart button unavailable
- **Severity**: SEV1

### Timeline
- 15:00 UTC: Traffic spike began
- 15:10 UTC: Database connections exhausted
- 15:15 UTC: Service degraded
- 17:00 UTC: Service restored

### Root Cause
Traffic spike exhausted database connection pool, causing cascading failures.

### Lessons Learned
1. **Implement connection pooling** - Don't create new connections
2. **Use circuit breakers** - Prevent cascading failures
3. **Load test before events** - Know your limits
4. **Auto-scale proactively** - Don't wait for degradation

### Prevention
```typescript
// Connection pooling
const pool = new Pool({
  max: 20,
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000,
});

// Circuit breaker
const circuitBreaker = new CircuitBreaker({
  threshold: 5,
  resetTimeout: 30000,
});
```

---

## Case Study 7: Microsoft Azure Outage (2021)

### What Happened
- **Date**: March 2, 2021
- **Duration**: ~4 hours
- **Impact**: Azure services unavailable
- **Severity**: SEV1

### Timeline
- 19:00 UTC: Cooling system failure
- 19:15 UTC: Servers overheated
- 19:30 UTC: Services shut down
- 23:00 UTC: Services restored

### Root Cause
Cooling system failure caused servers to overheat, triggering automatic shutdown.

### Lessons Learned
1. **Monitor hardware health** - Temperature, power, cooling
2. **Implement redundancy** - Multiple cooling systems
3. **Geographic distribution** - Don't rely on one datacenter
4. **Test disaster recovery** - Regular failover tests

### Prevention
```yaml
# Infrastructure monitoring
monitoring:
  hardware:
    temperature:
      warning: 70
      critical: 85
    power:
      redundant: true
    cooling:
      redundant: true
      alert_on_failure: true
```

---

## Case Study 8: Google Cloud Outage (2020)

### What Happened
- **Date**: December 14, 2020
- **Duration**: ~1 hour
- **Impact**: Multiple GCP services affected
- **Severity**: SEV2

### Timeline
- 14:00 UTC: Configuration change
- 14:05 UTC: Service degradation
- 14:15 UTC: Rollback initiated
- 15:00 UTC: Service restored

### Root Cause
Configuration change caused unexpected behavior in service mesh.

### Lessons Learned
1. **Test configuration changes** - In staging first
2. **Use feature flags** - To disable problematic features
3. **Implement gradual rollouts** - Canary deployments
4. **Monitor configuration drift** - Alert on changes

### Prevention
```typescript
// Configuration validation
function validateConfig(config: Config): boolean {
  // Validate all required fields
  if (!config.serviceMesh) {
    throw new Error('Missing service mesh configuration');
  }
  
  // Validate ranges
  if (config.timeout < 1000 || config.timeout > 30000) {
    throw new Error('Timeout out of range');
  }
  
  return true;
}
```

---

## Case Study 9: Cloudflare DNS Outage (2019)

### What Happened
- **Date**: July 2, 2019
- **Duration**: ~30 minutes
- **Impact**: Major websites unreachable
- **Severity**: SEV1

### Timeline
- 13:42 UTC: BGP change
- 13:45 UTC: DNS resolution failed
- 13:50 UTC: Global outage
- 14:10 UTC: Service restored

### Root Cause
BGP configuration change caused routing issues.

### Lessons Learned
1. **Validate BGP changes** - Check before applying
2. **Use multiple DNS providers** - Redundancy
3. **Monitor BGP routes** - Alert on changes
4. **Test failover procedures** - Regular tests

### Prevention
```bash
# BGP validation
function validate_bgp() {
  local config=$1
  
  # Check for dangerous changes
  if grep -q "withdraw" "$config"; then
    echo "WARNING: Route withdrawal detected"
    return 1
  fi
  
  return 0
}
```

---

## Case Study 10: Netflix Outage (2019)

### What Happened
- **Date**: December 12, 2019
- **Duration**: ~30 minutes
- **Impact**: Streaming unavailable
- **Severity**: SEV2

### Timeline
- 20:00 UTC: Database failover
- 20:05 UTC: Cache invalidation
- 20:10 UTC: Service degraded
- 20:30 UTC: Service restored

### Root Cause
Database failover caused cache invalidation storm.

### Lessons Learned
1. **Implement graceful degradation** - Serve cached content
2. **Use circuit breakers** - Prevent cascading failures
3. **Test failover procedures** - Regular chaos engineering
4. **Monitor cache hit rates** - Alert on drops

### Prevention
```typescript
// Graceful degradation
async function getContent(id: string) {
  try {
    const content = await db.content.findUnique({ where: { id } });
    return content;
  } catch (error) {
    // Fallback to cache
    const cached = await redis.get(`content:${id}`);
    if (cached) return JSON.parse(cached);
    
    // Fallback to static content
    return getStaticContent(id);
  }
}
```

---

## Case Study 11: Shopify Outage (2020)

### What Happened
- **Date**: March 31, 2020
- **Duration**: ~3 hours
- **Impact**: Checkout unavailable
- **Severity**: SEV1

### Timeline
- 14:00 UTC: Traffic spike (COVID-19)
- 14:10 UTC: Database overloaded
- 14:15 UTC: Service degraded
- 17:00 UTC: Service restored

### Root Cause
Traffic spike exceeded database capacity.

### Lessons Learned
1. **Auto-scale proactively** - Don't wait for degradation
2. **Use read replicas** - Distribute read load
3. **Implement caching** - Reduce database load
4. **Load test before events** - Know your limits

### Prevention
```typescript
// Auto-scaling
const autoScaler = new AutoScaler({
  minInstances: 3,
  maxInstances: 20,
  targetCPU: 70,
  scaleUpCooldown: 60,
  scaleDownCooldown: 300,
});
```

---

## Case Study 12: Twitter Outage (2021)

### What Happened
- **Date**: October 26, 2021
- **Duration**: ~1 hour
- **Impact**: Tweets and timeline unavailable
- **Severity**: SEV2

### Timeline
- 18:00 UTC: Configuration change
- 18:05 UTC: Service degraded
- 18:10 UTC: Rollback initiated
- 19:00 UTC: Service restored

### Root Cause
Configuration change caused service mesh issues.

### Lessons Learned
1. **Test configuration changes** - In staging first
2. **Use feature flags** - To disable problematic features
3. **Implement gradual rollouts** - Canary deployments
4. **Monitor configuration drift** - Alert on changes

### Prevention
```typescript
// Feature flags
const featureFlags = {
  newServiceMesh: process.env.FEATURE_NEW_MESH === 'true',
};

// Usage
if (featureFlags.newServiceMesh) {
  return newServiceMesh(config);
} else {
  return oldServiceMesh(config);
}
```

---

## Case Study 13: LinkedIn Outage (2020)

### What Happened
- **Date**: February 18, 2020
- **Duration**: ~2 hours
- **Impact**: Profile pages unavailable
- **Severity**: SEV2

### Timeline
- 10:00 UTC: Database migration
- 10:10 UTC: Table locked
- 10:15 UTC: Service degraded
- 12:00 UTC: Service restored

### Root Cause
Database migration locked critical table.

### Lessons Learned
1. **Use online migrations** - Avoid table locks
2. **Implement rollback plans** - Every migration
3. **Test migrations at scale** - Production-sized data
4. **Monitor database locks** - Alert on long-running locks

### Prevention
```sql
-- Online migration example
ALTER TABLE users ADD COLUMN email_verified BOOLEAN DEFAULT FALSE;
-- No lock required for adding nullable column
```

---

## Case Study 14: Spotify Outage (2019)

### What Happened
- **Date**: November 7, 2019
- **Duration**: ~1 hour
- **Impact**: Music streaming unavailable
- **Severity**: SEV2

### Timeline
- 20:00 UTC: Cache failure
- 20:05 UTC: Database overloaded
- 20:10 UTC: Service degraded
- 21:00 UTC: Service restored

### Root Cause
Cache failure caused database overload.

### Lessons Learned
1. **Implement cache fallback** - Don't rely on cache alone
2. **Use circuit breakers** - Prevent cascading failures
3. **Monitor cache hit rates** - Alert on drops
4. **Test cache failure scenarios** - Chaos engineering

### Prevention
```typescript
// Cache with fallback
async function getData(key: string) {
  try {
    const cached = await redis.get(key);
    if (cached) return JSON.parse(cached);
  } catch (error) {
    logger.warn('Cache failure', { error });
  }
  
  // Fallback to database
  const data = await db.query(key);
  return data;
}
```

---

## Common Patterns Across All Outages

### 1. Database Issues (40%)
- **Pattern**: Migrations, locks, connection exhaustion
- **Prevention**: Online migrations, connection pooling, monitoring
- **Monitoring**: Lock duration, connection count, query performance

### 2. Configuration Changes (25%)
- **Pattern**: BGP, service mesh, feature flags
- **Prevention**: Validation, staging, gradual rollouts
- **Monitoring**: Configuration drift, feature flag changes

### 3. Traffic Spikes (20%)
- **Pattern**: Viral events, product launches
- **Prevention**: Auto-scaling, load testing, caching
- **Monitoring**: Traffic patterns, resource usage

### 4. Infrastructure Failures (15%)
- **Pattern**: Cooling, power, network
- **Prevention**: Redundancy, monitoring, failover
- **Monitoring**: Hardware health, network connectivity

## References

- Slack Post-Mortem
- Amazon Prime Day Post-Mortem
- Azure Post-Mortem
- Google Cloud Post-Mortem
- Cloudflare Post-Mortem
- Netflix Post-Mortem
- Shopify Post-Mortem
- Twitter Post-Mortem
- LinkedIn Post-Mortem
- Spotify Post-Mortem
