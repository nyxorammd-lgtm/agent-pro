# Real-World Case Studies

## Case Study 1: GitHub Outage (2018)

### What Happened
- **Date**: February 28, 2018
- **Duration**: ~24 hours
- **Impact**: GitHub.com was unavailable for most users
- **Severity**: SEV1

### Timeline
- 17:21 UTC: Database migration started
- 17:26 UTC: Primary database became unresponsive
- 17:30 UTC: Failover to replica initiated
- 17:38 UTC: Replica also became unresponsive
- 18:00 UTC: All replication stopped
- 23:00 UTC: Primary database restored
- 02:24 UTC (+1): Full service restored

### Root Cause
A database migration script locked a critical table for an extended period. The lock prevented all database operations, causing cascading failures across all services.

### What Went Well
- Incident response team was mobilized quickly
- Communication was timely and transparent
- Post-mortem was thorough and blameless

### What Went Wrong
- Migration was not tested at scale
- No rollback plan was prepared
- No monitoring for table locks
- Failover mechanism was not tested

### Lessons Learned
1. **Test migrations at scale** - Run against production-sized data
2. **Always have a rollback plan** - Every migration needs a reverse
3. **Monitor database locks** - Alert on long-running locks
4. **Test failover regularly** - Chaos engineering for databases

### Prevention
```sql
-- Add lock monitoring
SELECT 
  relation::regclass,
  mode,
  granted,
  pid,
  now() - query_start AS duration
FROM pg_locks
JOIN pg_stat_activity USING (pid)
WHERE NOT granted;
```

---

## Case Study 2: Cloudflare Outage (2019)

### What Happened
- **Date**: July 2, 2019
- **Duration**: ~30 minutes
- **Impact**: Major websites and services were unavailable
- **Severity**: SEV1

### Timeline
- 13:42 UTC: Network configuration change deployed
- 13:46 UTC: Memory exhaustion on edge servers
- 13:50 UTC: Global outage began
- 14:00 UTC: Rollback initiated
- 14:10 UTC: Service restored

### Root Cause
A configuration change caused a memory leak that exhausted edge server memory within minutes. The leak was triggered by a specific combination of features.

### What Went Well
- Rollback was executed quickly
- Communication was timely
- Post-mortem was thorough

### What Went Wrong
- Configuration change was not tested for memory impact
- No memory monitoring on edge servers
- No automatic rollback on memory exhaustion

### Lessons Learned
1. **Test configuration changes** - Including memory impact
2. **Monitor memory usage** - Alert on memory exhaustion
3. **Implement automatic rollback** - On critical metrics
4. **Use feature flags** - To disable problematic features

### Prevention
```typescript
// Memory monitoring
const memoryUsage = process.memoryUsage();
if (memoryUsage.heapUsed > memoryUsage.heapTotal * 0.8) {
  logger.warn('High memory usage', { memoryUsage });
  alerting.notify('High memory usage on edge server');
}
```

---

## Case Study 3: Amazon S3 Outage (2017)

### What Happened
- **Date**: February 28, 2017
- **Duration**: ~4 hours
- **Impact**: Major services affected (Slack, Trello, Quora)
- **Severity**: SEV1

### Timeline
- 09:37 UTC: Debugging command executed
- 09:37 UTC: S3 subsystem began failing
- 09:37 UTC: Cascading failures began
- 12:30 UTC: Recovery initiated
- 13:20 UTC: Service restored

### Root Cause
A debugging command was executed with incorrect parameters, removing more servers than intended from the S3 subsystem.

### What Went Well
- Recovery was executed successfully
- Communication was timely
- Post-mortem was thorough

### What Went Wrong
- No safeguards on dangerous commands
- No validation of command parameters
- No automatic recovery mechanism
- Single point of failure in S3 subsystem

### Lessons Learned
1. **Implement safeguards** - Validate commands before execution
2. **Use idempotent operations** - Safe to retry
3. **Implement circuit breakers** - Prevent cascading failures
4. **Test recovery procedures** - Regular chaos engineering

### Prevention
```typescript
// Command validation
function validateCommand(command: string, params: any): boolean {
  // Validate parameters
  if (params.count > MAX_SAFE_COUNT) {
    throw new Error('Count exceeds safe limit');
  }
  
  // Require confirmation for dangerous operations
  if (command === 'remove-servers' && params.count > 10) {
    return confirm(`Remove ${params.count} servers?`);
  }
  
  return true;
}
```

---

## Case Study 4: Facebook Outage (2021)

### What Happened
- **Date**: October 4, 2021
- **Duration**: ~6 hours
- **Impact**: Facebook, Instagram, WhatsApp, Messenger unavailable
- **Severity**: SEV1

### Timeline
- 15:42 UTC: BGP configuration change
- 15:42 UTC: DNS propagation began
- 15:50 UTC: Global outage confirmed
- 21:00 UTC: Service restored

### Root Cause
A BGP configuration change removed Facebook's network from the internet. The change was intended for capacity planning but had unintended consequences.

### What Went Well
- Recovery was executed successfully
- Communication was timely (via Twitter)
- Post-mortem was thorough

### What Went Wrong
- BGP configuration was not tested
- No validation of BGP changes
- No automatic rollback on BGP failures
- Single point of failure in network configuration

### Lessons Learned
1. **Test BGP changes** - Use staging environments
2. **Validate configuration** - Check before applying
3. **Implement safeguards** - Prevent dangerous changes
4. **Have backup communication** - Not reliant on own infrastructure

### Prevention
```bash
# BGP configuration validation
function validate_bgp_config() {
  local config=$1
  
  # Check for common errors
  if grep -q "remove-all-routes" "$config"; then
    echo "ERROR: Dangerous route removal detected"
    return 1
  fi
  
  # Validate AS numbers
  if ! grep -q "AS[0-9]" "$config"; then
    echo "ERROR: Missing AS number"
    return 1
  fi
  
  return 0
}
```

---

## Common Patterns Across Outages

### 1. Configuration Changes
- **Pattern**: Configuration changes cause outages
- **Prevention**: Test changes, validate before applying
- **Monitoring**: Monitor configuration drift

### 2. Database Issues
- **Pattern**: Database migrations cause outages
- **Prevention**: Test at scale, have rollback plans
- **Monitoring**: Monitor locks, connections, performance

### 3. Network Issues
- **Pattern**: Network changes cause outages
- **Prevention**: Validate changes, use circuit breakers
- **Monitoring**: Monitor BGP, DNS, connectivity

### 4. Cascading Failures
- **Pattern**: One failure causes many
- **Prevention**: Circuit breakers, bulkheads
- **Monitoring**: Monitor dependencies, health checks

---

## References

- GitHub Post-Mortem
- Cloudflare Post-Mortem
- Amazon S3 Post-Mortem
- Facebook Post-Mortem
