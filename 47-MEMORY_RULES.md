# MEMORY_RULES

## Memory Management Guide

---

## Purpose

Define memory management rules for AI coding agents, including session memory, project memory, and global memory. Memory is the agent's long-term knowledge.

## Scope

All memory management.

## Core Principles

1. **Memory is context** — Better memory = better decisions
2. **Verify before acting** — Memory may be stale
3. **Update strategically** — Don't pollute memory
4. **Scope appropriately** — Session vs project vs global
5. **Clean up regularly** — Remove outdated information

## Memory Types

### Session Memory

```
Purpose: Current conversation context
Lifetime: Single session
Location: /memory/sessions/<session-id>/
Content:
├── checkpoint.md — Structured state
├── notes.md — Free-form entries
└── tasks/<id>/progress.md — Task progress

Rules:
├── Written by checkpoint-writer only
├── Updated at checkpoint events
├── Readable by all agents
└── Cleaned up after session
```

### Project Memory

```
Purpose: Cross-session project knowledge
Lifetime: Project lifetime
Location: /memory/projects/<project-id>/MEMORY.md
Content:
├── Project context
├── Architecture decisions
├── Durable knowledge
└── Rules and conventions

Rules:
├── Updated by primary agent
├── Contains durable information
├── Verified before acting
└── Cleaned up periodically
```

### Global Memory

```
Purpose: User-level preferences
Lifetime: Permanent
Location: /memory/global/MEMORY.md
Content:
├── User preferences
├── Cross-project feedback
└── Personal settings

Rules:
├── User-controlled
├── Applied to all projects
├── Respected by all agents
└── Never deleted without user consent
```

## Memory Operations

### Search

```
When to search:
├── Before acting on past knowledge
├── When asked about past decisions
├── When encountering familiar patterns
└── When verifying assumptions

How to search:
├── Use memory tool with specific queries
├── Prefer 1-3 distinctive terms
├── Verify before acting on results
└── Fall back to history if needed
```

### Write

```
When to write:
├── User states a durable rule
├── Architecture decision made
├── Discovered durable knowledge
└── Important learning

What to write:
├── Project context and rules
├── Architecture decisions
├── Durable cross-session facts
└── Important learnings

What NOT to write:
├── Temporary state
├── Task-specific details
├── Sensitive information
└── Anything easily derived
```

### Update

```
When to update:
├── Information has changed
├── Decision was reversed
├── New context overrides old
└── Correction needed

How to update:
├── Edit existing entries
├── Add context for changes
├── Preserve history when useful
└── Mark as updated
```

## Memory Hygiene

### Stale Memory

```
Signs of stale memory:
├── Actions based on memory fail
├── Information contradicts current state
├── Context has changed significantly
└── Memory is older than expected

Handling stale memory:
├── Verify before acting
├── Update if incorrect
├── Delete if obsolete
└── Note in session notes
```

### Memory Conflicts

```
When memories conflict:
├── Most recent wins
├── Project-specific wins over global
├── Verified wins over unverified
└── Ask user if unclear
```

### Cleanup

```
Periodic cleanup:
├── Remove outdated entries
├── Consolidate related entries
├── Archive old sessions
└── Verify project memory

Triggers for cleanup:
├── Project milestone reached
├── Major architecture change
├── Team changes
└── Quarterly review
```

## Common Mistakes

1. **Not searching memory** — Missing context
2. **Acting on stale memory** — Wrong decisions
3. **Polluting memory** — Too much noise
4. **Not updating memory** — Outdated information
5. **Wrong memory scope** — Session vs project confusion
6. **Trusting memory blindly** — Not verifying
7. **Not cleaning up** — Memory bloat
8. **Sensitive data in memory** — Security risk

## Anti-Patterns

1. **Memory as primary source** — Verify first
2. **Writing everything** — Noise drowns signal
3. **Never updating** — Stale information
4. **Ignoring conflicts** — Wrong decisions
5. **No cleanup** — Memory bloat
6. **Sensitive data** — Security risk
7. **No verification** — Acting on assumptions
8. **Wrong scope** — Memory in wrong location

## References

- MiMoCode Memory System
- Knowledge Management
- Memory-Augmented Neural Networks
- Cognitive Load Theory
