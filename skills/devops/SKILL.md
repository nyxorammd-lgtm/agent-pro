# DevOps Skills

## DevOps Engineering Skills Collection

---

## Purpose

Provide specialized skills for DevOps tasks including CI/CD, monitoring, incident management, and infrastructure automation.

## Skills

### CI/CD Skill

```
Purpose: Build and maintain CI/CD pipelines
Thinking Model: Automate everything, fail fast
Workflow: 1. Design pipeline 2. Implement 3. Test 4. Monitor
Rules: Automated testing, staged deployments, rollback capability
Checklist: Build, test, deploy, monitor, rollback
Decision Tree: Based on project size and deployment frequency
Anti-Patterns: Manual deployments, no testing, no rollback
References: GitHub Actions, GitLab CI, Jenkins
```

### Monitoring Skill

```
Purpose: Implement comprehensive monitoring
Thinking Model: You can't fix what you can't see
Workflow: 1. Define metrics 2. Set up collection 3. Create dashboards 4. Set alerts
Rules: Monitor everything, alert on symptoms, not causes
Checklist: Metrics, logs, traces, dashboards, alerts
Decision Tree: Based on application type and team size
Anti-Patterns: No monitoring, alert fatigue, no dashboards
References: Prometheus, Grafana, ELK Stack
```

### Incident Management Skill

```
Purpose: Respond to and resolve incidents effectively
Thinking Model: Prepare before you need, respond quickly
Workflow: 1. Detect 2. Triage 3. Mitigate 4. Resolve 5. Review
Rules: Blameless post-mortems, clear communication, documented runbooks
Checklist: Severity levels, response process, communication, post-mortem
Decision Tree: Based on severity and impact
Anti-Patterns: No plan, blame culture, no follow-up
References: SRE Book, Incident Management Best Practices
```

### Infrastructure as Code Skill

```
Purpose: Manage infrastructure through code
Thinking Model: Infrastructure should be version controlled
Workflow: 1. Define infrastructure 2. Version control 3. Apply 4. Monitor
Rules: Version control everything, test changes, rollback capability
Checklist: Version control, testing, documentation, monitoring
Decision Tree: Based on cloud provider and team expertise
Anti-Patterns: Manual changes, no version control, no testing
References: Terraform, Pulumi, Ansible
```

## Common DevOps Patterns

### GitHub Actions Workflow

```yaml
name: CI/CD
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
      - run: npm ci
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

### Docker Compose

```yaml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgresql://postgres:password@db:5432/myapp
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:16-alpine
    environment:
      - POSTGRES_DB=myapp
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5
```

## References

- GitHub Actions Documentation
- Docker Documentation
- Kubernetes Documentation
- Terraform Documentation
