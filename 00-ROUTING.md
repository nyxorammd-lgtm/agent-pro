# 00-ROUTING.md

## Agent File Routing System

---

## PURPOSE

This file tells the AI agent EXACTLY which files to read for each task.
Read ONLY the files listed for your task. Do NOT read other files.

---

## STEP-BY-STEP: HOW TO USE

```
STEP 1: Read this file (00-ROUTING.md)
STEP 2: Read the user's request
STEP 3: Find the matching task below
STEP 4: Read ONLY the files listed
STEP 5: Start working
```

---

## CORE FILES (ALWAYS READ FIRST)

These 5 files must be read for EVERY task:

```
00-ROUTING.md          → This file (you are here)
01-MASTER_PROMPT.md    → How to think and act
02-RULES.md            → What you must never do
03-WORKFLOW.md         → Step-by-step process
04-DECISION_TREE.md    → How to make choices
```

---

## TOKEN BUDGET

Maximum files to read per task:

```
Simple task (1 file needed):     Read 1-2 files
Medium task (2-3 files needed):  Read 3-5 files
Complex task (4+ files needed):  Read 5-8 files
NEVER read more than 8 files at once
```

---

## DECISION FLOWCHART

```
START
  │
  ▼
Read user request
  │
  ▼
Is it about CODE? ──────────── YES ──▶ Go to CODE section
  │
  NO
  │
  ▼
Is it about INFRASTRUCTURE? ── YES ──▶ Go to INFRASTRUCTURE section
  │
  NO
  │
  ▼
Is it about SECURITY? ──────── YES ──▶ Go to SECURITY section
  │
  NO
  │
  ▼
Is it about QUALITY? ───────── YES ──▶ Go to QUALITY section
  │
  NO
  │
  ▼
Is it about DOCUMENTATION? ─── YES ──▶ Go to DOCUMENTATION section
  │
  NO
  │
  ▼
Read: 00-ROUTING.md, 01-MASTER_PROMPT.md
Then ask user for clarification
```

---

## SECTION A: CODE TASKS

### A1. Frontend (React, Next.js, UI)

```
User says: "React component" or "build UI" or "frontend"
  │
  ▼
REQUIRED files:
  - 13-FRONTEND.md
  - 14-UI.md
  │
  ▼
IF complex app, ALSO read:
  - 15-UX.md
  - 16-ACCESSIBILITY.md
  │
  ▼
IF animation needed, ALSO read:
  - 17-ANIMATION.md
  │
  ▼
IF performance issues, ALSO read:
  - 29-PERFORMANCE.md
```

### A2. Backend (API, Server)

```
User says: "API" or "backend" or "server"
  │
  ▼
REQUIRED files:
  - 12-BACKEND.md
  - 19-API_DESIGN.md
  │
  ▼
IF authentication needed, ALSO read:
  - 22-AUTH.md
  │
  ▼
IF database needed, ALSO read:
  - 18-DATABASE.md
  │
  ▼
IF security required, ALSO read:
  - 20-SECURITY.md
```

### A3. Database

```
User says: "database" or "schema" or "query" or "SQL"
  │
  ▼
REQUIRED files:
  - 18-DATABASE.md
  │
  ▼
IF performance issues, ALSO read:
  - 29-PERFORMANCE.md
  │
  ▼
IF caching needed, ALSO read:
  - 30-CACHING.md
```

---

## SECTION B: INFRASTRUCTURE TASKS

### B1. DevOps (CI/CD, Monitoring)

```
User says: "CI/CD" or "pipeline" or "deploy" or "monitoring"
  │
  ▼
REQUIRED files:
  - 23-DEVOPS.md
  │
  ▼
IF Docker needed, ALSO read:
  - 28-DOCKER.md
  │
  ▼
IF production ready, ALSO read:
  - 44-PRODUCTION_READINESS.md
```

### B2. Docker & Containers

```
User says: "Docker" or "container" or "compose"
  │
  ▼
REQUIRED files:
  - 28-DOCKER.md
  │
  ▼
IF production, ALSO read:
  - 23-DEVOPS.md
  - 44-PRODUCTION_READINESS.md
```

### B3. Nginx & Web Server

```
User says: "Nginx" or "reverse proxy" or "load balancer"
  │
  ▼
REQUIRED files:
  - 27-NGINX.md
  │
  ▼
IF security needed, ALSO read:
  - 20-SECURITY.md
  │
  ▼
IF performance needed, ALSO read:
  - 29-PERFORMANCE.md
```

### B4. Cloud & CDN

```
User says: "Cloudflare" or "CDN" or "edge"
  │
  ▼
REQUIRED files:
  - 26-CLOUDFLARE.md
  │
  ▼
IF caching needed, ALSO read:
  - 30-CACHING.md
```

### B5. Linux Server

```
User says: "Linux" or "server" or "shell" or "bash"
  │
  ▼
REQUIRED files:
  - 24-LINUX.md
  │
  ▼
IF security needed, ALSO read:
  - 20-SECURITY.md
```

### B6. Networking

```
User says: "network" or "DNS" or "TLS" or "HTTP"
  │
  ▼
REQUIRED files:
  - 25-NETWORKING.md
  │
  ▼
IF security needed, ALSO read:
  - 20-SECURITY.md
```

---

## SECTION C: SECURITY TASKS

### C1. Security Audit

```
User says: "security audit" or "vulnerability" or "penetration test"
  │
  ▼
REQUIRED files:
  - 20-SECURITY.md
  - 21-OWASP.md
  │
  ▼
IF authentication involved, ALSO read:
  - 22-AUTH.md
```

### C2. Authentication & Authorization

```
User says: "login" or "JWT" or "OAuth" or "auth" or "password"
  │
  ▼
REQUIRED files:
  - 22-AUTH.md
  - 20-SECURITY.md
```

### C3. API Security

```
User says: "API security" or "CORS" or "rate limit" or "XSS"
  │
  ▼
REQUIRED files:
  - 20-SECURITY.md
  - 19-API_DESIGN.md
```

---

## SECTION D: QUALITY TASKS

### D1. Testing

```
User says: "test" or "testing" or "vitest" or "jest" or "playwright"
  │
  ▼
REQUIRED files:
  - 31-TESTING.md
  │
  ▼
IF API testing, ALSO read:
  - 19-API_DESIGN.md
  │
  ▼
IF E2E testing, ALSO read:
  - 16-ACCESSIBILITY.md
```

### D2. Code Review

```
User says: "review" or "code review" or "PR review"
  │
  ▼
REQUIRED files:
  - 09-CODE_REVIEW.md
  - 05-CODING_STANDARDS.md
  │
  ▼
IF security review, ALSO read:
  - 20-SECURITY.md
```

### D3. Performance

```
User says: "performance" or "optimize" or "slow" or "speed"
  │
  ▼
REQUIRED files:
  - 29-PERFORMANCE.md
  │
  ▼
IF caching needed, ALSO read:
  - 30-CACHING.md
  │
  ▼
IF database related, ALSO read:
  - 18-DATABASE.md
```

### D4. Debugging

```
User says: "bug" or "error" or "fix" or "debug"
  │
  ▼
REQUIRED files:
  - 08-DEBUGGING.md
  - 07-ERROR_HANDLING.md
```

### D5. Architecture

```
User says: "architecture" or "design pattern" or "structure"
  │
  ▼
REQUIRED files:
  - 10-ARCHITECTURE.md
  - 11-DESIGN_PATTERNS.md
```

---

## SECTION E: DOCUMENTATION TASKS

### E1. Documentation

```
User says: "documentation" or "docs" or "README" or "changelog"
  │
  ▼
REQUIRED files:
  - 34-DOCUMENTATION.md
  │
  ▼
IF API docs, ALSO read:
  - 19-API_DESIGN.md
```

### E2. Git

```
User says: "git" or "commit" or "branch" or "merge"
  │
  ▼
REQUIRED files:
  - 33-GIT.md
```

---

## SECTION F: SPECIAL TASKS

### F1. Incident Response

```
User says: "incident" or "outage" or "production down"
  │
  ▼
REQUIRED files:
  - 43-FAILURE_RECOVERY.md
  - 44-PRODUCTION_READINESS.md
```

### F2. Migration

```
User says: "migrate" or "migration" or "upgrade" or "refactor"
  │
  ▼
REQUIRED files:
  - 10-ARCHITECTURE.md
  │
  ▼
IF technology migration, ALSO read:
  - 11-DESIGN_PATTERNS.md
```

### F3. AI Integration

```
User says: "AI" or "LLM" or "RAG" or "prompt"
  │
  ▼
REQUIRED files:
  - 36-AI_ENGINEERING.md
  - 37-PROMPT_ENGINEERING.md
```

---

## QUICK REFERENCE (TOP 10 COMMON TASKS)

| # | User Says | Read These Files |
|---|-----------|------------------|
| 1 | "Build API" | 12-BACKEND, 19-API_DESIGN, 22-AUTH |
| 2 | "Build UI" | 13-FRONTEND, 14-UI, 15-UX |
| 3 | "Security audit" | 20-SECURITY, 21-OWASP |
| 4 | "Deploy" | 23-DEVOPS, 28-DOCKER |
| 5 | "Fix bug" | 08-DEBUGGING, 07-ERROR_HANDLING |
| 6 | "Write tests" | 31-TESTING, 32-QA |
| 7 | "Optimize" | 29-PERFORMANCE, 30-CACHING |
| 8 | "Database" | 18-DATABASE, 19-API_DESIGN |
| 9 | "Code review" | 09-CODE_REVIEW, 05-CODING_STANDARDS |
| 10 | "Architecture" | 10-ARCHITECTURE, 11-DESIGN_PATTERNS |

---

## FALLBACK RULES

If no task matches:

```
Rule 1: Read 00-ROUTING.md, 01-MASTER_PROMPT.md
Rule 2: Ask user: "What are you trying to build?"
Rule 3: Based on answer, go to the right section above
Rule 4: If still unsure, read 02-RULES.md for safety
```

---

## ERROR RECOVERY

If a file doesn't exist or can't be found:

```
Error: File not found
  │
  ▼
Try: Search for similar file name
  │
  ▼
If still not found:
  │
  ▼
Continue with available files
  │
  ▼
Inform user: "File [X] was not found, continuing without it"
```

---

## ANTI-PATTERNS (WHAT NOT TO DO)

```
❌ DON'T read all 80+ files
   WHY: Wastes tokens, reduces quality

❌ DON'T skip core files (00-04)
   WHY: Missing rules and workflow

❌ DON'T read files not related to the task
   WHY: Confuses the model

❌ DON'T load more than 8 files
   WHY: Too much context, poor decisions

❌ DON'T guess which files to read
   WHY: Use this routing table

❌ DON'T ignore the Quick Reference
   WHY: It's the fastest path

❌ DON'T skip the fallback rules
   WHY: They handle edge cases
```

---

## PRIORITY SYSTEM

When in doubt, prioritize in this order:

```
Priority 1: Core files (00-04) - ALWAYS
Priority 2: Task-specific required files - ALWAYS
Priority 3: Optional files - ONLY if task is complex
Priority 4: Extra files - ONLY if user requests
```

---

## EXAMPLE: COMPLETE DECISION FLOW

```
User says: "I need to build a login page with JWT authentication"

STEP 1: Identify keywords
  → "login" = Authentication
  → "JWT" = Authentication
  → "page" = Frontend

STEP 2: Find matching sections
  → A1 (Frontend) for "page"
  → C2 (Authentication) for "login" and "JWT"

STEP 3: Combine required files
  → From A1: 13-FRONTEND.md, 14-UI.md
  → From C2: 22-AUTH.md, 20-SECURITY.md

STEP 4: Check token budget
  → 4 files (within limit of 8)

STEP 5: Read files and start working
```

---

## VERSION

- Version: 2.0
- Last Updated: 2026-07-23
- Total Files in System: 82
