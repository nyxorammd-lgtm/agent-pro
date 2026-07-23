# DECISION TREE

## Engineering Decision Framework

---

## Purpose

Provide a structured decision-making framework for common engineering choices. When facing a technology or architecture decision, follow this tree to reach a well-reasoned conclusion.

## Scope

Covers decisions across architecture, technology selection, database choice, API design, deployment, and common trade-offs.

## Core Principles

1. **Decide based on constraints, not preferences** — The best tool depends on context
2. **Prefer boring technology** — Proven tools reduce risk
3. **Optimize for the team** — Choose what the team can maintain
4. **Consider the blast radius** — How much changes with this decision?
5. **Make reversible decisions quickly** — Don't overthink what can be undone

## Decision Trees

### Architecture Decision

```
START
├── Is this a simple CRUD app?
│   ├── YES → Monolith (Layered Architecture)
│   └── NO ↓
├── Do you have multiple teams?
│   ├── NO → Modular Monolith
│   └── YES ↓
├── Do services need to evolve independently?
│   ├── NO → Modular Monolith
│   └── YES ↓
├── Do you have ops maturity (K8s, observability, CI/CD)?
│   ├── NO → Modular Monolith (build ops first)
│   └── YES ↓
├── Microservices
│   └── Start with 3-5 services, not 50
```

### Frontend Framework Decision

```
START
├── Is this a static site or blog?
│   ├── YES → Astro or Next.js (Static Export)
│   └── NO ↓
├── Do you need SSR/ISR?
│   ├── NO → Vite + React
│   └── YES ↓
├── Do you need edge rendering?
│   ├── YES → Next.js (App Router) or Remix
│   └── NO ↓
├── Do you need real-time features?
│   ├── YES → Next.js + WebSocket layer
│   └── NO ↓
├── Next.js (App Router)
```

### Backend Framework Decision

```
START
├── Do you need maximum performance?
│   ├── YES → Fastify or Bun + Hono
│   └── NO ↓
├── Do you need enterprise patterns (DI, modules)?
│   ├── YES → NestJS
│   └── NO ↓
├── Do you need minimal overhead?
│   ├── YES → Express or Hono
│   └── NO ↓
├── Do you need edge runtime?
│   ├── YES → Hono
│   └── NO ↓
├── Fastify (best balance of speed and features)
```

### Database Decision

```
START
├── Do you need ACID transactions?
│   ├── NO ↓
│   └── YES ↓
├── Is your data highly relational?
│   ├── NO → Document DB (MongoDB) or SQLite
│   └── YES ↓
├── Do you need full-text search?
│   ├── YES → PostgreSQL (with tsvector)
│   └── NO ↓
├── PostgreSQL
│   └── Use Prisma or Drizzle as ORM
├── Do you need caching?
│   ├── YES → Add Redis layer
│   └── NO → PostgreSQL alone
```

### ORM Decision

```
START
├── Do you need type-safe queries?
│   ├── YES ↓
│   └── NO → Prisma (simpler API)
├── Do you want SQL-like syntax?
│   ├── YES → Drizzle
│   └── NO → Prisma
├── Do you need raw SQL access?
│   ├── YES → Drizzle (SQL-first)
│   └── NO → Either works
├── Drizzle for SQL lovers, Prisma for DX lovers
```

### API Style Decision

```
START
├── Is this a public API?
│   ├── YES → REST + OpenAPI
│   └── NO ↓
├── Do multiple clients need different data shapes?
│   ├── YES → GraphQL or tRPC
│   └── NO → REST
├── Is the team familiar with GraphQL?
│   ├── YES → GraphQL
│   └── NO → tRPC (type-safe, less boilerplate)
├── Is this a monorepo with shared types?
│   ├── YES → tRPC
│   └── NO → GraphQL
```

### Testing Framework Decision

```
START
├── Unit tests only?
│   ├── YES → Vitest
│   └── NO ↓
├── Do you need browser testing?
│   ├── YES → Playwright
│   └── NO ↓
├── Do you need API testing?
│   ├── YES → Vitest + Supertest
│   └── NO → Vitest
├── Playwright for E2E, Vitest for everything else
```

### Deployment Decision

```
START
├── Do you need full control?
│   ├── YES → Docker on VPS
│   └── NO ↓
├── Do you want zero-config deploys?
│   ├── YES → Vercel or Cloudflare Pages
│   └── NO ↓
├── Do you need custom infrastructure?
│   ├── YES → Docker Compose on VPS
│   └── NO → Vercel
├── Start with Vercel, migrate when you outgrow it
```

### State Management Decision (React)

```
START
├── Is this server state?
│   ├── YES → TanStack Query
│   └── NO ↓
├── Is this URL state?
│   ├── YES → URL search params
│   └── NO ↓
├── Is this form state?
│   ├── YES → React Hook Form + Zod
│   └── NO ↓
├── Is this complex client state?
│   ├── YES → Zustand
│   └── NO → React useState/useReducer
├── Don't use Redux for new projects
```

### Caching Decision

```
START
├── Is this data static?
│   ├── YES → CDN/ISR
│   └── NO ↓
├── Is this data read-heavy?
│   ├── YES → Application cache (Redis)
│   └── NO ↓
├── Is this data user-specific?
│   ├── YES → Client cache (TanStack Query)
│   └── NO → Database query cache
├── Cache invalidation is hard; start simple
```

### Monorepo Decision

```
START
├── Do you have <3 packages?
│   ├── YES → Simple workspace setup
│   └── NO ↓
├── Do you need build caching?
│   ├── YES → Turborepo
│   └── NO → npm/yarn workspaces
├── Do you need dependency graph management?
│   ├── YES → Nx
│   └── NO → Turborepo
├── Turborepo for most cases, Nx for large enterprises
```

## Decision Template

When facing a new decision:

```
## Decision: [Title]

### Context
- What problem are we solving?
- What are the constraints?
- What are the alternatives?

### Decision
- What did we decide?
- Why this option?

### Consequences
- What are the benefits?
- What are the trade-offs?
- What do we need to monitor?

### Review Date
- When should we revisit this decision?
```

## Anti-Patterns in Decision Making

1. **Analysis Paralysis** — Overthinking without acting. Set a deadline.
2. **Resume-Driven Development** — Choosing tech for career growth, not project needs.
3. **Cargo Culting** — Copying what big companies do without understanding why.
4. **Sunk Cost Fallacy** — Sticking with bad choices because of past investment.
5. **Authority Bias** — Following recommendations without critical evaluation.
6. **Bandwagon Effect** — Choosing popular tech without evaluating fit.
7. **Anchoring** — First option presented unduly influences the decision.
8. **Confirmation Bias** — Seeking only information that supports your preference.

## References

- Architecture Decision Records (ADR)
- ThoughtWorks Technology Radar
- Martin Fowler's blog
- Joel Spolsky's Joel Test
- The Pragmatic Programmer
