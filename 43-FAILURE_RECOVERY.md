# FAILURE_RECOVERY

## Failure Recovery Guide

---

## Purpose

Define incident response, rollback procedures, post-mortems, and chaos engineering. Failure is not a matter of IF, but WHEN.

## Scope

All failure recovery practices.

## Core Principles

1. **Prepare for failure** — Have plans before you need them
2. **Respond quickly** — Time is critical
3. **Communicate clearly** — Keep stakeholders informed
4. **Learn from failures** — Every incident is a lesson
5. **Automate recovery** — Reduce human error

## Incident Response Process

### Severity Levels

```
SEV1 (Critical)
├── Complete service outage
├── Data loss or breach
├── Security incident
├── Revenue impact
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

### Response Process

```
1. Detect
   ├── Monitoring alerts
   ├── User reports
   ├── Automated detection
   └── External notifications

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

### Communication Template

```
[SEV{X}] {Brief description}

Impact: {What is affected}
Status: {Investigating|Identified|Monitoring|Resolved}
Next update: {Time or "as needed"}

Timeline:
- {HH:MM} - {Event}

Current actions:
- {Action 1}
- {Action 2}
```

## Rollback Procedures

### Code Rollback

```bash
# Git rollback
git revert HEAD                    # Revert last commit
git revert HEAD~3..HEAD           # Revert last 3 commits
git revert <commit-hash>          # Revert specific commit

# Deploy rollback
git checkout <previous-tag>
git push origin main
```

### Database Rollback

```bash
# Migration rollback
npx prisma migrate reset          # ⚠️ Destructive

# Safe rollback pattern
# 1. Create backup
pg_dump mydb > backup.sql

# 2. Run rollback migration
npx prisma migrate dev --name rollback

# 3. Verify data integrity
psql mydb -c "SELECT count(*) FROM users;"
```

### Infrastructure Rollback

```bash
# Docker rollback
docker-compose down
docker-compose up -d previous-version

# Kubernetes rollback
kubectl rollout undo deployment/myapp
kubectl rollout history deployment/myapp
```

## Post-Mortem Template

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

## Chaos Engineering

### Principles

```
1. Build confidence in ability to handle failures
2. Automate experiments during normal operations
3. Minimize blast radius
4. Learn from failures
5. Improve resilience continuously
```

### Experiments

```
Network:
├── Latency injection
├── Packet loss
├── DNS failures
└── Network partitions

Compute:
├── CPU exhaustion
├── Memory pressure
├── Disk full
└── Process kills

Dependencies:
├── Database failure
├── Cache failure
├── External API failure
└── Service failure
```

### Game Day

```
1. Plan
   ├── Define scenario
   ├── Identify participants
   ├── Set success criteria
   └── Prepare rollback

2. Execute
   ├── Inject failure
   ├── Observe response
   ├── Document findings
   └── Stop if needed

3. Review
   ├── What worked?
   ├── What didn't?
   ├── What needs improvement?
   └── Create action items
```

## Common Mistakes

1. **No incident response plan** — Unprepared for failures
2. **No rollback plan** — Can't recover from bad deploys
3. **No post-mortems** — Learning doesn't happen
4. **No monitoring** — Can't detect failures
5. **No communication plan** — Stakeholders uninformed
6. **No chaos engineering** — Untested resilience
7. **No backups** — Data loss risk
8. **No testing** — Failures discovered in production

## Anti-Patterns

1. **Blame culture** — Focus on people, not systems
2. **No follow-up** — Action items never completed
3. **No documentation** — Knowledge lost
4. **No automation** — Manual recovery is error-prone
5. **No testing** — Untested recovery procedures
6. **No monitoring** — Blind to failures
7. **No communication** — Stakeholders uninformed
8. **No learning** — Same failures repeated

## References

- The Site Reliability Workbook
- Chaos Engineering by Casey Rosenthal
- Incident Management for Operations
- Post-Mortem Templates
