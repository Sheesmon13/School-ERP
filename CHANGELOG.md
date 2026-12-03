# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Phase 1.5.2 — Admissions and Student Management (2026-12-03)

- Reconciled `docs/04-MODULE-SPECIFICATIONS-INDEX.md` (`v1.1`) from 6 subphases to the 10-subphase roadmap (`1.5.1`–`1.5.10`), mapping all 38 modules uniquely while preserving completed Phase 1.5.1 specifications (`MOD-01`–`MOD-06`) and documenting the `MOD-11` vs. `10-ATTENDANCE.md` identifier/path reconciliation.
- Added detailed Phase 1.5.2 module specifications (21 page specs, 11 form specs, 39 requirements, 18 acceptance test scenarios):
  - `docs/modules/07-ADMISSIONS.md` (`MOD-07`)
  - `docs/modules/08-STUDENTS.md` (`MOD-08`)
  - `docs/modules/09-PARENTS-AND-GUARDIANS.md` (`MOD-09`)
  - `docs/modules/10-ATTENDANCE.md` (`MOD-11`)
- Updated `README.md`, `PROJECT-STATUS.md`, `TASKS.md`, and `CHANGELOG.md` (marking only Phase 1.5.2 complete while overall Phase 1.5 remains in progress).

### Phase 1.5.1 — School Administration and Academic Foundation (2026-12-03)

- Added `docs/modules/` directory and master module index `docs/04-MODULE-SPECIFICATIONS-INDEX.md` (`MOD-INDEX-001`) mapping all 38 approved ERP modules uniquely across Phase 1.5 subphases (`1.5.1`–`1.5.6`).
- Added detailed Phase 1.5.1 module specifications (28 pages, 17 forms, 64 requirements, 24 acceptance test scenarios):
  - `docs/modules/01-SCHOOL-ADMINISTRATION.md` (`MOD-01`)
  - `docs/modules/02-MULTI-BRANCH-MANAGEMENT.md` (`MOD-02`)
  - `docs/modules/03-ACADEMIC-YEAR-MANAGEMENT.md` (`MOD-03`)
  - `docs/modules/04-CLASSES-AND-SECTIONS.md` (`MOD-04`)
  - `docs/modules/05-SUBJECTS.md` (`MOD-05`)
  - `docs/modules/06-TIMETABLE.md` (`MOD-06`)
- Updated `README.md`, `PROJECT-STATUS.md`, `TASKS.md`, and `CHANGELOG.md` (keeping overall Phase 1.5 open and marking only Phase 1.5.1 complete).

### Phase 1.4 — User Roles and Permissions (2026-12-03)

- Added `docs/03-USER-ROLES-AND-PERMISSIONS.md` (`RBAC-SERP-001`) defining 9 Platform-level roles (`PLT-001`..`PLT-009`), 41 School-level roles (`SCH-001`..`SCH-041`), overlap analysis and recommendation for 16 default seed roles + 25 catalog templates + custom roles, 200 unique canonical permissions across 21 standard actions, full permission matrices covering Public/Auth/Onboarding/Platform and all 38 ERP modules, multi-tenant/contextual boundaries, 20 maker-checker approval workflows (`APPR-001`..`020`), 15 sensitive data masking specifications, MFA/session/subscription access controls, conceptual enforcement architecture, 11 RBAC UI screen specifications, 20 security acceptance test scenarios (`TC-RBAC-001`..`020`), and MVP prioritization.
- Updated `PROJECT-STATUS.md` to record Docker Desktop WSL 2 / Windows virtualization startup issue as an outstanding infrastructure prerequisite.
- Updated `README.md`, `TASKS.md`, and `CHANGELOG.md` for Phase 1.4 completion.

### Phase 1.3 — Software Requirements Specification (2026-12-03)

- Added `docs/02-SOFTWARE-REQUIREMENTS.md` (`SRS-SERP-001`, 264 documented requirements and critical business rules) covering Public SaaS Website, Authentication & Identity, 12-Step School Onboarding, Multi-Tenancy, Platform Super Admin, all 38 School ERP Modules, Common Application Requirements, 15 Role-Based Dashboards, SaaS Subscriptions, External Integrations, 18 Non-Functional Requirement categories, 23 Security & Privacy controls, UI/UX design specifications (`#2563EB`, `#4338CA`, `#7C3AED`, `#9333EA`, `#C026D3`; `Plus Jakarta Sans` + `Inter`), 17 Critical Business Rules, MoSCoW prioritization, MVP sequencing, and Requirements Traceability Matrix.
- Updated `README.md` documentation index to include `docs/02-SOFTWARE-REQUIREMENTS.md`.
- Updated `PROJECT-STATUS.md` and `TASKS.md` for Phase 1.3 completion.

### Phase 1.2 — Project Overview (2026-12-03)

- Added `docs/01-project-overview.md` defining executive vision, Indian K–12 target market and international expansion strategy, multi-tenant isolation model, primary personas, high-level module map, approved technology stack rationale, independent Node.js runtime model, and blue-purple gradient/glassmorphism UI/UX direction.
- Added `docs/02-htdocs-security-precautions.md` documenting mandatory security precautions for retaining the project at `C:\xampp2\htdocs\twm\School ERP Software` without Apache/XAMPP execution.
- Updated `README.md` with documentation links and runtime policy.
- Updated `PROJECT-STATUS.md` and `TASKS.md` for Phase 1.2 completion.

### Phase 1.1 — Workspace Setup (2026-12-03)

- Added initial monorepo folder structure: `docs/`, `references/`, `design/`, `apps/`, `packages/`, `tests/`, `infrastructure/`.
- Added `AGENTS.md` to configure Antigravity IDE workspace-level rules, development workflow, security constraints, and project objectives.
- Added `README.md`, `PROJECT-STATUS.md`, `TASKS.md`, `CHANGELOG.md`, and `.gitignore`.
- Verified local development tooling and recorded environment status and workspace security considerations.
