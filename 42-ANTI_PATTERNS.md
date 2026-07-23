# ANTI_PATTERNS

## Anti-Patterns Catalog

---

## Purpose

Catalog common anti-patterns at code, architecture, process, and team levels. Recognizing anti-patterns is the first step to avoiding them.

## Scope

All anti-patterns in software development.

## Core Principles

1. **Recognize patterns** — Anti-patterns look like solutions
2. **Understand why** — Anti-patterns solve the wrong problem
3. **Fix root causes** — Don't just treat symptoms
4. **Prevent recurrence** — Update processes and tools
5. **Learn from mistakes** — Share anti-pattern knowledge

## Code-Level Anti-Patterns

### God Object

```
Symptoms:
├── Class does too many things
├── Class has too many methods
├── Class has too many responsibilities
└── Changes require modifying many methods

Impact:
├── Hard to understand
├── Hard to test
├── Hard to maintain
└── Hard to reuse

Solution:
├── Single Responsibility Principle
├── Extract classes
├── Use composition
└── Apply Interface Segregation
```

### Spaghetti Code

```
Symptoms:
├── No clear structure
├── Tightly coupled code
├── Deep nesting
├── No separation of concerns

Impact:
├── Hard to understand
├── Hard to modify
├── Hard to test
└── Hard to debug

Solution:
├── Clean Code principles
├── Separation of concerns
├── Small functions
└── Clear naming
```

### Magic Numbers

```
Symptoms:
├── Hardcoded numbers in code
├── No explanation for values
├── Numbers repeated in multiple places
└── No named constants

Impact:
├── Hard to understand
├── Hard to modify
├── Error-prone
└── No context

Solution:
├── Named constants
├── Configuration files
├── Environment variables
└── Documentation
```

### Copy-Paste Code

```
Symptoms:
├── Duplicated code blocks
├── Similar functions
├── Repeated patterns
└── No abstraction

Impact:
├── Bug fixes in multiple places
├── Inconsistent behavior
├── Hard to maintain
└── Code bloat

Solution:
├── Extract functions
├── Create shared utilities
├── Use inheritance/composition
└── Apply DRY principle
```

## Architecture Anti-Patterns

### Big Ball of Mud

```
Symptoms:
├── No clear architecture
├── No separation of concerns
├── Everything depends on everything
└── No module boundaries

Impact:
├── Hard to understand
├── Hard to modify
├── Hard to test
└── Hard to scale

Solution:
├── Define clear boundaries
├── Apply architectural patterns
├── Use dependency injection
└── Create module structure
```

### Golden Hammer

```
Symptoms:
├── Using one tool for everything
├── "If all you have is a hammer..."
├── No consideration of alternatives
└── Forced fit

Impact:
├── Suboptimal solutions
├── Missed opportunities
├── Technical debt
└── Poor performance

Solution:
├── Evaluate alternatives
├── Use right tool for job
├── Consider trade-offs
└── Stay objective
```

### Resume-Driven Development

```
Symptoms:
├── Choosing tech for career growth
├── Over-engineering
├── Unnecessary complexity
└── Fashion over function

Impact:
├── Maintenance burden
├── Team confusion
├── Project delays
└── Technical debt

Solution:
├── Choose boring technology
├── Optimize for team
├── Consider maintenance
└── Focus on value
```

### Distributed Monolith

```
Symptoms:
├── Microservices with tight coupling
├── Services can't deploy independently
├── Changes require multiple services
└── Distributed transactions

Impact:
├── Deployment complexity
├── Performance overhead
├── Reliability issues
└── Scaling difficulties

Solution:
├── Loose coupling
├── API contracts
├── Event-driven architecture
└── Service boundaries
```

## Process Anti-Patterns

### Analysis Paralysis

```
Symptoms:
├── Overthinking decisions
├── Endless research
├── No action
└── Fear of making mistakes

Impact:
├── Missed deadlines
├── Lost opportunities
├── Team frustration
└── Project delays

Solution:
├── Set decision deadlines
├── Make reversible decisions quickly
├── Accept imperfect decisions
└── Learn from mistakes
```

### Cowboy Coding

```
Symptoms:
├── No standards
├── No code review
├── No testing
├── No documentation

Impact:
├── Inconsistent code
├── Many bugs
├── Hard to maintain
├── Knowledge silos

Solution:
├── Establish standards
├── Implement code review
├── Write tests
├── Document decisions
```

### Premature Optimization

```
Symptoms:
├── Optimizing before measuring
├── Over-engineering
├── Adding complexity for performance
└── Ignoring readability

Impact:
├── Unnecessary complexity
├── Hard to maintain
├── May not improve performance
└── Missed real optimizations

Solution:
├── Measure first
├── Profile before optimizing
├── Optimize hot paths
└── Balance readability and performance
```

## Team Anti-Patterns

### Hero Culture

```
Symptoms:
├── One person saves the day
├── Knowledge not shared
├── Bus factor of 1
├── Burnout risk

Impact:
├── Single point of failure
├── Knowledge loss
├── Team dependency
└── Sustainability issues

Solution:
├── Share knowledge
├── Pair programming
├── Document processes
├── Cross-training
```

### Blame Culture

```
Symptoms:
├── Finding who's fault
├── Fear of making mistakes
├── Hiding errors
└── No learning from failures

Impact:
├── Low morale
├── Hidden issues
├── No improvement
└── Team dysfunction

Solution:
├── Blameless post-mortems
├── Focus on systems, not people
├── Learn from failures
├── Psychological safety
```

## Common Mistakes

1. **Not recognizing anti-patterns** — They look like solutions
2. **Ignoring anti-patterns** — "It works for now"
3. **Not fixing root causes** — Treating symptoms
4. **Not learning from mistakes** — Repeating anti-patterns
5. **Not sharing knowledge** — Team doesn't benefit
6. **Not updating processes** — Anti-patterns recur
7. **Not measuring impact** — Can't prioritize fixes
8. **Not celebrating fixes** — No positive reinforcement

## Anti-Patterns

1. **Denial** — "We don't have that problem"
2. **Blame** — "It's their fault"
3. **Ignore** — "It's not that bad"
4. **Over-engineer** — "We might need it later"
5. **Under-engineer** — "It's good enough"
6. **Copy without understanding** — "This worked for them"
7. **Avoid challenges** — "Let's not touch that"
8. **Skip learning** — "We don't have time"

## References

- AntiPatterns by William Brown et al.
- Refactoring by Martin Fowler
- Clean Code by Robert C. Martin
- The Pragmatic Programmer
