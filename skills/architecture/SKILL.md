# Architecture Skills

## Architecture Skills Collection

---

## Purpose

Provide specialized skills for software architecture decisions, design patterns, and system design.

## Skills

### System Design Skill

```
Purpose: Design scalable, maintainable systems
Thinking Model: Think in systems, not files
Workflow: 1. Understand requirements 2. Design architecture 3. Identify components 4. Plan evolution
Rules: Single responsibility, separation of concerns, loose coupling
Checklist: Components, interfaces, data flow, scalability, security
Decision Tree: Based on scale, team size, and requirements
Anti-Patterns: God objects, tight coupling, premature optimization
References: Clean Architecture, DDD, System Design Interview
```

### Design Patterns Skill

```
Purpose: Apply appropriate design patterns
Thinking Model: Patterns solve problems, not follow fashion
Workflow: 1. Identify problem 2. Find pattern 3. Apply pattern 4. Verify
Rules: Don't force patterns, prefer simple solutions, understand trade-offs
Checklist: Creational, structural, behavioral patterns
Decision Tree: Based on problem type and complexity
Anti-Patterns: Over-engineering, under-engineering, wrong pattern
References: Gang of Four, Head First Design Patterns
```

### Refactoring Skill

```
Purpose: Improve code without changing behavior
Thinking Model: Small steps, test-driven, incremental
Workflow: 1. Identify code smell 2. Plan refactoring 3. Implement 4. Test
Rules: Test before refactoring, small steps, commit frequently
Checklist: Code smells, refactoring techniques, test coverage
Decision Tree: Based on code smell type and risk level
Anti-Patterns: Big bang refactoring, no tests, no planning
References: Refactoring by Martin Fowler, Clean Code
```

### Domain-Driven Design Skill

```
Purpose: Model complex business domains
Thinking Model: Domain first, technology second
Workflow: 1. Explore domain 2. Identify bounded contexts 3. Model aggregates 4. Implement
Rules: Ubiquitous language, bounded contexts, aggregate roots
Checklist: Domain model, bounded contexts, aggregates, events
Decision Tree: Based on domain complexity and team expertise
Anti-Patterns: Anemic domain model, distributed monolith
References: Domain-Driven Design by Eric Evans
```

## Common Architecture Patterns

### Clean Architecture

```
Enterprise Business Rules (Entities)
    ↓
Application Business Rules (Use Cases)
    ↓
Interface Adapters (Controllers, Gateways)
    ↓
Frameworks & Drivers (Express, Prisma, React)
```

### Hexagonal Architecture

```
Application Core
    ↓
Ports (Input/Output interfaces)
    ↓
Adapters (HTTP, Database, External APIs)
```

### CQRS

```
Commands (Write) → Write Database
    ↓
Events → Read Database
    ↓
Queries (Read)
```

## References

- Clean Architecture by Robert C. Martin
- Domain-Driven Design by Eric Evans
- Patterns of Enterprise Application Architecture
- Building Microservices by Sam Newman
