# Documentation Skills

## Documentation Skills Collection

---

## Purpose

Provide specialized skills for documentation including API docs, architecture docs, and runbooks.

## Skills

### API Documentation Skill

```
Purpose: Document APIs effectively
Thinking Model: API docs are the contract with consumers
Workflow: 1. Design API 2. Document endpoints 3. Add examples 4. Maintain
Rules: OpenAPI specification, examples, versioning
Checklist: Endpoints, parameters, responses, examples, versioning
Decision Task: Based on API complexity and consumer needs
Anti-Patterns: No docs, outdated docs, no examples
References: OpenAPI Specification, Swagger Documentation
```

### Architecture Documentation Skill

```
Purpose: Document architectural decisions
Thinking Model: Architecture docs explain why, not just what
Workflow: 1. Make decision 2. Document ADR 3. Update docs 4. Share
Rules: ADR format, clear rationale, alternatives considered
Checklist: Context, decision, consequences, alternatives
Decision Task: Based on decision complexity and impact
Anti-Patterns: No documentation, outdated docs, no rationale
References: ADR Templates, Architecture Documentation
```

### Runbook Skill

```
Purpose: Create operational runbooks
Thinking Model: Runbooks are for 3am incidents
Workflow: 1. Identify scenarios 2. Write procedures 3. Test 4. Maintain
Rules: Clear steps, expected outputs, rollback procedures
Checklist: Symptoms, diagnosis, resolution, prevention
Decision Task: Based on incident frequency and severity
Anti-Patterns: No runbooks, outdated runbooks, unclear steps
References: SRE Runbook Best Practices
```

### Changelog Skill

```
Purpose: Maintain meaningful changelogs
Thinking Model: Changelogs help users understand what changed
Workflow: 1. Document changes 2. Categorize 3. Version 4. Publish
Rules: Keep a Changelog format, semantic versioning
Checklist: Added, changed, fixed, deprecated, removed, security
Decision Task: Based on change significance and user impact
Anti-Patterns: No changelog, unclear changes, no versioning
References: Keep a Changelog, Semantic Versioning
```

## Common Documentation Patterns

### README Template

```markdown
# Project Name

Brief description.

## Features
- Feature 1
- Feature 2

## Quick Start
```bash
npm install
npm run dev
```

## Architecture
[Link to architecture docs]

## API Reference
[Link to API docs]

## Contributing
[Link to contributing guide]

## License
MIT
```

### ADR Template

```markdown
# ADR-001: [Title]

## Status
Accepted

## Date
YYYY-MM-DD

## Context
[What is the issue we're seeing?]

## Decision
[What is the change we're proposing?]

## Consequences
### Positive
- [Positive outcome 1]

### Negative
- [Negative outcome 1]

## Alternatives Considered
- [Alternative 1]: [Why rejected]
```

### Runbook Template

```markdown
# Runbook: [Incident Type]

## Symptoms
- [Symptom 1]
- [Symptom 2]

## Diagnosis
1. [Step 1]
2. [Step 2]

## Resolution
1. [Step 1]
2. [Step 2]

## Prevention
- [Prevention measure 1]
```

## References

- MDN Writing Documentation
- Google Developer Documentation Style Guide
- Write the Docs
- API Documentation Best Practices
