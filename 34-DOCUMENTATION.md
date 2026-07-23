# DOCUMENTATION

## Documentation Standards Guide

---

## Purpose

Define documentation standards for APIs, code, architecture, and processes. Documentation is the bridge between knowledge and team productivity.

## Scope

All documentation practices.

## Core Principles

1. **Documentation as code** — Version controlled, reviewed, tested
2. **Write for the reader** — Not the writer
3. **Keep it current** — Outdated docs are worse than no docs
4. **Progressive disclosure** — Start simple, add complexity as needed
5. **Searchable** — Findable when needed

## README Standards

### Project README Template

```markdown
# Project Name

Brief description of what this project does.

## Features
- Feature 1
- Feature 2
- Feature 3

## Quick Start

### Prerequisites
- Node.js 20+
- PostgreSQL 16+
- Redis 7+

### Installation
```bash
git clone https://github.com/org/project.git
cd project
npm install
cp .env.example .env
```

### Development
```bash
npm run dev
```

### Testing
```bash
npm test
```

### Deployment
```bash
npm run build
npm start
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

## API Documentation (OpenAPI)

```yaml
openapi: 3.0.0
info:
  title: User API
  version: 1.0.0
  description: API for managing users

paths:
  /users:
    get:
      summary: List users
      tags: [Users]
      parameters:
        - name: page
          in: query
          schema:
            type: integer
            default: 1
        - name: pageSize
          in: query
          schema:
            type: integer
            default: 20
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/UserList'

    post:
      summary: Create user
      tags: [Users]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateUserInput'
      responses:
        '201':
          description: Created
        '422':
          description: Validation error

components:
  schemas:
    User:
      type: object
      properties:
        id:
          type: string
        email:
          type: string
          format: email
        name:
          type: string
        createdAt:
          type: string
          format: date-time
```

## Architecture Decision Records (ADR)

```markdown
# ADR-001: Use PostgreSQL as Primary Database

## Status
Accepted

## Date
2024-01-15

## Context
We need a database for our application that supports:
- Complex queries
- ACID transactions
- JSON data
- Full-text search

## Decision
We will use PostgreSQL as our primary database.

## Consequences
### Positive
- ACID compliance
- Rich feature set
- Strong ecosystem
- Good TypeScript support (Prisma, Drizzle)

### Negative
- More complex than SQLite
- Requires separate server
- Steeper learning curve

## Alternatives Considered
- SQLite: Simpler but limited concurrency
- MongoDB: No ACID, less suitable for relational data
```

## Code Documentation

### JSDoc/TSDoc

```typescript
/**
 * Processes a user registration request.
 *
 * @param input - Validated registration data
 * @returns Created user with generated ID
 * @throws {ConflictError} If email already exists
 * @throws {ValidationError} If input is invalid
 *
 * @example
 * ```typescript
 * const user = await registerUser({
 *   email: 'john@example.com',
 *   name: 'John Doe',
 *   password: 'securePassword123',
 * });
 * ```
 */
async function registerUser(input: RegistrationInput): Promise<User> {
  // implementation
}
```

### Inline Comments

```typescript
// GOOD: Explains WHY
// We use a 30-second timeout because the legacy API
// occasionally takes up to 25s under load
const TIMEOUT = 30_000;

// BAD: Explains WHAT
// Set timeout to 30 seconds
const TIMEOUT = 30_000;

// GOOD: Explains non-obvious behavior
// Using Array.find() here because we expect only one match
// and want to return early without iterating the entire array
const item = items.find(i => i.id === targetId);
```

## Changelog

```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- New feature X

### Changed
- Updated feature Y

### Fixed
- Bug fix Z

## [1.2.0] - 2024-01-15

### Added
- OAuth login with Google
- Dark mode support

### Changed
- Improved error messages

### Fixed
- Login redirect bug
```

## Runbook

```markdown
# Runbook: Database Connection Issues

## Symptoms
- Application logs show "Connection refused"
- API responses are slow
- Health check fails

## Diagnosis
1. Check database status: `systemctl status postgresql`
2. Check connections: `SELECT count(*) FROM pg_stat_activity;`
3. Check disk space: `df -h /var/lib/postgresql`

## Resolution
1. Restart database: `systemctl restart postgresql`
2. Kill idle connections: `SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE state = 'idle';`
3. If disk full: `docker system prune -f`

## Prevention
- Monitor connection count
- Set up connection pooling
- Configure connection limits
```

## Common Mistakes

1. **No README** — Users don't know how to start
2. **Outdated documentation** — Misleads users
3. **No API docs** — API unusable without docs
4. **No architecture docs** — No one understands the system
5. **No runbooks** — Unclear how to respond to incidents
6. **No changelog** — Users don't know what changed
7. **No contributing guide** — Contributors don't know how to help
8. **No ADRs** — Decisions not documented

## Anti-Patterns

1. **Documentation as afterthought** — Written at the end
2. **Documentation without examples** — Hard to understand
3. **Documentation without updates** — Becomes outdated
4. **Documentation without review** — Contains errors
5. **Documentation without search** — Can't find anything
6. **Documentation without ownership** — No one maintains it
7. **Documentation overload** — Too much to read
8. **Documentation without feedback** — No improvement

## References

- MDN Writing Documentation
- Google Developer Documentation Style Guide
- Write the Docs
- API Documentation Best Practices
