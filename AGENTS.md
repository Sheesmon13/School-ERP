# Workspace AI Agent Rules — School ERP SaaS

> This file serves as the Antigravity IDE directory-based workspace rules file (`AGENTS.md`). It is automatically discovered at the repository root and remains active across the workspace and all subdirectories.

## 1. Project Identity & Objective

- **Project**: Commercial Multi-Tenant School ERP SaaS Platform
- **Initial Market**: Indian schools (with future international expansion)
- **Architecture Approach**: Custom, modular, multi-tenant SaaS built step by step, module by module.

## 2. Proposed Technology Stack

- **Language**: TypeScript
- **Monorepo & Package Management**: pnpm + Turborepo
- **Frontend**: Next.js, React, Tailwind CSS, shadcn/ui, Lucide React, Motion for React, Recharts
- **Backend**: NestJS
- **Database & ORM**: PostgreSQL + Prisma ORM
- **Caching & Background Jobs**: Redis + BullMQ
- **Infrastructure & Version Control**: Docker, GitHub

## 3. UI/UX Design Direction

- Premium modern SaaS interface featuring blue and purple gradients, glassmorphism, and soft pastel backgrounds.
- Modern dashboard cards, responsive layouts, smooth animations, and light/dark theme support.

## 4. Mandatory Development Rules

All AI agents and contributors operating in this workspace MUST strictly adhere to these rules:

1. **Incremental Delivery**: Never build the entire ERP in a single phase.
2. **Scoped Execution**: Complete only the explicitly assigned task for the current phase.
3. **Approval Gate**: Stop after completing the assigned task and wait for explicit user approval before starting the next task or phase.
4. **Clean Architecture**: Maintain modular, reusable, and scalable code.
5. **Strict Tenant Isolation**: Maintain strict school-level data isolation across all layers (API, application logic, database, cache, queues, and storage).
6. **Secure Coding**: Follow secure coding practices, input validation, least-privilege access control, and tenant boundary enforcement.
7. **Custom Code Only**: Do not use WordPress, no-code platforms, or prebuilt ERP templates.
8. **Zero Hardcoded Secrets**: Never hardcode passwords, credentials, tokens, or API keys.
9. **No Real PII**: Never use real student or parent information during development or testing.
10. **Documentation & Progress Tracking**: Maintain documentation and project progress (`PROJECT-STATUS.md`, `TASKS.md`, `CHANGELOG.md`, and `docs/`) after every completed task.
11. **No Unrelated Edits**: Never modify unrelated files outside the assigned task scope.
12. **Transparency**: Explain all errors, assumptions, risks, and incomplete requirements clearly.
13. **Dependency & Destructive Action Gate**: Request explicit user approval before installing dependencies or performing destructive operations.
14. **Verify Before Completion**: Test and review every implementation before marking it complete, reporting only directly observed results.

## 5. Phase-Based Workflow

1. Receive an explicitly assigned phase/task.
2. Verify prerequisites and workspace state.
3. Implement only the deliverables requested for that phase.
4. Verify and review all outputs.
5. Update `PROJECT-STATUS.md`, `TASKS.md`, and `CHANGELOG.md`.
6. Present a clear completion summary and wait for user approval before proceeding to the next phase.
