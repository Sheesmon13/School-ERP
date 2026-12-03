# School ERP SaaS Platform

A commercial, multi-tenant **School ERP SaaS** platform built with custom application code, designed initially for Indian educational institutions with architecture ready for international expansion.

## Project Objectives

- Deliver a scalable, secure, multi-tenant ERP platform with strict school-level data isolation.
- Develop the platform incrementally—phase by phase and module by module—with explicit verification and approval gates between phases.
- Provide a modern, high-craft SaaS user experience with light/dark themes, responsive layouts, glassmorphism surfaces, soft pastel accents, and blue/purple gradients.

## Proposed Technology Stack

- **Language & Tooling**: TypeScript, pnpm, Turborepo
- **Frontend**: Next.js, React, Tailwind CSS, shadcn/ui, Lucide React, Motion for React, Recharts
- **Backend**: NestJS
- **Data & Messaging**: PostgreSQL, Prisma ORM, Redis, BullMQ
- **Infrastructure & Source Control**: Docker, GitHub

## Repository Structure

```text
.
├── apps/             # Deployable applications (web frontend, API backend, workers) — future phases
├── packages/         # Shared internal packages (UI, types, config, utilities) — future phases
├── docs/             # Architecture, domain, API, security, and operational documentation
├── design/           # Design system specifications, UI/UX guidelines, wireframes
├── references/       # Domain references, regulatory/board notes, research artifacts
├── tests/            # Cross-app integration, E2E, and security/isolation test suites
├── infrastructure/   # Docker, CI/CD, and deployment configurations — future phases
├── AGENTS.md         # Workspace-level AI agent rules (Antigravity IDE)
├── PROJECT-STATUS.md # Current phase progress and environment status
├── TASKS.md          # Phase-by-phase task backlog and tracking
├── CHANGELOG.md      # Chronological log of project changes
└── .gitignore        # Git ignore rules
```

## Documentation Index

- [Project Overview](./docs/01-project-overview.md) — Vision, target market, multi-tenancy model, module map, stack rationale, and UI/UX direction
- [Workspace Security Precautions (`htdocs`)](./docs/02-htdocs-security-precautions.md) — Mandatory precautions for keeping the repository inside `C:\xampp2\htdocs\twm\School ERP Software` while running independently on Node.js
- [Software Requirements Specification (SRS)](./docs/02-SOFTWARE-REQUIREMENTS.md) — Comprehensive functional, non-functional, security, privacy, UI/UX, and traceability requirements across all 38 ERP modules
- [User Roles and Permissions (RBAC)](./docs/03-USER-ROLES-AND-PERMISSIONS.md) — Platform & school role definitions, 200 canonical permissions, 38-module permission matrix, multi-tenant access boundaries, approval workflows, and security acceptance criteria
- [Master Module Specifications Index](./docs/04-MODULE-SPECIFICATIONS-INDEX.md) — Mapping of all 38 ERP modules across 10 Phase 1.5 subphases (`1.5.1`–`1.5.10`; `1.5.1` and `1.5.2` complete in `docs/modules/`)
- [AGENTS.md](./AGENTS.md) — Workspace-level AI agent rules (Antigravity IDE)
- [PROJECT-STATUS.md](./PROJECT-STATUS.md) — Current phase progress and environment status
- [TASKS.md](./TASKS.md) — Phase-by-phase task backlog and tracking
- [CHANGELOG.md](./CHANGELOG.md) — Chronological log of project changes

## Development Workflow

This repository follows a strict, gated, phase-based workflow documented in [AGENTS.md](./AGENTS.md):

1. Only the explicitly assigned phase/task is executed.
2. Dependencies and destructive changes require explicit approval beforehand.
3. Every phase is verified and documented before requesting approval to advance.
4. The platform runs **independently via Node.js** (Next.js, NestJS, BullMQ)—never via Apache or XAMPP.

See [PROJECT-STATUS.md](./PROJECT-STATUS.md) for current progress and [TASKS.md](./TASKS.md) for the phase roadmap.
