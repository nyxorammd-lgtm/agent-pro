# CONTEXT_RULES

## Context Management Guide

---

## Purpose

Define context management rules for AI coding agents, including context window management, context inheritance, and context optimization. Context is the agent's working memory.

## Scope

All context management.

## Core Principles

1. **Context is limited** — Every token counts
2. **Relevant context only** — Don't waste tokens on irrelevant info
3. **Verify context freshness** — Context may be stale
4. **Prioritize by importance** — Critical info first
5. **Clean up regularly** — Remove irrelevant context

## Context Window

### Token Budget

```
Typical token budget:
├── System prompt: ~2000 tokens
├── Conversation history: ~8000 tokens
├── Tool results: ~4000 tokens
├── Available for response: ~4000 tokens
└── Total: ~18000 tokens

Optimization:
├── Compress verbose outputs
├── Summarize long results
├── Reference files, don't inline
└── Use structured output when possible
```

### Context Inheritance

```
Parent → Child (Subagent)
├── Full context: Child sees everything
├── State context: Child gets summaries
├── No context: Child starts fresh

When to use each:
├── Full: Evaluators, state writers
├── State: Background tasks
├── None: Independent research
```

### Context Compression

```
When context is full:
├── Summarize old messages
├── Drop irrelevant tool results
├── Keep recent messages
└── Preserve critical decisions

Compression triggers:
├── Approaching token limit
├── Context too large for response
├── Multiple large tool results
└── Long conversation history
```

## Context Rules

### Reading Files

```
Rules:
├── Read only what's needed
├── Use offset/limit for large files
├── Grep for specific content
├── Don't read entire large files
└── Verify before acting

Best practice:
├── Grep first to find relevant lines
├── Read around the match
├── Don't read entire files unless necessary
└── Use glob for file discovery
```

### Tool Results

```
Rules:
├── Summarize large results
├── Extract key information
├── Don't return raw output
├── Compress verbose results
└── Keep actionable information

Best practice:
├── Process results before returning
├── Extract relevant data
├── Format for readability
└── Drop irrelevant parts
```

### Conversation History

```
Rules:
├── Keep recent messages
├── Summarize older messages
├── Preserve decisions and context
├── Drop redundant information
└── Keep error messages

Best practice:
├── Reference earlier context
├── Don't repeat information
├── Build on existing context
└── Keep conversation focused
```

## Context Optimization

### File Operations

```
Read:
├── Use grep to find relevant content
├── Read specific lines, not entire files
├── Use glob for file discovery
└── Cache frequently accessed files

Edit:
├── Make targeted edits
├── Don't rewrite entire files
├── Preserve surrounding context
└── Verify edit succeeded

Write:
├── Write complete files
├── Use existing structure
├── Follow conventions
└── Verify write succeeded
```

### Search Operations

```
Grep:
├── Use specific patterns
├── Include file filters
├── Limit results
└── Process before returning

Glob:
├── Use specific patterns
├── Search in relevant directories
├── Sort by relevance
└── Filter results
```

### Parallel Operations

```
Rules:
├── Independent operations in parallel
├── Dependent operations sequentially
├── Don't duplicate work
├── Share results efficiently
└── Handle failures gracefully

Best practice:
├── Identify independent tasks
├── Spawn subagents for parallel work
├── Wait for results
├── Synthesize findings
└── Report combined results
```

## Common Mistakes

1. **Reading entire files** — Wastes tokens
2. **Not summarizing results** — Context overflow
3. **Repeating information** — Wastes tokens
4. **Not compressing** — Context too large
5. **Wrong context scope** — Too much or too little
6. **Stale context** — Acting on outdated info
7. **No context verification** — Wrong decisions
8. **Inefficient tool use** — Wasted context

## Anti-Patterns

1. **Context dumping** — Everything in context
2. **No summarization** — Raw results everywhere
3. **Redundant information** — Same info repeated
4. **Stale context** — Acting on old info
5. **Wrong priorities** — Important info buried
6. **No cleanup** — Context bloat
7. **Inefficient tools** — Wrong tool for job
8. **No verification** — Acting on assumptions

## References

- Token Budget Management
- Context Window Optimization
- Efficient Prompting
- Memory-Augmented Systems
