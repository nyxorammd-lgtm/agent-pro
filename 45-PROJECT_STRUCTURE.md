# PROJECT_STRUCTURE

## Project Structure Guide

---

## Purpose

Define project structure patterns, directory organization, and file naming conventions. Good structure makes codebases navigable and maintainable.

## Scope

All project structure decisions.

## Core Principles

1. **Consistency** — Same patterns across all projects
2. **Discoverability** — Easy to find what you need
3. **Scalability** — Structure grows with the project
4. **Separation of concerns** — Clear boundaries
5. **Convention over configuration** — Less decisions to make

## Full-Stack Project Structure

```
project/
├── apps/
│   ├── web/                    # Next.js frontend
│   │   ├── app/                # App router pages
│   │   │   ├── (auth)/         # Auth route group
│   │   │   ├── (dashboard)/    # Dashboard route group
│   │   │   ├── api/            # API routes
│   │   │   ├── layout.tsx      # Root layout
│   │   │   └── page.tsx        # Home page
│   │   ├── components/         # React components
│   │   │   ├── ui/             # UI primitives
│   │   │   ├── forms/          # Form components
│   │   │   └── layouts/        # Layout components
│   │   ├── hooks/              # Custom hooks
│   │   ├── lib/                # Utilities
│   │   ├── styles/             # Global styles
│   │   ├── types/              # TypeScript types
│   │   ├── public/             # Static assets
│   │   ├── next.config.js      # Next.js config
│   │   ├── tailwind.config.ts  # Tailwind config
│   │   └── package.json
│   │
│   └── api/                    # Backend API
│       ├── src/
│       │   ├── modules/        # Feature modules
│       │   │   ├── auth/       # Auth module
│       │   │   ├── users/      # Users module
│       │   │   └── orders/     # Orders module
│       │   ├── common/         # Shared utilities
│       │   ├── config/         # Configuration
│       │   ├── database/       # Database setup
│       │   ├── middleware/     # Express/Fastify middleware
│       │   └── main.ts         # Entry point
│       ├── prisma/
│       │   ├── schema.prisma   # Database schema
│       │   └── migrations/     # Database migrations
│       └── package.json
│
├── packages/
│   ├── ui/                     # Shared UI components
│   │   ├── src/
│   │   │   ├── button/
│   │   │   ├── card/
│   │   │   └── input/
│   │   └── package.json
│   ├── utils/                  # Shared utilities
│   │   ├── src/
│   │   │   ├── date.ts
│   │   │   ├── validation.ts
│   │   │   └── cn.ts
│   │   └── package.json
│   ├── types/                  # Shared types
│   │   ├── src/
│   │   │   ├── user.ts
│   │   │   └── order.ts
│   │   └── package.json
│   └── config/                 # Shared configuration
│       ├── eslint/
│       ├── tsconfig/
│       └── package.json
│
├── docs/                       # Documentation
│   ├── architecture/
│   ├── api/
│   └── guides/
│
├── scripts/                    # Build/deploy scripts
│   ├── deploy.sh
│   └── seed.ts
│
├── .github/                    # GitHub config
│   ├── workflows/
│   └── PULL_REQUEST_TEMPLATE.md
│
├── docker/                     # Docker configs
│   ├── Dockerfile
│   └── docker-compose.yml
│
├── package.json                # Root package.json
├── turbo.json                  # Turborepo config
├── tsconfig.json               # Root TypeScript config
├── .env.example                # Environment variables template
├── .gitignore
└── README.md
```

## File Naming Conventions

```
Components: PascalCase
├── UserCard.tsx
├── LoginForm.tsx
└── DashboardLayout.tsx

Hooks: camelCase with 'use' prefix
├── useUser.ts
├── useDebounce.ts
└── useLocalStorage.ts

Utilities: camelCase
├── formatDate.ts
├── validateEmail.ts
└── cn.ts

Types: PascalCase
├── User.ts
├── Order.ts
└── ApiResponse.ts

Tests: source name + .test
├── UserCard.test.tsx
├── formatDate.test.ts
└── api.test.ts

Config: camelCase
├── next.config.js
├── tailwind.config.ts
└── vite.config.ts
```

## Module Pattern

```
modules/
├── user/
│   ├── user.controller.ts      # HTTP handlers
│   ├── user.service.ts         # Business logic
│   ├── user.repository.ts      # Data access
│   ├── user.model.ts           # Data models
│   ├── user.types.ts           # TypeScript types
│   ├── user.validation.ts      # Input validation
│   ├── user.routes.ts          # Route definitions
│   ├── user.test.ts            # Unit tests
│   └── user.integration.test.ts # Integration tests
```

## Common Mistakes

1. **Flat structure** — Everything in root directory
2. **No feature grouping** — Related files scattered
3. **Mixed naming conventions** — Inconsistent names
4. **No clear boundaries** — Everything depends on everything
5. **Too deep nesting** — Hard to navigate
6. **Too flat** — Hard to find related files
7. **No documentation** — Structure not explained
8. **No consistency** — Different patterns per project

## Anti-Patterns

1. **God folder** — One folder with everything
2. **Feature envy** — Files in wrong module
3. **Circular dependencies** — Modules depend on each other
4. **No barrel exports** — Hard to import
5. **Mixed concerns** — Business logic in controllers
6. **No separation** — UI and logic mixed
7. **Over-abstraction** — Too many layers
8. **Under-abstraction** — Everything in one file

## References

- Next.js Project Structure
- NestJS Architecture
- Clean Architecture by Robert C. Martin
- Domain-Driven Design by Eric Evans
