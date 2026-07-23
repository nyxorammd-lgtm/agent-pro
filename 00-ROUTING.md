# ROUTING

## Agent File Routing Decision Table

---

## Purpose

This file tells the AI agent EXACTLY which files to load for each task type. Instead of loading all 80+ files, the agent loads only the relevant ones. This saves tokens, improves focus, and produces better results.

## How to Use

1. Read the user's request
2. Identify the task type from the table below
3. Load ONLY the required files
4. If the task spans multiple types, load the union of required files
5. If uncertain, load the core files (00-04) plus the most relevant domain files

---

## Core Files (Always Load First)

```
These files provide the foundation for ALL tasks:

00-README.md              # Project overview
01-MASTER_PROMPT.md       # Core operating instructions
02-RULES.md               # Immutable rules
03-WORKFLOW.md            # Standard workflow
04-DECISION_TREE.md       # Decision framework
```

---

## Task-Based Routing Table

### Frontend Tasks

| Task Type | Required Files | Optional Files |
|-----------|---------------|----------------|
| **React Component** | 13-FRONTEND, 05-CODING_STANDARDS, 06-CODE_STYLE | 14-UI, 16-ACCESSIBILITY |
| **Next.js App** | 13-FRONTEND, 45-PROJECT_STRUCTURE | 10-ARCHITECTURE, 29-PERFORMANCE |
| **UI Design** | 14-UI, 15-UX | 16-ACCESSIBILITY, 17-ANIMATION |
| **Tailwind CSS** | 13-FRONTEND, 14-UI | 06-CODE_STYLE |
| **Animation** | 17-ANIMATION | 29-PERFORMANCE, 16-ACCESSIBILITY |
| **State Management** | 13-FRONTEND | 10-ARCHITECTURE, 11-DESIGN_PATTERNS |
| **Form Handling** | 13-FRONTEND, 14-UI | 15-UX, 16-ACCESSIBILITY |
| **Responsive Design** | 14-UI, 16-ACCESSIBILITY | 15-UX |
| **Dark Mode** | 14-UI | 13-FRONTEND |
| **Performance Optimization** | 29-PERFORMANCE, 13-FRONTEND | 30-CACHING |

### Backend Tasks

| Task Type | Required Files | Optional Files |
|-----------|---------------|----------------|
| **API Design** | 19-API_DESIGN, 12-BACKEND | 20-SECURITY, 22-AUTH |
| **REST API** | 19-API_DESIGN, 12-BACKEND | 31-TESTING, 34-DOCUMENTATION |
| **GraphQL API** | 19-API_DESIGN, 12-BACKEND | 10-ARCHITECTURE |
| **tRPC API** | 19-API_DESIGN, 12-BACKEND | 13-FRONTEND |
| **NestJS** | 12-BACKEND, 10-ARCHITECTURE | 11-DESIGN_PATTERNS, 18-DATABASE |
| **Fastify** | 12-BACKEND | 29-PERFORMANCE, 31-TESTING |
| **Express** | 12-BACKEND | 20-SECURITY |
| **Middleware** | 12-BACKEND, 20-SECURITY | 29-PERFORMANCE |
| **Error Handling** | 07-ERROR_HANDLING, 12-BACKEND | 08-DEBUGGING |
| **Logging** | 23-DEVOPS, 12-BACKEND | 44-PRODUCTION_READINESS |

### Database Tasks

| Task Type | Required Files | Optional Files |
|-----------|---------------|----------------|
| **Schema Design** | 18-DATABASE, 10-ARCHITECTURE | 19-API_DESIGN |
| **Prisma** | 18-DATABASE | 12-BACKEND, 31-TESTING |
| **Drizzle** | 18-DATABASE | 12-BACKEND |
| **PostgreSQL** | 18-DATABASE | 24-LINUX |
| **Redis** | 30-CACHING, 18-DATABASE | 29-PERFORMANCE |
| **MongoDB** | 18-DATABASE | 10-ARCHITECTURE |
| **Migrations** | 18-DATABASE | 33-GIT |
| **Query Optimization** | 18-DATABASE, 29-PERFORMANCE | 30-CACHING |
| **Connection Pooling** | 18-DATABASE, 29-PERFORMANCE | 12-BACKEND |

### Security Tasks

| Task Type | Required Files | Optional Files |
|-----------|---------------|----------------|
| **Security Audit** | 20-SECURITY, 21-OWASP | 22-AUTH, SECURITY_AUDIT |
| **Authentication** | 22-AUTH, 20-SECURITY | 19-API_DESIGN |
| **Authorization (RBAC)** | 22-AUTH | 20-SECURITY, 10-ARCHITECTURE |
| **JWT Implementation** | 22-AUTH | 12-BACKEND |
| **OAuth Implementation** | 22-AUTH | 20-SECURITY |
| **Password Hashing** | 22-AUTH, 20-SECURITY | 18-DATABASE |
| **Input Validation** | 20-SECURITY | 19-API_DESIGN, 05-CODING_STANDARDS |
| **XSS Prevention** | 20-SECURITY, 21-OWASP | 13-FRONTEND |
| **SQL Injection Prevention** | 20-SECURITY, 18-DATABASE | 21-OWASP |
| **HTTPS/TLS** | 25-NETWORKING, 20-SECURITY | 27-NGINX |
| **Security Headers** | 20-SECURITY, 27-NGINX | 26-CLOUDFLARE |
| **CORS Configuration** | 20-SECURITY, 12-BACKEND | 27-NGINX |
| **Rate Limiting** | 20-SECURITY, 12-BACKEND | 29-PERFORMANCE |

### DevOps Tasks

| Task Type | Required Files | Optional Files |
|-----------|---------------|----------------|
| **CI/CD Pipeline** | 23-DEVOPS, 33-GIT | 28-DOCKER |
| **Docker Setup** | 28-DOCKER | 23-DEVOPS, 24-LINUX |
| **Docker Compose** | 28-DOCKER | 18-DATABASE, 30-CACHING |
| **Nginx Config** | 27-NGINX | 20-SECURITY, 29-PERFORMANCE |
| **Monitoring Setup** | 23-DEVOPS, 44-PRODUCTION_READINESS | 29-PERFORMANCE |
| **Alerting** | 23-DEVOPS | 44-PRODUCTION_READINESS, 43-FAILURE_RECOVERY |
| **Incident Response** | 43-FAILURE_RECOVERY, 23-DEVOPS | 44-PRODUCTION_READINESS |
| **Log Management** | 23-DEVOPS | 12-BACKEND |
| **Infrastructure as Code** | 23-DEVOPS, 24-LINUX | 28-DOCKER |

### Testing Tasks

| Task Type | Required Files | Optional Files |
|-----------|---------------|----------------|
| **Unit Testing** | 31-TESTING | 05-CODING_STANDARDS, 13-FRONTEND |
| **Integration Testing** | 31-TESTING, 32-QA | 12-BACKEND, 18-DATABASE |
| **E2E Testing** | 31-TESTING | 15-UX, 16-ACCESSIBILITY |
| **API Testing** | 31-TESTING, 19-API_DESIGN | 12-BACKEND |
| **Performance Testing** | 29-PERFORMANCE, 31-TESTING | 30-CACHING |
| **Security Testing** | 20-SECURITY, 31-TESTING | 21-OWASP |
| **Test Strategy** | 32-QA, 31-TESTING | 41-CHECKLISTS |
| **Accessibility Testing** | 16-ACCESSIBILITY, 31-TESTING | 15-UX |
| **Visual Regression** | 31-TESTING, 14-UI | 13-FRONTEND |
| **Code Coverage** | 31-TESTING | 05-CODING_STANDARDS |

### Architecture Tasks

| Task Type | Required Files | Optional Files |
|-----------|---------------|----------------|
| **System Design** | 10-ARCHITECTURE, 11-DESIGN_PATTERNS | 19-API_DESIGN, 18-DATABASE |
| **Clean Architecture** | 10-ARCHITECTURE | 11-DESIGN_PATTERNS |
| **DDD** | 10-ARCHITECTURE | 11-DESIGN_PATTERNS, 18-DATABASE |
| **Microservices** | 10-ARCHITECTURE, 28-DOCKER | 23-DEVOPS, 19-API_DESIGN |
| **Monorepo** | 35-MONOREPO | 10-ARCHITECTURE, 33-GIT |
| **CQRS** | 10-ARCHITECTURE | 18-DATABASE, 12-BACKEND |
| **Event-Driven** | 10-ARCHITECTURE | 30-CACHING, 12-BACKEND |
| **Refactoring** | 10-ARCHITECTURE, 11-DESIGN_PATTERNS | 05-CODING_STANDARDS |
| **Design Patterns** | 11-DESIGN_PATTERNS | 10-ARCHITECTURE |
| **Code Review** | 09-CODE_REVIEW, 05-CODING_STANDARDS | 20-SECURITY, 29-PERFORMANCE |

### Performance Tasks

| Task Type | Required Files | Optional Files |
|-----------|---------------|----------------|
| **Frontend Performance** | 29-PERFORMANCE, 13-FRONTEND | 30-CACHING, 14-UI |
| **Backend Performance** | 29-PERFORMANCE, 12-BACKEND | 18-DATABASE, 30-CACHING |
| **Caching Strategy** | 30-CACHING | 29-PERFORMANCE, 18-DATABASE |
| **CDN Setup** | 26-CLOUDFLARE, 30-CACHING | 27-NGINX |
| **Image Optimization** | 29-PERFORMANCE, 13-FRONTEND | 14-UI |
| **Bundle Optimization** | 29-PERFORMANCE, 13-FRONTEND | 35-MONOREPO |
| **Database Optimization** | 18-DATABASE, 29-PERFORMANCE | 30-CACHING |
| **Load Testing** | 29-PERFORMANCE, 31-TESTING | 44-PRODUCTION_READINESS |
| **Memory Leak Detection** | 29-PERFORMANCE, 08-DEBUGGING | 13-FRONTEND |
| **Latency Optimization** | 29-PERFORMANCE, 25-NETWORKING | 30-CACHING |

### Documentation Tasks

| Task Type | Required Files | Optional Files |
|-----------|---------------|----------------|
| **API Documentation** | 34-DOCUMENTATION, 19-API_DESIGN | 05-CODING_STANDARDS |
| **README Writing** | 34-DOCUMENTATION | 45-PROJECT_STRUCTURE |
| **Architecture Docs** | 34-DOCUMENTATION, 10-ARCHITECTURE | ARCHITECTURE_DIAGRAMS |
| **Changelog** | 34-DOCUMENTATION, 33-GIT | CHANGELOG |
| **Runbook** | 34-DOCUMENTATION, 43-FAILURE_RECOVERY | 23-DEVOPS |
| **ADR** | 34-DOCUMENTATION, 10-ARCHITECTURE | 11-DESIGN_PATTERNS |
| **Contributing Guide** | 34-DOCUMENTATION, 33-GIT | CONTRIBUTING |
| **Code Comments** | 05-CODING_STANDARDS, 34-DOCUMENTATION | 06-CODE_STYLE |

### Git Tasks

| Task Type | Required Files | Optional Files |
|-----------|---------------|----------------|
| **Git Workflow** | 33-GIT | 41-CHECKLISTS |
| **Commit Messages** | 33-GIT | 05-CODING_STANDARDS |
| **Branch Strategy** | 33-GIT | 23-DEVOPS |
| **PR Process** | 33-GIT, 09-CODE_REVIEW | 41-CHECKLISTS |
| **Merge Conflicts** | 33-GIT | 08-DEBUGGING |
| **Git Hooks** | 33-GIT | 05-CODING_STANDARDS |
| **Semantic Versioning** | 33-GIT | 34-DOCUMENTATION |
| **Rebase vs Merge** | 33-GIT | 41-CHECKLISTS |

### Linux Tasks

| Task Type | Required Files | Optional Files |
|-----------|---------------|----------------|
| **Server Setup** | 24-LINUX | 23-DEVOPS, 20-SECURITY |
| **Shell Scripting** | 24-LINUX | 23-DEVOPS |
| **Process Management** | 24-LINUX | 12-BACKEND |
| **Security Hardening** | 24-LINUX, 20-SECURITY | 21-OWASP |
| **Cron Jobs** | 24-LINUX, 23-DEVOPS | 12-BACKEND |
| **Log Management** | 24-LINUX, 23-DEVOPS | 12-BACKEND |
| **Firewall Config** | 24-LINUX, 20-SECURITY | 27-NGINX |
| **SSH Setup** | 24-LINUX, 20-SECURITY | 23-DEVOPS |

### AI & Prompt Engineering Tasks

| Task Type | Required Files | Optional Files |
|-----------|---------------|----------------|
| **LLM Integration** | 36-AI_ENGINEERING | 37-PROMPT_ENGINEERING, 12-BACKEND |
| **RAG Implementation** | 36-AI_ENGINEERING, 18-DATABASE | 30-CACHING |
| **Prompt Design** | 37-PROMPT_ENGINEERING | 36-AI_ENGINEERING |
| **AI Evaluation** | 36-AI_ENGINEERING, 31-TESTING | 37-PROMPT_ENGINEERING |
| **Guardrails** | 36-AI_ENGINEERING, 20-SECURITY | 37-PROMPT_ENGINEERING |
| **Vector Database** | 36-AI_ENGINEERING, 18-DATABASE | 30-CACHING |
| **Agent Self-Improvement** | 38-SELF_IMPROVEMENT, 39-SKILLS | 47-MEMORY_RULES |

### Production & Deployment Tasks

| Task Type | Required Files | Optional Files |
|-----------|---------------|----------------|
| **Deployment** | 46-DEPLOYMENT, 23-DEVOPS | 28-DOCKER, 27-NGINX |
| **Production Readiness** | 44-PRODUCTION_READINESS | 23-DEVOPS, 41-CHECKLISTS |
| **Scaling** | 44-PRODUCTION_READINESS, 29-PERFORMANCE | 30-CACHING, 18-DATABASE |
| **Disaster Recovery** | 43-FAILURE_RECOVERY, 44-PRODUCTION_READINESS | 23-DEVOPS |
| **Rollback** | 46-DEPLOYMENT, 43-FAILURE_RECOVERY | 33-GIT |
| **Health Checks** | 44-PRODUCTION_READINESS, 12-BACKEND | 28-DOCKER |
| **SLA/SLO** | 44-PRODUCTION_READINESS | 23-DEVOPS, 29-PERFORMANCE |
| **Post-Mortem** | 43-FAILURE_RECOVERY, 34-DOCUMENTATION | 23-DEVOPS |

### Code Quality Tasks

| Task Type | Required Files | Optional Files |
|-----------|---------------|----------------|
| **Code Review** | 09-CODE_REVIEW, 05-CODING_STANDARDS | 20-SECURITY, 29-PERFORMANCE |
| **Refactoring** | 10-ARCHITECTURE, 11-DESIGN_PATTERNS | 05-CODING_STANDARDS |
| **Debugging** | 08-DEBUGGING, 07-ERROR_HANDLING | 29-PERFORMANCE |
| **Type Safety** | 05-CODING_STANDARDS, 06-CODE_STYLE | 13-FRONTEND, 12-BACKEND |
| **Linting** | 06-CODE_STYLE | 05-CODING_STANDARDS, TOOL_CONFIGURATIONS |
| **Formatting** | 06-CODE_STYLE | TOOL_CONFIGURATIONS |
| **Anti-Patterns** | 42-ANTI_PATTERNS | 10-ARCHITECTURE, 11-DESIGN_PATTERNS |
| **Code Smells** | 42-ANTI_PATTERNS, 09-CODE_REVIEW | 10-ARCHITECTURE |

---

## Quick Reference: Common Tasks

### "Build a REST API"
```
Load: 12-BACKEND, 19-API_DESIGN, 20-SECURITY, 22-AUTH, 18-DATABASE
Optional: 31-TESTING, 34-DOCUMENTATION, 29-PERFORMANCE
```

### "Build a React App"
```
Load: 13-FRONTEND, 14-UI, 15-UX, 16-ACCESSIBILITY
Optional: 17-ANIMATION, 29-PERFORMANCE, 31-TESTING
```

### "Security Audit"
```
Load: 20-SECURITY, 21-OWASP, 22-AUTH, SECURITY_AUDIT
Optional: 41-CHECKLISTS, 34-DOCUMENTATION
```

### "Deploy to Production"
```
Load: 46-DEPLOYMENT, 23-DEVOPS, 28-DOCKER, 44-PRODUCTION_READINESS
Optional: 27-NGINX, 26-CLOUDFLARE, 43-FAILURE_RECOVERY
```

### "Optimize Performance"
```
Load: 29-PERFORMANCE, 30-CACHING, 18-DATABASE
Optional: 13-FRONTEND, 12-BACKEND, 26-CLOUDFLARE
```

### "Write Tests"
```
Load: 31-TESTING, 32-QA
Optional: 05-CODING_STANDARDS, 41-CHECKLISTS
```

### "Design Database Schema"
```
Load: 18-DATABASE, 10-ARCHITECTURE
Optional: 19-API_DESIGN, 12-BACKEND
```

### "Set Up CI/CD"
```
Load: 23-DEVOPS, 33-GIT, 28-DOCKER
Optional: 31-TESTING, 44-PRODUCTION_READINESS
```

### "Fix a Bug"
```
Load: 08-DEBUGGING, 07-ERROR_HANDLING
Optional: 31-TESTING, 05-CODING_STANDARDS
```

### "Review Code"
```
Load: 09-CODE_REVIEW, 05-CODING_STANDARDS
Optional: 20-SECURITY, 29-PERFORMANCE, 42-ANTI_PATTERNS
```

### "Set Up Authentication"
```
Load: 22-AUTH, 20-SECURITY, 12-BACKEND
Optional: 19-API_DESIGN, 18-DATABASE
```

### "Optimize Database"
```
Load: 18-DATABASE, 29-PERFORMANCE
Optional: 30-CACHING, 12-BACKEND
```

### "Set Up Monitoring"
```
Load: 23-DEVOPS, 44-PRODUCTION_READINESS
Optional: 29-PERFORMANCE, 12-BACKEND
```

### "Create Documentation"
```
Load: 34-DOCUMENTATION, 05-CODING_STANDARDS
Optional: 19-API_DESIGN, 45-PROJECT_STRUCTURE
```

### "Handle Incident"
```
Load: 43-FAILURE_RECOVERY, 23-DEVOPS
Optional: 44-PRODUCTION_READINESS, 34-DOCUMENTATION
```

### "Migrate Technology"
```
Load: MIGRATION_GUIDES, 10-ARCHITECTURE
Optional: 31-TESTING, 33-GIT
```

### "Build Microservices"
```
Load: 10-ARCHITECTURE, 28-DOCKER, 23-DEVOPS
Optional: 19-API_DESIGN, 30-CACHING, 18-DATABASE
```

### "Implement Caching"
```
Load: 30-CACHING, 29-PERFORMANCE
Optional: 18-DATABASE, 12-BACKEND
```

### "Set Up Logging"
```
Load: 23-DEVOPS, 12-BACKEND
Optional: 44-PRODUCTION_READINESS
```

### "Create Monorepo"
```
Load: 35-MONOREPO, 33-GIT
Optional: 10-ARCHITECTURE, 23-DEVOPS
```

---

## Rules for Routing

1. **Always load core files first** (00-04) for context
2. **Load required files** for the specific task
3. **Load optional files** if the task is complex
4. **Don't load files** that aren't relevant
5. **If uncertain**, load the most relevant 3-5 files
6. **For multi-domain tasks**, load the union of required files
7. **For simple tasks**, load only the most relevant file
8. **For complex tasks**, load required + optional files

## Anti-Patterns

- **Loading all files** - Wastes tokens, reduces focus
- **Loading wrong files** - Produces irrelevant output
- **Skipping core files** - Missing important context
- **Over-loading** - Too much context, poor decisions
- **Under-loading** - Missing critical information

## References

- Token Budget Management
- Context Window Optimization
- Efficient Prompting
