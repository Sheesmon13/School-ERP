# Project Overview — Multi-Tenant School ERP SaaS Platform

**Document Version**: 1.0  
**Phase**: Phase 1.2 — Project Overview  
**Last Updated**: 2026-12-03  

---

## 1. Executive Summary & Vision

The **School ERP SaaS Platform** is a commercial, cloud-ready, multi-tenant software-as-a-service system built entirely with custom application code. It unifies academic, administrative, financial, and communication workflows for educational institutions into a single cohesive platform while enforcing strict school-level data isolation.

Rather than adapting generic ERP templates or monolithic single-school software, the platform is engineered from the ground up as a modular TypeScript monorepo delivered incrementally across gated development phases.

---

## 2. Target Market & Expansion Strategy

### 2.1 Initial Market: Indian Schools

Phase 1 capabilities are tailored specifically for Indian K–12 institutions (CBSE, ICSE, State Boards, and school trusts/groups):

- **Academic Calendar**: Support for Indian academic sessions (typically April–March) alongside configurable term/semester structures.
- **Board & Grading Alignment**: Flexible class/section hierarchies, Scholastic/Co-Scholastic evaluation, and customizable report cards.
- **Financial & Regulatory Readiness**: INR (`₹`) currency formatting, Indian numbering system support (`lakhs`/`crores` display options where applicable), fee receipts, concessions/scholarships, and GST-aware SaaS billing.
- **Communication Channels**: Architecture prepared for SMS, email, WhatsApp-style alert integrations, and push/portal notifications.

### 2.2 Future International Expansion

Core abstractions are designed so international expansion requires configuration and localization rather than architectural rewrites:

- **Multi-Currency & Multi-Timezone**: Per-tenant timezone, locale, date format, and currency configuration stored at the school/organization level.
- **Configurable Academic Models**: Support for diverse academic calendars (e.g., September–June, January–December) and grading scales.
- **Localization & Compliance**: Internationalization (`i18n`)-ready UI strings and extensible compliance/data-residency boundaries.

---

## 3. Core SaaS & Multi-Tenancy Model

### 3.1 Multi-Tenant Architecture Principles

- **Logical Tenant Boundary**: Every school (tenant) has a unique immutable `tenantId` / `schoolId`. All tenant-owned records—students, staff, classes, attendance, exams, fees, notifications, and audit logs—are strictly scoped to their tenant.
- **Defense-in-Depth Isolation**: Tenant boundaries are enforced at every layer:
  1. **Routing & Request Context**: Subdomain/custom-domain or authenticated tenant context resolution.
  2. **API & Service Layer**: Guards, middleware, and authorization policies validate both user role and tenant ownership on every request.
  3. **Database Layer**: Tenant-scoped Prisma access patterns and PostgreSQL isolation safeguards (including row-level/query-level enforcement strategies evaluated in architecture design).
  4. **Cache, Queue & Storage**: Tenant-prefixed Redis keys, tenant-tagged BullMQ job payloads, and tenant-partitioned object storage paths.

### 3.2 Primary User Personas

- **SaaS Platform Super Admin**: Manages tenant onboarding, subscription plans, feature flags, platform health, and billing.
- **School Management / Principal**: Oversees institutional KPIs, approvals, academic performance, and financial summaries.
- **School Administrator / Office Staff**: Manages admissions, student/staff records, timetables, and daily operations.
- **Teachers / Faculty**: Records attendance, manages classwork/assignments, enters exam marks, and communicates with parents.
- **Accountant / Finance Officer**: Configures fee structures, collects payments, generates receipts, and tracks defaulters.
- **Parents & Students**: Views attendance, timetables, fee dues/receipts, report cards, and school announcements.

---

## 4. High-Level Module Map

> Detailed functional and non-functional specifications for each module will be defined in **Phase 1.3 — Software Requirements Specification**.

1. **Platform & Tenant Control Plane**: Tenant provisioning, school configuration, subscription tiers, feature entitlements, and platform audit logs.
2. **Identity, Authentication & RBAC**: Secure authentication, session/token lifecycle, granular role-based permissions, and tenant-scoped access control.
3. **Student Information System (SIS)**: Inquiries, admissions, student profiles, guardian relationships, document tracking, promotions, and transfer certificates.
4. **Academics & Timetable**: Academic years, classes, sections, subjects, teacher allocations, and class timetables.
5. **Attendance Management**: Daily and period-wise student attendance, leave requests, and automated absence alerts.
6. **Examinations & Grading**: Exam schedules, marks entry, grade calculation rules, and downloadable report cards.
7. **Fee Management & Finance**: Fee heads, installment plans, concessions/fines, online/offline payment recording, receipts, and financial summaries.
8. **Communication & Portals**: Notice board, targeted announcements, parent/student dashboards, and asynchronous notification delivery.
9. **Operational Extensions (Modular Roadmap)**: Staff HR & attendance, payroll, library management, transport tracking, and inventory/hostel modules.

---

## 5. Approved Technology Stack

| Layer | Technology | Architectural Role |
| :--- | :--- | :--- |
| **Language** | TypeScript | Unified strict static typing across frontend, backend, and shared packages |
| **Monorepo** | pnpm + Turborepo | Fast workspace dependency management, task caching, and build pipelines |
| **Frontend** | Next.js + React | App Router web applications (SaaS portal, school admin, teacher/parent portals) |
| **Styling & UI** | Tailwind CSS + shadcn/ui + Lucide React | Accessible, themeable component system with consistent iconography |
| **Motion & Charts** | Motion for React + Recharts | Smooth micro-interactions, page transitions, and responsive analytics visualizations |
| **Backend API** | NestJS | Modular, DI-driven REST/API architecture with guards, pipes, and interceptors |
| **Database & ORM** | PostgreSQL + Prisma ORM | ACID relational persistence, schema migrations, and type-safe data access |
| **Cache & Queues** | Redis + BullMQ | High-speed caching, rate limiting, and reliable background job processing |
| **Infra & VCS** | Docker + GitHub | Reproducible service environments, containerization, and CI/CD workflows |

### Runtime Execution Model

The ERP runs **independently using Node.js** (Next.js frontend server, NestJS API server, and BullMQ workers) backed by PostgreSQL and Redis. It does **not** run on Apache, PHP, or XAMPP—even while the source repository remains stored in its current workspace directory.

---

## 6. UI/UX Design Direction

The platform targets a **premium, modern SaaS aesthetic** that feels calm, trustworthy, and effortless for daily school operations:

- **Color & Surface System**: Signature **blue and purple gradients** for primary brand accents, active navigation highlights, and hero/KPI focal points, balanced with **soft pastel backgrounds** for status badges, empty states, and metric cards.
- **Glassmorphism & Depth**: Subtle translucent glassmorphic panels (`backdrop-blur`), crisp hairline borders, and layered elevation for modals, drawers, and floating toolbars without sacrificing legibility.
- **Dashboard & Data Clarity**: Modern card-based layouts, clean typography, scannable tables, and interactive Recharts analytics for attendance trends, fee collections, and academic metrics.
- **Motion & Responsiveness**: Purposeful, smooth transitions powered by Motion for React, paired with responsive layouts across desktop, tablet, and mobile viewports.
- **Light & Dark Themes**: First-class dual-theme support with high contrast and WCAG-conscious readability in both modes.

---

## 7. Governance & Phase-Based Delivery

All work adheres strictly to the 14 mandatory rules in [AGENTS.md](../AGENTS.md):

- Incremental, phase-by-phase delivery with explicit user approval gates between phases.
- Strict school-level tenant isolation and OWASP-aligned secure coding practices.
- Zero hardcoded secrets and strictly synthetic test data (no real student/parent PII).
- Continuous tracking in [PROJECT-STATUS.md](../PROJECT-STATUS.md), [TASKS.md](../TASKS.md), and [CHANGELOG.md](../CHANGELOG.md).

### Phase 1 Roadmap

- **Phase 1.1 — Workspace Setup** *(Completed & Approved)*
- **Phase 1.2 — Project Overview** *(Current Phase)*
- **Phase 1.3 — Software Requirements Specification** *(Next — Pending Approval)*
