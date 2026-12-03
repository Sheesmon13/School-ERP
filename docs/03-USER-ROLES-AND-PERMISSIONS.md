# User Roles and Permissions Specification (RBAC + Contextual Access Control)

**Document ID**: RBAC-SERP-001  
**Version**: 1.0  
**Phase**: Phase 1.4 — User Roles and Permissions  
**Status**: Complete (Pending User Approval)  
**Last Updated**: 2026-12-03  
**Traceability Baseline**: [docs/02-SOFTWARE-REQUIREMENTS.md](./02-SOFTWARE-REQUIREMENTS.md) (`SRS-SERP-001`)  
**Workspace Location**: `C:\xampp2\htdocs\twm\School ERP Software` *(Retained per approved environment constraint; independent Node.js runtime)*

---

## 1. Purpose, Scope, Principles & SRS Reconciliation

### 1.1 Purpose & Scope

This document defines the complete **Role-Based Access Control (RBAC)** and **Contextual Attribute-Based Access Control (ABAC)** specification for the commercial Multi-Tenant School ERP SaaS platform. It governs:

- **9 Platform-Level Roles** (SaaS operator & support governance)
- **41 School-Level Roles** across Management, Academic, Finance, HR, Operations, and Portal users
- **Custom School Roles**, multi-role memberships, temporary/delegated grants, expiration, and revocation
- **Canonical Permission Naming & Dictionary** covering Platform, Public/Auth/Onboarding, and all **38 School ERP Modules**
- **Multi-Tenant & Contextual Boundaries** (Platform, School, Branch, Academic Year, Department, Class, Section, Subject, Record)
- **Maker-Checker Approval Workflows**, **Sensitive Data Masking**, **Session/MFA Policies**, **Subscription Entitlement Interaction**, **Conceptual Enforcement Architecture**, and **Security Acceptance Criteria**.

### 1.2 Foundational Access Control Principles

1. **Deny by Default (`NFR-SEC-003`)**: Every user, role, endpoint, and background job starts with zero access. Access is granted only via explicit permission + valid contextual scope + active subscription entitlement.
2. **Least Privilege**: Default roles contain the minimum permissions required for job duties. Destructive permissions (`.delete`, `.restore`, `.audit` export, cross-branch overrides) are omitted from default operational roles.
3. **Separation of Duties (SoD)**: Sensitive workflows (admissions conversion, fee concessions, refunds, expense approvals, payroll approval, exam result publishing, role escalation, break-glass support) prohibit unchecked self-approval.
4. **Server-Authoritative Enforcement**: Hiding UI menus/buttons is strictly a UX convenience. NestJS guards, service-layer policies, and database/storage/cache layers independently verify every request using server-verified session claims—never trusting client-supplied `schoolId`, `branchId`, `roleId`, or permissions.
5. **Strict Multi-Tenant Isolation (`FR-MT-004`, `NFR-SEC-001`)**: Permissions from School A never combine with or leak into School B.

### 1.3 SRS Reconciliation, Role Overlaps & Recommendations

Reviewing the 9 Platform roles and 41 School roles against `docs/02-SOFTWARE-REQUIREMENTS.md` (`SRS-SERP-001`) identifies the following structural alignments and overlaps (reported transparently rather than silently altering approved SRS requirements):

1. **Dashboard Alignment (`FR-DASH-001`..`FR-DASH-015`)**:
   - The SRS specifies 15 dashboard types (`FR-DASH-001` Platform Super Admin, `FR-DASH-002`..`014` core school/portal roles, and `FR-DASH-015` "Other Authorized Staff Dashboard").
   - Rather than creating 50 hard-coded dashboard layouts, the **9 Platform roles** share permission-filtered views of the Platform Console (`FR-DASH-001`), and specialized School roles (e.g., `Exam Coordinator`, `Admission Manager`, `Payroll Manager`, `Inventory Manager`, `IT Administrator`, `Communication Manager`, `Department Head`) resolve cleanly via `FR-DASH-015` adaptive permission-driven widgets.
2. **Identified Functional Overlaps in School-Level Roles**:
   - `Parent` vs. `Guardian`: Identical portal read/payment structure in most Indian schools; separated only when legal custody, primary fee-payer, or emergency-pickup permissions differ.
   - `Fee Collection Executive` vs. `Cashier`: Both collect fees; `Cashier` is strictly limited to counter receipting (cash/cheque/UPI), whereas `Fee Collection Executive` also manages defaulter follow-ups and reminders.
   - `Receptionist` vs. `Front Office Executive`: Frequently merged in small/mid-size schools (`RECEPTIONIST` recommended as default seed; `FRONT_OFFICE_EXEC` available as template).
   - `Examination Coordinator` vs. `Vice Principal` / `Academic Coordinator`, and `School Administrator` vs. `IT Administrator`: Often dual-hatted in smaller institutions via multiple role assignment (`FR-AUTH-016` / Section 10).
   - `Driver` vs. `Transport Attendant`: Share minimal route/stop roster visibility; differentiated only if schools track attendant check-in checklists separately.
3. **Recommended Default Seed Set vs. Full Catalog**:
   - To avoid overwhelming school admins with 41 roles on Day 1 while preserving full flexibility, new schools should auto-seed **16 Essential Default System Roles** (`SCHOOL_OWNER`, `SCHOOL_ADMIN`, `BRANCH_ADMIN`, `PRINCIPAL`, `VICE_PRINCIPAL`, `CLASS_TEACHER`, `SUBJECT_TEACHER`, `ACCOUNTANT`, `HR_MANAGER`, `LIBRARIAN`, `TRANSPORT_MANAGER`, `HOSTEL_MANAGER`, `RECEPTIONIST`, `STAFF_MEMBER`, `PARENT`, `STUDENT`) and offer the remaining **25 Specialized Role Templates** (`DEPARTMENT_HEAD`, `ACADEMIC_COORDINATOR`, `SUBSTITUTE_TEACHER`, `EXAM_COORDINATOR`, `EXAM_STAFF`, `ADMISSION_MANAGER`, `ADMISSION_EXECUTIVE`, `ATTENDANCE_COORDINATOR`, `FINANCE_MANAGER`, `FEE_COLLECTION_EXEC`, `CASHIER`, `PAYROLL_MANAGER`, `FINANCE_AUDITOR`, `HR_EXECUTIVE`, `LIBRARY_ASSISTANT`, `DRIVER`, `TRANSPORT_ATTENDANT`, `HOSTEL_WARDEN`, `INVENTORY_MANAGER`, `STOREKEEPER`, `FRONT_OFFICE_EXEC`, `SECURITY_STAFF`, `IT_ADMIN`, `COMMUNICATION_MANAGER`, `GUARDIAN`) as one-click installable templates alongside Custom Roles (`FR-RBAC-001`). *(Pending User Approval in Section 16.)*

---

## 2. Contextual Access Control Model (RBAC + Scope)

Every authorization decision evaluates the tuple:
`(Actor, Role(s), ActionPermission, TenantContext, ContextualScopes, SubscriptionEntitlement, PolicyConstraints)`

| Context Layer | Identifier / Scope Key | Enforcement Rule |
| :--- | :--- | :--- |
| **Platform** | `scopeType = PLATFORM` | Accessible only to active Platform roles (`PLT-*`); MFA mandatory; zero default access to tenant student/finance tables. |
| **School Organization** | `schoolId` | Mandatory non-null tenant boundary for all school roles (`SCH-*`); cross-school access strictly impossible (`FR-MT-004`). |
| **Branch** | `branchIds[]` / `ALL_BRANCHES` | Restricts staff/operations to assigned campus(es); `SCHOOL_OWNER` & `SCHOOL_ADMIN` may hold `ALL_BRANCHES`. |
| **Academic Year** | `academicYearId` + `yearStatus` | Closed/archived years enforce read-only access unless explicit `academics.year.override` + audit reason is used (`BR-002`). |
| **Department** | `departmentId[]` | Scopes `DEPARTMENT_HEAD` and departmental workflows (e.g., Science Dept, Primary Wing) to assigned departments. |
| **Class / Section / Subject** | `classIds[]`, `sectionIds[]`, `subjectIds[]` | Scopes `CLASS_TEACHER` (assigned class-sections), `SUBJECT_TEACHER` (assigned class-section-subjects), and `SUBSTITUTE_TEACHER` (time-boxed slot assignments). |
| **Operational Entity** | `routeIds[]`, `hostelIds[]`, `libraryBranchIds[]` | Scopes `DRIVER`/`TRANSPORT_ATTENDANT` to assigned bus routes and `HOSTEL_WARDEN` to assigned hostel buildings/wings. |
| **Individual Record** | `linkedStudentIds[]`, `selfUserId`, `selfStaffId` | Scopes `PARENT`/`GUARDIAN` strictly to verified linked children; `STUDENT` to own record; `STAFF_MEMBER` to own HR/payslip/leave records. |
| **Temporal / Delegation** | `effectiveFrom`, `expiresAt`, `delegatedBy`, `revokedAt` | Temporary/delegated grants auto-expire at `expiresAt` and terminate immediately upon `revokedAt` (`Section 8`). |

---

## 3. Platform-Level User Roles (`PLT-*` — 9 Roles)

> **Platform Isolation Mandate**: No Platform role automatically receives unrestricted browsing of student, parent, staff, or school financial records. Any troubleshooting access to a school's workspace requires `FR-SA-018` Break-Glass Support Access (active support ticket + written justification + time-boxed expiry + immutable audit log + school owner notification).

### 3.1 Platform Role Specifications

#### `PLT-001` — Platform Super Admin
- **Purpose**: Highest-authority SaaS operator responsible for platform governance, emergency recovery, security oversight, and final platform configuration.
- **Responsibilities**: Manage platform administrators, approve/suspend schools, configure global settings, oversee system health/backups, authorize break-glass support policies, review high-severity incidents.
- **Accessible Modules**: All Platform Control Plane modules (`FR-SA-001`..`FR-SA-018`); tenant modules **only** via justified time-boxed break-glass (`FR-SA-018`).
- **Dashboard Access**: Full Platform Command Dashboard (`FR-DASH-001`).
- **Allowed Permissions**: `platform.*` (excluding editing/deleting immutable `platform.audit.logs`).
- **Restricted Actions**: Cannot edit/delete immutable audit logs; cannot access tenant data silently without `FR-SA-018` justification & audit trail; cannot bypass own MFA.
- **Data Visibility**: Platform metadata, aggregated KPIs, tenant status/quotas, platform billing/audit logs; tenant PII masked by default.
- **Approval Authority**: Final approver for school activation/suspension, platform config changes, break-glass policy overrides, and Platform Admin provisioning.
- **Role Assignment Authority**: Can assign/revoke all `PLT-002`..`PLT-009` roles; creating/removing another `PLT-001` requires dual-approval or break-glass CLI/owner verification.
- **Security Requirements**: **Mandatory TOTP MFA** (`NFR-SEC-005`), strict short idle timeout (e.g., 15–30 min), step-up reauthentication for role/suspension/config changes, dedicated IP/anomaly alerting.
- **Account Creation & Suspension**: Provisioned via protected bootstrap/CLI or dual-approved Super Admin workflow; never publicly registrable.
- **Dependencies**: `FR-AUTH-008`, `FR-SA-001`..`018`, `NFR-SEC-015`.
- **Acceptance Criteria**: Cannot view school student list without active `FR-SA-018` ticket session; cannot delete audit logs.

#### `PLT-002` — Platform Administrator
- **Purpose**: Day-to-day SaaS operations manager handling school onboarding reviews, tenant lifecycle, plans, and platform announcements.
- **Responsibilities**: Review/approve new schools (`FR-SA-003`), manage tenant status, configure plans/features, publish platform announcements, oversee support escalations.
- **Accessible Modules**: School Management, Onboarding Approvals, Plan/Feature Config, Announcements, Support Tickets, Usage Monitoring, Platform Metadata Reports.
- **Dashboard Access**: `FR-DASH-001` (Operations & Tenant Overview widgets; sensitive security/billing admin actions scoped per grant).
- **Allowed Permissions**: `platform.schools.view`, `platform.schools.approve`, `platform.schools.suspend`, `platform.plans.manage`, `platform.features.manage`, `platform.announcements.manage`, `platform.tickets.manage`, `platform.usage.view`.
- **Restricted Actions**: Cannot create/modify `PLT-001`, `PLT-007`, or `PLT-008` roles; cannot alter global encryption/security policies; cannot access raw tenant PII without `FR-SA-018`; cannot issue financial refunds unless also assigned Billing Manager.
- **Data Visibility**: Tenant profiles, onboarding verification metadata, subscription tiers, usage counters; zero student/parent/staff PII.
- **Approval Authority**: School onboarding approval (`FR-SA-003`), non-emergency school suspension (with reason), feature flag overrides.
- **Role Assignment Authority**: May assign `PLT-003`, `PLT-004` only if explicitly granted `platform.roles.assign_support`; cannot escalate to `PLT-001`/`PLT-007`.
- **Security Requirements**: **Mandatory MFA**, step-up reauthentication for school suspension, full audit logging.
- **Acceptance Criteria**: Blocked (`403`) from modifying security policies or assigning `PLT-001`/`PLT-007`.

#### `PLT-003` — Platform Support Manager
- **Purpose**: Leads SaaS customer support operations, ticket SLA routing, and authorized troubleshooting escalations.
- **Responsibilities**: Triage/assign support tickets, manage knowledge base/Help Center, review and approve/initiate time-boxed support access requests (`FR-SA-018`), monitor tenant onboarding stalls.
- **Accessible Modules**: Support Tickets (`FR-SA-011`), Help Center/Blog CMS, School Directory (metadata only), Onboarding Status, Audited Support Access (`FR-SA-018`).
- **Dashboard Access**: `FR-DASH-001` (Support Queue, Ticket SLA, Onboarding Funnel widgets).
- **Allowed Permissions**: `platform.tickets.view`, `platform.tickets.manage`, `platform.tickets.assign`, `platform.schools.view`, `platform.helpcenter.manage`, `platform.support_access.request`, `platform.support_access.approve` (subject to school owner consent/ticket rule).
- **Restricted Actions**: Cannot alter subscription pricing, process refunds, suspend schools, change platform security settings, or view tenant data outside an active audited `FR-SA-018` session.
- **Data Visibility**: Ticket threads, school metadata (name, plan, branch count), onboarding step status; tenant records strictly read-only during active time-boxed ticket session.
- **Approval Authority**: Approves support ticket escalations and support-tier break-glass requests where permitted by policy.
- **Role Assignment Authority**: None (cannot assign/modify platform roles).
- **Security Requirements**: **Mandatory MFA**, mandatory ticket ID + justification for `FR-SA-018`, automatic 15–30 min expiry on support sessions.
- **Acceptance Criteria**: Support access immediately terminates on expiry or ticket closure; school owner receives automated audit notice.

#### `PLT-004` — Platform Support Executive
- **Purpose**: Frontline SaaS support agent resolving school admin queries, onboarding assistance, and L1/L2 troubleshooting.
- **Responsibilities**: Respond to tickets and demo/contact enquiries, guide school admins via documentation, request (never self-approve) read-only diagnostic access when ticket requires.
- **Accessible Modules**: Support Tickets, Lead Enquiries, School Metadata (read-only), Help Center (read/draft).
- **Dashboard Access**: `FR-DASH-001` (Assigned Tickets & Enquiry Queue widgets only).
- **Allowed Permissions**: `platform.tickets.view`, `platform.tickets.reply`, `platform.leads.view`, `platform.schools.view`, `platform.support_access.request`.
- **Restricted Actions**: Cannot self-approve break-glass access; cannot export school data; cannot approve/suspend schools; cannot modify plans, billing, or platform settings.
- **Data Visibility**: Assigned tickets and basic school profile metadata; zero access to student/parent/payroll/fee data without manager + ticket authorization.
- **Approval Authority**: None.
- **Role Assignment Authority**: None.
- **Security Requirements**: **Mandatory MFA**, session idle lock, all ticket views & diagnostic requests logged.
- **Acceptance Criteria**: Self-approving own `FR-SA-018` access request fails (`403 SoD Violation`).

#### `PLT-005` — Platform Billing Manager
- **Purpose**: Owns SaaS commercial billing operations: plan pricing templates, tenant subscriptions, GST/tax configuration, refunds, and dunning.
- **Responsibilities**: Configure SaaS plans (`FR-SA-006`), approve trial extensions/custom plan overrides, manage tax rules (`FR-SUB-016`), approve SaaS subscription refunds/credit notes, oversee MRR/ARR & failed payments.
- **Accessible Modules**: Plan Management, Subscription Management, Platform Revenue, Payment History, Tax Config, Invoices & Credit Notes.
- **Dashboard Access**: `FR-DASH-001` (Revenue, MRR/ARR, Churn, Failed Renewals, Billing Disputes widgets).
- **Allowed Permissions**: `platform.plans.manage`, `platform.subscriptions.view`, `platform.subscriptions.update`, `platform.invoices.view`, `platform.invoices.credit_note`, `platform.refunds.approve`, `platform.revenue.view`, `platform.tax.configure`.
- **Restricted Actions**: Cannot access school-level student fee ledgers or student/parent records; cannot modify platform security/RBAC; cannot delete invoices (`FR-SUB-015`).
- **Data Visibility**: SaaS school billing profiles (GSTIN, billing contact), SaaS subscription invoices, payment gateway refs, MRR analytics.
- **Approval Authority**: Trial extensions, subscription overrides, SaaS refund/credit notes (within configured limit; high-value dual-approved with `PLT-001`).
- **Role Assignment Authority**: None.
- **Security Requirements**: **Mandatory MFA**, step-up auth for refund approvals and plan pricing changes, immutable billing audit trail.
- **Acceptance Criteria**: Cannot read a school's internal student fee receipts; cannot edit a finalized SaaS invoice (must issue Credit Note).

#### `PLT-006` — Platform Finance Executive
- **Purpose**: Handles day-to-day SaaS billing reconciliation, invoice verification, GST reporting, and failed-payment follow-up.
- **Responsibilities**: Reconcile SaaS subscription gateway payouts, prepare GST/revenue exports, initiate (not approve) SaaS refund/credit-note requests, assist schools with billing invoice queries.
- **Accessible Modules**: Payment History, SaaS Invoices, Revenue Reports, Usage/Billing Tickets (billing category).
- **Dashboard Access**: `FR-DASH-001` (SaaS Collections, Pending Reconciliations, Failed Payments widgets).
- **Allowed Permissions**: `platform.invoices.view`, `platform.invoices.export`, `platform.payments.view`, `platform.payments.reconcile`, `platform.refunds.request`, `platform.revenue.view`.
- **Restricted Actions**: Cannot approve own refund/credit-note requests; cannot alter plan prices or tax rules; cannot suspend schools; cannot view school-internal student/staff records.
- **Data Visibility**: SaaS subscription transactions and tax invoice metadata only.
- **Approval Authority**: None (maker only; `PLT-005` is checker).
- **Role Assignment Authority**: None.
- **Security Requirements**: **Mandatory MFA**, export actions watermarked & logged.
- **Acceptance Criteria**: `platform.refunds.approve` denied (`403`); financial exports logged in `FR-SA-014`.

#### `PLT-007` — Platform Security Administrator
- **Purpose**: Governs platform cybersecurity posture, anomaly monitoring, rate-limit/IP blocks, MFA enforcement policies, and incident response.
- **Responsibilities**: Monitor failed logins/cross-tenant alerts (`FR-SA-015`), manage IP/account security locks, enforce MFA/password policies, review break-glass logs, coordinate incident containment (`NFR-SEC-022`).
- **Accessible Modules**: Security Monitoring, Platform Audit Logs, Active Sessions/Locks, Auth Security Policies, Incident Response Controls.
- **Dashboard Access**: `FR-DASH-001` (Security Alerts, Brute-Force/Lockouts, Break-Glass Activity, Token Revocations widgets).
- **Allowed Permissions**: `platform.security.view`, `platform.security.manage`, `platform.sessions.revoke`, `platform.accounts.lock`, `platform.audit.view`, `platform.security_policy.configure`.
- **Restricted Actions**: Cannot edit/delete audit logs; cannot alter SaaS billing/revenue/plans; cannot read tenant student/academic/finance records unless explicitly part of dual-authorized incident containment.
- **Data Visibility**: Redacted security telemetry (IP, actor ID, tenant ID, event type, risk score); never sees plaintext passwords, OTPs, or secrets.
- **Approval Authority**: Security lockouts, emergency session revocations, security policy updates.
- **Role Assignment Authority**: None (separation between security monitor and RBAC admin, unless dual-controlled).
- **Security Requirements**: **Mandatory MFA + Step-up Reauth** on policy/lock actions, short session TTL.
- **Acceptance Criteria**: Can force-revoke compromised sessions globally; cannot alter or purge any audit log record.

#### `PLT-008` — Platform Auditor
- **Purpose**: Independent, strictly read-only compliance and security auditor verifying governance, financial integrity, and tenant isolation adherence.
- **Responsibilities**: Inspect platform audit logs, subscription invoice ledgers, break-glass access justifications, backup verification logs, and compliance reports.
- **Accessible Modules**: Audit Logs (`FR-SA-014`), Security Logs (read-only), Payment/Invoice History (read-only), Backup Monitoring (`FR-SA-017` metadata), Compliance Exports.
- **Dashboard Access**: `FR-DASH-001` (Audit Summary, Compliance & Backup Verification widgets — strictly read-only).
- **Allowed Permissions**: `platform.audit.view`, `platform.audit.export`, `platform.security.view`, `platform.invoices.view`, `platform.backups.view`, `platform.schools.view`.
- **Restricted Actions**: **Zero write/create/update/delete/approve permissions** across entire platform; cannot initiate break-glass tenant browsing; cannot modify any setting or record.
- **Data Visibility**: Audit trails, compliance metadata, SaaS invoice records; student/parent/staff PII redacted/masked.
- **Approval Authority**: None (independent oversight).
- **Role Assignment Authority**: None.
- **Security Requirements**: **Mandatory MFA**, read-only enforcement at API & DB guard level, audit export actions themselves audited.
- **Acceptance Criteria**: Every POST/PUT/PATCH/DELETE mutation endpoint returns `403 Forbidden` for `PLT-008`.

#### `PLT-009` — Platform Technical Operations Administrator
- **Purpose**: Infrastructure, reliability, and DevOps administrator overseeing system health, BullMQ queues, cache/DB telemetry, and backup/DR verification.
- **Responsibilities**: Monitor API/DB/Redis/worker health (`FR-SA-016`), inspect Dead-Letter Queues and safely retry failed system jobs, verify automated backups and DR drills (`FR-SA-017`).
- **Accessible Modules**: System Health, Queue/Job Monitor, Backup Monitoring, Technical Diagnostics (redacted logs).
- **Dashboard Access**: `FR-DASH-001` (System Uptime, API Latency, Queue Depth/DLQ, Backup Status widgets).
- **Allowed Permissions**: `platform.health.view`, `platform.queues.view`, `platform.queues.retry`, `platform.backups.view`, `platform.backups.trigger`, `platform.logs.view_redacted`.
- **Restricted Actions**: Cannot browse school student/parent/finance data; cannot edit SaaS plans/invoices; cannot assign user roles; cannot disable audit logging or security controls; cannot view unredacted PII/secrets in logs.
- **Data Visibility**: Infrastructure metrics, anonymized job IDs/error codes, backup checksums & timestamps; zero tenant PII.
- **Approval Authority**: Maintenance window scheduling and failed-job retry operations.
- **Role Assignment Authority**: None.
- **Security Requirements**: **Mandatory MFA**, PII-redacted log enforcement (`NFR-LOG-001`), backup trigger audited.
- **Acceptance Criteria**: Can inspect queue health and retry DLQ jobs without viewing tenant student/fee payloads or modifying RBAC/billing.

---

## 4. School-Level User Roles (`SCH-*` — 41 Roles)

> Note: Every school role operates strictly inside a single active `schoolId` (`FR-MT-004`). Roles marked `[Default Seed]` are provisioned automatically during school onboarding; roles marked `[Catalog Template]` can be enabled in one click from Role Management (`FR-RBAC-001`).

### 4.1 Management & Administration (7 Roles)

| Role ID & Key | Name & Category | Description & Responsibilities | Creation & Assignment Authority | Dashboards & Accessible Modules | Allowed vs. Restricted Permissions | Data Scope, Reporting, Export & Sensitive Access | Approval, Suspension, Dependencies & Acceptance Criteria |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SCH-001** (`SCHOOL_OWNER`) `[Default Seed]` | **School Owner** — Management & Administration | Top institutional authority owning the school tenant, subscription, multi-branch governance, and final executive approvals. **Responsibilities**: Onboarding, branch creation, billing/plan changes, appointing School Admins/Principals, final financial/audit oversight. | **Creation**: Public owner registration (`FR-AUTH-001`) or SaaS-verified ownership transfer. **Assigns**: Can assign/revoke any school role `SCH-002`..`SCH-041`. | **Dashboard**: `FR-DASH-002` (Owner). **Modules**: All subscribed school modules (`1`–`38`). | **Allowed**: All school permissions within active subscription (excluding modifying immutable audit logs or bypassing maker-checker where school enables strict SoD). **Restricted**: Cannot access Platform Super Admin or other schools; cannot delete immutable audit logs (`BR-016`). | **Scope**: Whole `schoolId`, all branches, all years. **Reports/Exports**: All school reports & owner archive exports (`FR-BCK-001`). **Sensitive**: Full authorized tenant visibility (excluding auth passwords/hashes/OTPs). | **Approval**: Final authority for branches, high-value refunds/concessions, payroll, subscription changes. **Suspension**: Suspended only by Platform Super Admin/billing lock or verified co-owner transfer (sole owner protected from accidental self-deletion). **Deps**: `FR-ONB-*`, `FR-BIL-001`. **AC**: Sole owner cannot delete own role; cross-tenant blocked `403`. |
| **SCH-002** (`SCHOOL_ADMIN`) `[Default Seed]` | **School Administrator** — Management & Administration | Central administrative operator managing school setup, admissions, students, staff invites, roles (within delegation limits), and daily operations. **Responsibilities**: Configure school/years/classes, manage users/roles, oversee admissions, certificates, communication, and settings. | **Creation**: Invited by `SCHOOL_OWNER` (`FR-AUTH-013`). **Assigns**: Can assign `SCH-003`..`SCH-041` (cannot modify/revoke `SCHOOL_OWNER` or escalate beyond own permissions). | **Dashboard**: `FR-DASH-003` (School Admin). **Modules**: `1`–`15`, `21`–`32`, `34`–`37` (Finance/Payroll/Billing only if explicitly granted). | **Allowed**: `school.*`, `branches.*`, `academic_years.*`, `admissions.*`, `students.*`, `parents.*`, `staff.*`, `classes.*`, `subjects.*`, `roles.manage` (non-owner), `settings.configure`, `audit.view`. **Restricted**: Cannot change SaaS billing/cancel subscription unless delegated; cannot modify/delete `SCHOOL_OWNER` or audit logs; payroll/bank details hidden by default unless Finance/HR granted. | **Scope**: Assigned `schoolId` + assigned branches (`ALL_BRANCHES` by default if multi-branch admin). **Reports/Exports**: Operational, student, attendance, admission exports (logged). **Sensitive**: Student/parent PII & docs; staff salaries masked unless HR/Payroll granted. | **Approval**: Admissions, student transfers/TC, staff invites, routine role assignments. **Suspension**: Suspended immediately by `SCHOOL_OWNER` (or Platform Admin). **Deps**: `FR-RBAC-001`, `FR-SCH-001`. **AC**: Attempting to edit `SCHOOL_OWNER` permissions fails `403`. |
| **SCH-003** (`BRANCH_ADMIN`) `[Default Seed]` | **Branch Administrator** — Management & Administration | Campus-level administrator managing day-to-day operations for one or more assigned school branches. **Responsibilities**: Oversee branch admissions, student enrollments, branch staff, timetable, attendance, front office, and campus operations. | **Creation**: Invited by `SCHOOL_OWNER` or `SCHOOL_ADMIN`. **Assigns**: Branch-scoped operational/academic roles (`SCH-006`..`041`) strictly within assigned `branchIds[]` (if granted `roles.assign_branch`). | **Dashboard**: `FR-DASH-003` (Branch-scoped). **Modules**: Core branch modules (`3`–`15`, `21`–`32`, `34`–`35` scoped to branch). | **Allowed**: Branch-scoped `admissions.*`, `students.*`, `staff.view/update`, `attendance.*`, `timetable.*`, `certificates.*`, `communication.*`, `reports.view`. **Restricted**: Cannot access unassigned branches; cannot alter school-wide subscription/billing, global branding, or other branches' roles. | **Scope**: Assigned `branchIds[]` only within `schoolId`. **Reports/Exports**: Branch-scoped exports only. **Sensitive**: Branch student/parent PII; cross-branch records & school-wide payroll hidden. | **Approval**: Branch admissions, branch attendance corrections, branch TC requests (per school policy). **Suspension**: By `SCHOOL_OWNER` or `SCHOOL_ADMIN`. **Deps**: `FR-MT-005`, `FR-BRN-001`. **AC**: Querying Branch B record from Branch A context returns `403`/`404`. |
| **SCH-004** (`PRINCIPAL`) `[Default Seed]` | **Principal** — Management & Administration | Chief academic and institutional leader overseeing academic quality, discipline, exam result approvals, faculty oversight, and institutional approvals. **Responsibilities**: Approve exam results/report cards, approve attendance corrections, sign/approve TCs, review teacher/student performance, broadcast official circulars. | **Creation**: Invited by `SCHOOL_OWNER` or `SCHOOL_ADMIN`. **Assigns**: Can recommend/assign academic roles if granted; cannot alter Owner/System roles. | **Dashboard**: `FR-DASH-004` (Principal). **Modules**: `1`, `3`–`15`, `19`, `27`–`32`, `34`, `37` (read-only finance summary). | **Allowed**: `students.view`, `staff.view`, `attendance.view/approve`, `exams.results.approve`, `exams.results.publish`, `grades.view/publish`, `certificates.approve`, `communication.publish`, `hr.leave.approve`, `reports.view/export`. **Restricted**: Cannot alter SaaS billing/subscriptions; cannot issue/void fee receipts or alter bank accounts; cannot edit audit logs. | **Scope**: Assigned `branchIds[]` (or whole school). **Reports/Exports**: Academic, attendance, exam, HR summary exports. **Sensitive**: Academic & student medical/disciplinary records visible; direct fee receipt manipulation & raw auth credentials blocked. | **Approval**: Exam results (`BR-007`), report card publication, attendance overrides (`BR-006`), staff leaves, fee concession approvals (if configured), TC approvals. **Suspension**: By `SCHOOL_OWNER`/`SCHOOL_ADMIN`. **Deps**: `FR-EXM-001`, `FR-DASH-004`. **AC**: Can approve/publish submitted marks; cannot post manual fee payments. |
| **SCH-005** (`VICE_PRINCIPAL`) `[Default Seed]` | **Vice Principal** — Management & Administration | Deputy academic leader driving daily timetable execution, substitutions, curriculum pacing, discipline, and operational academic coordination. **Responsibilities**: Manage timetables & daily teacher substitutions, review lesson plans/homework, monitor attendance completion, verify exam schedules before Principal approval. | **Creation**: Invited by `SCHOOL_OWNER` / `SCHOOL_ADMIN`. **Assigns**: None by default. | **Dashboard**: `FR-DASH-005` (Vice Principal). **Modules**: `4`–`15`, `27`–`31`, `32` (academic docs). | **Allowed**: `students.view`, `classes.manage`, `subjects.manage`, `timetable.manage`, `curriculum.view/approve`, `homework.view`, `attendance.view/correct`, `exams.verify`, `communication.create`. **Restricted**: Cannot publish final locked exam results if school reserves final publish for Principal; cannot access payroll, bank details, accounting, or RBAC admin. | **Scope**: Assigned `branchIds[]`, active/selected academic years. **Reports/Exports**: Academic & attendance exports (no financial/salary exports). **Sensitive**: Student academic/attendance details; salaries, bank accounts, and fee refunds hidden. | **Approval**: Timetable substitutions, curriculum reviews, exam marks verification (`SUBMITTED -> VERIFIED`). **Suspension**: By `SCHOOL_OWNER`/`SCHOOL_ADMIN`/`PRINCIPAL` (if authorized). **Deps**: `FR-TT-001`, `FR-DASH-005`. **AC**: Can verify exam marks (`VERIFIED`) without bypassing Principal final `PUBLISHED` gate. |
| **SCH-006** (`ACADEMIC_COORDINATOR`) `[Catalog Template]` | **Academic Coordinator** — Management & Administration | Coordinates curriculum, syllabus progress, timetable planning, homework quality, and academic assessments for assigned wings/grades. **Responsibilities**: Plan curriculum units, coordinate subject teachers, track syllabus completion, review assessment blueprints. | **Creation**: Invited by `SCHOOL_ADMIN` / `SCHOOL_OWNER`. **Assigns**: None. | **Dashboard**: `FR-DASH-015` (Academic Coordination widgets). **Modules**: `8`–`15`, `28`–`31` (academic scope). | **Allowed**: `classes.view`, `subjects.view/update`, `timetable.view/update`, `curriculum.manage`, `homework.view`, `exams.view`, `grades.view`, `reports.academic.view`. **Restricted**: Cannot publish final report cards, modify student admissions/withdrawals, access fees/payroll/HR salaries, or edit RBAC. | **Scope**: Assigned branch(es) & assigned classes/wings. **Reports/Exports**: Academic & syllabus progress reports only. **Sensitive**: Student academic performance within scope; financial, medical, and staff salary fields hidden. | **Approval**: Lesson plan/curriculum reviews. **Suspension**: By `SCHOOL_ADMIN`/`SCHOOL_OWNER`. **Deps**: `FR-CUR-001`, `FR-TT-001`. **AC**: Cannot view fee ledgers or unassigned classes. |
| **SCH-007** (`DEPARTMENT_HEAD`) `[Catalog Template]` | **Department Head (HOD)** — Management & Administration | Leads a specific academic department (e.g., Mathematics, Science, Languages) across assigned classes/branch. **Responsibilities**: Review department teachers' lesson plans & homework, verify subject exam marks, coordinate subject allocations. | **Creation**: Invited/assigned by `SCHOOL_ADMIN` / `PRINCIPAL`. **Assigns**: None. | **Dashboard**: `FR-DASH-015` (Department widgets). **Modules**: `7` (dept staff list), `10`–`15`, `31` (dept academic reports). | **Allowed**: `subjects.view`, `curriculum.view/approve` (dept), `homework.view` (dept), `exams.marks.verify` (dept subjects), `reports.academic.view` (dept). **Restricted**: Cannot access other departments' marks moderation, student fees, HR salaries, or school settings. | **Scope**: Assigned `branchId` + `departmentId` + mapped `subjectIds[]`. **Reports/Exports**: Department subject analytics only. **Sensitive**: Department subject marks; staff salaries and parent financial records blocked. | **Approval**: Department lesson plans & department-level marks verification. **Suspension**: By `SCHOOL_ADMIN`/`SCHOOL_OWNER`. **Deps**: `FR-SBJ-001`, `FR-CUR-001`. **AC**: Science HOD cannot verify or view confidential draft marks of Humanities subjects. |

### 4.2 Academic Department (8 Roles)

| Role ID & Key | Name & Category | Description & Responsibilities | Creation & Assignment Authority | Dashboards & Accessible Modules | Allowed vs. Restricted Permissions | Data Scope, Reporting, Export & Sensitive Access | Approval, Suspension, Dependencies & Acceptance Criteria |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SCH-008** (`CLASS_TEACHER`) `[Default Seed]` | **Class Teacher** — Academic Department | Primary homeroom teacher responsible for an assigned class-section's daily attendance, pastoral care, homework, marks compilation, and parent communication. **Responsibilities**: Mark daily attendance, communicate with class parents, review class-section student profiles, enter/compile class marks & co-scholastic remarks, recommend leave/promotion. | **Creation**: Invited by `SCHOOL_ADMIN` / `HR_MANAGER` (`FR-AUTH-013`). **Assigns**: None. | **Dashboard**: `FR-DASH-006` (Teacher). **Modules**: `5`–`6` (assigned class read), `8`, `11`–`15`, `28`–`30`, `31` (class reports). | **Allowed**: `students.view` (own class), `parents.view` (contact for own class), `attendance.view/mark/correct` (within cutoff), `homework.manage`, `exams.marks.enter/submit`, `grades.remarks.update`, `communication.send` (own class parents). **Restricted**: Cannot access unassigned class-sections; cannot publish final report cards unilaterally; cannot edit attendance past cutoff without approval; cannot view fees/payroll/salaries. | **Scope**: Assigned `branchId`, `academicYearId`, and assigned `classId`/`sectionId` (+ taught `subjectIds`). **Reports/Exports**: Own class attendance & marksheet draft print/export (no bulk school-wide PII export). **Sensitive**: Emergency contacts for assigned class; medical flags (allergy/alert summary only if permitted); ID docs, salaries, and fee ledgers masked/blocked. | **Approval**: Student leave requests for own class (if enabled), draft marks submission (`DRAFT -> SUBMITTED`). **Suspension**: Immediate on resignation/suspension via `SCHOOL_ADMIN`/`HR_MANAGER`. **Deps**: `FR-CLS-001`, `FR-ATT-001`. **AC**: Querying student in Grade 5B by Grade 5A Class Teacher returns `403`. |
| **SCH-009** (`SUBJECT_TEACHER`) `[Default Seed]` | **Subject Teacher** — Academic Department | Faculty teaching specific subject(s) across assigned class-sections. **Responsibilities**: View own timetable, manage lesson plans & subject homework, mark period attendance (if enabled), enter subject exam marks. | **Creation**: Invited by `SCHOOL_ADMIN` / `HR_MANAGER`. **Assigns**: None. | **Dashboard**: `FR-DASH-006` (Teacher). **Modules**: `8` (period attendance), `11`–`15`, `28`–`30` (class notices). | **Allowed**: `students.list` (minimal roster for assigned class-sections), `timetable.view` (own), `curriculum.manage` (own subjects), `homework.manage` (own subjects), `attendance.mark` (assigned periods), `exams.marks.enter` (own subjects). **Restricted**: Cannot enter marks for unassigned subjects; cannot view full student family/ID/financial documents; cannot publish results or export bulk student contact lists. | **Scope**: Assigned `branchId`, `academicYearId`, mapped `(classId, sectionId, subjectId)` pairs only. **Reports/Exports**: Own subject marksheet draft only. **Sensitive**: Minimal student roster (name, roll, photo); parent financial/address/ID docs and salaries hidden. | **Approval**: Submits own subject marks (`DRAFT -> SUBMITTED`). **Suspension**: By `SCHOOL_ADMIN`/`HR_MANAGER`. **Deps**: `FR-SBJ-001`, `FR-EXM-001`. **AC**: Math Teacher cannot enter or alter English marks or view unassigned section rosters. |
| **SCH-010** (`SUBSTITUTE_TEACHER`) `[Catalog Template]` | **Substitute Teacher** — Academic Department | Temporary or relief faculty assigned to cover specific timetable slots for an absent teacher. **Responsibilities**: View assigned substitution schedule, mark class/period attendance for covered slot, assign/collect temporary classwork. | **Creation**: Invited by `SCHOOL_ADMIN` (or temporary role grant on existing teacher `Section 8`). **Assigns**: None. | **Dashboard**: `FR-DASH-006` (Scoped Substitution View). **Modules**: `8` (covered slot attendance), `11` (own substitutions), `13` (if granted). | **Allowed**: `timetable.view` (covered slots), `attendance.mark` (covered slot/date only), `students.list` (minimal roster of covered slot). **Restricted**: Cannot enter/view confidential exam marks, edit student profiles, message parents privately outside approved notice, or export any data. | **Scope**: Strictly `branchId` + active substitution `(date, period, classId, sectionId)` with automatic `expiresAt`. **Reports/Exports**: None. **Sensitive**: Zero access to parent contact details, medical records, IDs, or financial info. | **Approval**: None. **Suspension**: Auto-expires at `expiresAt` or immediate revocation by `VICE_PRINCIPAL`/`SCHOOL_ADMIN`. **Deps**: `FR-TT-001`, `Section 8` temporary grants. **AC**: Access to covered class roster automatically returns `403` once substitution window expires. |
| **SCH-011** (`EXAM_COORDINATOR`) `[Catalog Template]` | **Examination Coordinator** — Academic Department | Manages school/branch exam lifecycle: schedules, room/invigilation plans, marks entry tracking, grading templates, and pre-publication verification. **Responsibilities**: Create exam schedules, monitor marks entry completion, verify marks consistency, generate draft report cards for Principal approval. | **Creation**: Invited/assigned by `SCHOOL_OWNER`/`SCHOOL_ADMIN`. **Assigns**: None. | **Dashboard**: `FR-DASH-015` (Exam Operations widgets). **Modules**: `9`–`10` (read), `14`–`15`, `27` (admit cards), `31` (exam analytics). | **Allowed**: `exams.manage`, `exams.marks.view/verify`, `grades.configure`, `grades.generate_draft`, `certificates.admit_card.print`, `reports.academic.view/export`. **Restricted**: Cannot publish final report cards without Principal approval (`BR-007` when dual-approval active); cannot edit student fees or HR payroll; cannot alter approved marks without unlock audit. | **Scope**: Assigned `branchIds[]` and `academicYearId`. **Reports/Exports**: Exam tabulation, pass/fail analysis, report card PDFs. **Sensitive**: Confidential exam marks & grading; fees, bank accounts, and staff salaries hidden. | **Approval**: Moves marks `SUBMITTED -> VERIFIED`; final `PUBLISHED` requires `PRINCIPAL` (configurable per school). **Suspension**: By `SCHOOL_OWNER`/`SCHOOL_ADMIN`. **Deps**: `FR-EXM-001`, `FR-GRD-001`, `BR-007`. **AC**: Cannot self-approve and publish own moderation edits if SoD enabled. |
| **SCH-012** (`EXAM_STAFF`) `[Catalog Template]` | **Examination Staff** — Academic Department | Clerical/operational exam support handling seating charts, admit card printing, and supervised marks entry assistance. **Responsibilities**: Print admit cards, enter/verify offline answer-sheet scores (if delegated), prepare physical exam logistics. | **Creation**: Invited by `SCHOOL_ADMIN`. **Assigns**: None. | **Dashboard**: `FR-DASH-015` (Exam Support widgets). **Modules**: `14`–`15` (scoped), `27` (admit cards). | **Allowed**: `exams.view`, `exams.schedule.view`, `exams.marks.enter` (draft only if assigned), `certificates.admit_card.print`. **Restricted**: Cannot verify, approve, lock, unlock, or publish exam results; cannot export bulk school PII; cannot access finance/HR. | **Scope**: Assigned `branchId`, assigned exam cycles only. **Reports/Exports**: Admit card print sheets only. **Sensitive**: Draft marks only for assigned exam; parent PII, fees, and salaries hidden. | **Approval**: None. **Suspension**: By `SCHOOL_ADMIN`/`EXAM_COORDINATOR` (via admin). **Deps**: `FR-EXM-001`. **AC**: Attempting to call `exams.results.publish` returns `403`. |
| **SCH-013** (`ADMISSION_MANAGER`) `[Catalog Template]` | **Admission Manager** — Academic Department | Leads the admissions pipeline from inquiry to seat allocation and final admission approval recommendation. **Responsibilities**: Manage admission cycles, review applications & documents, schedule interviews/tests, approve seat allocations (or submit to Principal), track inquiry conversion analytics. | **Creation**: Invited by `SCHOOL_OWNER`/`SCHOOL_ADMIN`. **Assigns**: None. | **Dashboard**: `FR-DASH-015` (Admissions Funnel widgets). **Modules**: `4` (Admissions), `5`–`6` (newly admitted conversion), `25` (enquiries), `31` (admission reports), `32` (admission docs). | **Allowed**: `admissions.manage`, `admissions.approve` (if delegated), `admissions.import/export`, `students.create` (via approved admission conversion), `parents.create`, `front_office.enquiries.view`. **Restricted**: Cannot alter fee structures/refunds, exam marks, payroll, or RBAC roles; cannot delete historical enrolled students. | **Scope**: Assigned `branchIds[]`, active/upcoming `academicYearId`. **Reports/Exports**: Admission funnel & seat-utilization exports. **Sensitive**: Applicant/parent PII and uploaded birth/TC documents; staff salaries and school accounting hidden. | **Approval**: Application verification & admission approval (or co-approver with Principal). **Suspension**: By `SCHOOL_OWNER`/`SCHOOL_ADMIN`. **Deps**: `FR-ADM-001`, `FR-STU-001`, `BR-001`. **AC**: Converted applicant gets unique Admission Number once; duplicate conversion blocked. |
| **SCH-014** (`ADMISSION_EXECUTIVE`) `[Catalog Template]` | **Admission Executive** — Academic Department | Frontline admissions counselor handling enquiries, application intake, follow-ups, and preliminary document checks. **Responsibilities**: Register admission enquiries/applications, upload/check submitted documents, schedule campus tours/interviews, update follow-up notes. | **Creation**: Invited by `SCHOOL_ADMIN`. **Assigns**: None. | **Dashboard**: `FR-DASH-015` (Enquiry Follow-up widgets). **Modules**: `4` (Admissions), `25` (Front Office enquiries), `32` (applicant docs). | **Allowed**: `admissions.view/create/update`, `documents.upload` (applicant docs), `front_office.enquiries.create/update`. **Restricted**: Cannot approve final admission conversion (`admissions.approve` denied), cannot delete applications, cannot bulk-export applicant lists, cannot access enrolled student grades/fees/payroll. | **Scope**: Assigned `branchId`, admission applications only. **Reports/Exports**: None (on-screen pipeline view only). **Sensitive**: Assigned applicant forms; no bulk PII export or financial ledger access. | **Approval**: None (initiates `VERIFIED` check for `ADMISSION_MANAGER`/`PRINCIPAL`). **Suspension**: By `SCHOOL_ADMIN`. **Deps**: `FR-ADM-001`. **AC**: Calling `admissions.approve` or `students.export` returns `403`. |
| **SCH-015** (`ATTENDANCE_COORDINATOR`) `[Catalog Template]` | **Attendance Coordinator** — Academic Department | Monitors school/branch-wide attendance compliance, resolves unmarked class registers, processes parent leave notes, and reviews attendance correction requests. **Responsibilities**: Track daily marking completion across classes, process/route post-cutoff attendance correction requests, generate chronic-absenteeism reports. | **Creation**: Invited by `SCHOOL_ADMIN`. **Assigns**: None. | **Dashboard**: `FR-DASH-015` (Attendance Compliance widgets). **Modules**: `8` (Attendance), `29` (Calendar/Holidays), `30` (Absence alerts), `31` (Attendance reports). | **Allowed**: `attendance.view`, `attendance.mark` (fallback for absent teacher), `attendance.correct.request`, `attendance.approve` (only if explicitly delegated by Principal), `reports.attendance.view/export`. **Restricted**: Cannot edit attendance silently without audit reason (`BR-006`); cannot access exam marks, fees, payroll, or RBAC. | **Scope**: Assigned `branchIds[]`, active `academicYearId`. **Reports/Exports**: Branch attendance & absenteeism reports. **Sensitive**: Attendance & leave reasons; salaries, IDs, and fee data masked/blocked. | **Approval**: Reviews attendance corrections; approves only if explicitly delegated by school policy (`BR-006`). **Suspension**: By `SCHOOL_ADMIN`/`SCHOOL_OWNER`. **Deps**: `FR-ATT-001`, `BR-006`. **AC**: Every post-cutoff attendance adjustment records `reason` and `approverId`. |

### 4.3 Finance Department (6 Roles)

| Role ID & Key | Name & Category | Description & Responsibilities | Creation & Assignment Authority | Dashboards & Accessible Modules | Allowed vs. Restricted Permissions | Data Scope, Reporting, Export & Sensitive Access | Approval, Suspension, Dependencies & Acceptance Criteria |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SCH-016** (`FINANCE_MANAGER`) `[Catalog Template]` | **Finance Manager** — Finance Department | Head of institutional finance overseeing fee policies, concessions, refunds, expense approvals, bank reconciliation, and financial reporting. **Responsibilities**: Approve fee structures, approve/co-approve concessions & refunds, approve expenses, review daily cash/gateway reconciliation, oversee accounting ledgers. | **Creation**: Invited by `SCHOOL_OWNER` (or delegated `SCHOOL_ADMIN`). **Assigns**: None (cannot self-grant RBAC admin). | **Dashboard**: `FR-DASH-007` (Finance Executive/Manager view). **Modules**: `16`–`18`, `20` (payroll financial posting), `31` (financial reports), `33` (view SaaS invoices if delegated). | **Allowed**: `fees.*` (structures, view, collect, discount.approve, refund.approve), `payments.view/reconcile`, `accounting.*` (approve expenses, ledgers), `reports.finance.view/export`. **Restricted**: Cannot self-approve discounts/refunds/expenses they initiated (`SoD`); cannot edit/delete finalized receipts or audit logs; cannot view confidential draft exam marks (`FR-EXM-001`). | **Scope**: Assigned `branchIds[]` (or all branches for Trust CFO), all financial years. **Reports/Exports**: Full financial, defaulter, GST/tax, and reconciliation exports (audited). **Sensitive**: School bank/ledger details, fee receipts, payment refs; raw gateway secret keys masked, exam draft marks hidden. | **Approval**: Fee concessions (`BR-008`), refunds (`BR-011`), expenses, reconciliation adjustments. **Suspension**: Immediate session termination by `SCHOOL_OWNER`. **Deps**: `FR-FEE-001`, `FR-ACC-001`, `BR-008`..`012`. **AC**: Self-approving own refund request fails `403`; exam moderation endpoints return `403`. |
| **SCH-017** (`ACCOUNTANT`) `[Default Seed]` | **Accountant** — Finance Department | Core finance operator managing fee billing, fee collection, accounting entries, bank/UPI reconciliation, and financial statements. **Responsibilities**: Configure/assign fee structures, collect/verify payments, prepare concession/refund/expense requests, reconcile daily bank/gateway settlements, assist payroll posting. | **Creation**: Invited by `SCHOOL_OWNER`/`SCHOOL_ADMIN`. **Assigns**: None. | **Dashboard**: `FR-DASH-007` (Accountant). **Modules**: `16`–`18`, `20` (salary ledger view), `31` (finance reports). | **Allowed**: `fees.view/configure/collect`, `fees.discount.request`, `fees.refund.request`, `payments.view/reconcile`, `accounting.view/create/update`, `reports.finance.view/export`. **Restricted**: Cannot approve own concessions/refunds/expenses (unless single-accountant small-school config explicitly delegates `approve` with mandatory Owner audit alert); cannot delete finalized receipts; cannot access confidential exam marks/lesson plans. | **Scope**: Assigned `branchIds[]`, `academicYearId`. **Reports/Exports**: Collection, defaulter, cashbook, ledger exports. **Sensitive**: Financial ledgers, fee history, masked bank account digits; exam marks & staff HR disciplinary docs blocked. | **Approval**: Verifies/reconciles daily cashier closings; submits discounts/refunds/expenses for `FINANCE_MANAGER`/`OWNER`/`PRINCIPAL` approval. **Suspension**: By `SCHOOL_OWNER`/`SCHOOL_ADMIN`. **Deps**: `FR-FEE-001`, `FR-PAY-001`, `FR-ACC-001`. **AC**: Accessing `/exams/marks` returns `403`; finalized receipt cannot be deleted. |
| **SCH-018** (`FEE_COLLECTION_EXEC`) `[Catalog Template]` | **Fee Collection Executive** — Finance Department | Dedicated fee desk staff collecting student fees, issuing receipts, and following up on overdue installments. **Responsibilities**: Collect cash/cheque/UPI/POS fees, print receipts, track defaulters, send payment reminders, initiate concession/refund requests. | **Creation**: Invited by `SCHOOL_ADMIN`/`SCHOOL_OWNER`. **Assigns**: None. | **Dashboard**: `FR-DASH-007` (Fee Desk widgets). **Modules**: `16` (Fees), `17` (Online Payment status view), `28` (Fee reminders). | **Allowed**: `fees.view`, `fees.collect`, `fees.receipt.print`, `fees.discount.request`, `fees.refund.request`, `fees.reminder.send`. **Restricted**: Cannot modify fee structures, approve discounts/refunds, void/delete receipts, access school accounting/expenses, or view payroll/exam marks. | **Scope**: Assigned `branchId`, `academicYearId`. **Reports/Exports**: Daily own-collection & defaulter list only (export limited per policy). **Sensitive**: Student fee balance & parent billing phone only; student medical docs, exam marks, and staff salaries hidden. | **Approval**: None (requests only). **Suspension**: By `SCHOOL_OWNER`/`SCHOOL_ADMIN`/`FINANCE_MANAGER` (via admin). **Deps**: `FR-FEE-001`, `BR-009`..`010`. **AC**: Attempting `fees.discount.approve` or `accounting.view` returns `403`. |
| **SCH-019** (`CASHIER`) `[Catalog Template]` | **Cashier** — Finance Department | Strictly scoped front-counter payment receiver accepting payments and closing daily cash drawer shifts. **Responsibilities**: Look up student due invoices, accept payment & print numbered receipt, submit end-of-day shift cash summary for Accountant verification. | **Creation**: Invited by `SCHOOL_ADMIN`/`SCHOOL_OWNER`. **Assigns**: None. | **Dashboard**: `FR-DASH-015` (Cashier Counter Shift widgets). **Modules**: `16` (Counter collection only). | **Allowed**: `fees.view` (due summary only), `fees.collect`, `fees.receipt.print`, `fees.shift_close.submit`. **Restricted**: Cannot apply discounts/concessions, issue refunds, edit fee structures, void receipts, export bulk parent lists, or view expenses/payroll/academics. | **Scope**: Assigned `branchId`, current open cashier shift/day only. **Reports/Exports**: Own daily shift receipt summary print only. **Sensitive**: Minimal payer & due amount only; student medical/academic/document files hidden. | **Approval**: None. **Suspension**: Immediately suspendable at shift/employment end by `SCHOOL_ADMIN`/`OWNER`. **Deps**: `FR-FEE-001`. **AC**: Cannot apply even a ₹1 discount or view yesterday's school-wide bank balances. |
| **SCH-020** (`PAYROLL_MANAGER`) `[Catalog Template]` | **Payroll Manager** — Finance Department | Manages employee compensation structures, monthly salary calculations, statutory deductions (PF/ESI/PT/TDS), and payroll submission/payout tracking. **Responsibilities**: Configure salary templates, process attendance/leave deductions, generate monthly draft payroll runs, submit for Owner/Principal approval, release payslips once paid. | **Creation**: Invited by `SCHOOL_OWNER`/`SCHOOL_ADMIN`. **Assigns**: None. | **Dashboard**: `FR-DASH-015` (Payroll Cycle widgets). **Modules**: `19` (HR attendance/leave read), `20` (Payroll), `31` (Payroll reports). | **Allowed**: `payroll.view/configure/create/update`, `payroll.submit`, `payroll.payslip.publish`, `reports.payroll.view/export`, `hr.attendance.view`. **Restricted**: Cannot self-approve own payroll run (`BR-014` requires separate approver `SCHOOL_OWNER`/`FINANCE_MANAGER`); cannot alter student fees or exam marks. | **Scope**: Assigned `schoolId` / `branchIds[]`. **Reports/Exports**: Payroll registers, statutory PF/ESI/TDS summaries (encrypted/audited). **Sensitive**: Staff salaries, PAN/tax IDs, bank details (masked on general UI; full only for bank payout export under step-up auth). | **Approval**: Submits `DRAFT -> REVIEWED`; separate approver executes `APPROVED` (`BR-014`). **Suspension**: By `SCHOOL_OWNER`. **Deps**: `FR-PRL-001`, `FR-HRM-001`, `BR-014`. **AC**: Self-approving payroll run blocked `403`; unapproved run cannot generate staff payslips. |
| **SCH-021** (`FINANCE_AUDITOR`) `[Catalog Template]` | **Finance Auditor** — Finance Department | Read-only internal/external financial reviewer inspecting school fee ledgers, receipts, refunds, expenses, payroll summaries, and financial audit trails. **Responsibilities**: Audit fee collections, concessions, refunds, bank reconciliations, expense vouchers, and finance audit logs. | **Creation**: Time-boxed or permanent invite by `SCHOOL_OWNER` (`FR-AUTH-013`). **Assigns**: None. | **Dashboard**: `FR-DASH-015` (Financial Audit Overview — read-only). **Modules**: `16`–`18`, `20` (read-only), `31` (finance reports), `37` (finance audit logs). | **Allowed**: `fees.view`, `payments.view`, `accounting.view`, `payroll.view`, `reports.finance.view/export`, `audit.finance.view`. **Restricted**: **Zero write/create/update/delete/approve permissions** across all modules; cannot access student medical/exam records unless explicitly audited. | **Scope**: Assigned `branchIds[]`, selected `academicYearId` / financial year, optional `expiresAt`. **Reports/Exports**: Read-only financial audit exports (logged). **Sensitive**: Financial ledgers & masked bank refs; auth secrets & raw student clinical docs blocked. | **Approval**: None (read-only oversight). **Suspension**: Auto-expires if time-boxed external auditor, or revoked immediately by `SCHOOL_OWNER`. **Deps**: `FR-AUD-001`, `FR-ACC-001`. **AC**: Any write/approval call by `FINANCE_AUDITOR` returns `403`. |

### 4.4 Human Resources (3 Roles)

| Role ID & Key | Name & Category | Description & Responsibilities | Creation & Assignment Authority | Dashboards & Accessible Modules | Allowed vs. Restricted Permissions | Data Scope, Reporting, Export & Sensitive Access | Approval, Suspension, Dependencies & Acceptance Criteria |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SCH-022** (`HR_MANAGER`) `[Default Seed]` | **HR Manager** — Human Resources | Leads staff lifecycle, contracts, attendance, leave governance, appraisals, and HR compliance documents. **Responsibilities**: Onboard/manage staff records, invite staff (within non-admin roles if granted), approve leaves, track staff attendance, verify HR KYC docs, coordinate with Payroll. | **Creation**: Invited by `SCHOOL_OWNER`/`SCHOOL_ADMIN`. **Assigns**: Can invite staff with basic `STAFF_MEMBER`/dept roles only if explicitly granted `staff.invite`. | **Dashboard**: `FR-DASH-008` (HR Manager). **Modules**: `7` (Staff), `19` (HR), `20` (salary template coordination if granted), `31` (HR reports), `32` (HR docs). | **Allowed**: `staff.view/create/update/archive`, `hr.*`, `hr.leave.approve`, `documents.hr.manage`, `reports.hr.view/export`. **Restricted**: Cannot access student exam marks, student medical records, or student fee receipts; cannot modify `SCHOOL_OWNER` or RBAC system roles; cannot approve final payroll payout without `PAYROLL_MANAGER`/`OWNER` SoD. | **Scope**: Assigned `branchIds[]` (or all branches). **Reports/Exports**: Staff headcount, leave, attendance exports (logged). **Sensitive**: Staff HR files, IDs, contracts; bank payout approval & student/parent PII outside staff emergencies blocked. | **Approval**: Staff leave requests, HR onboarding verification, staff contract updates. **Suspension**: By `SCHOOL_OWNER`/`SCHOOL_ADMIN`. **Deps**: `FR-HRM-001`, `FR-STF-001`. **AC**: Accessing `/fees` or `/exams/marks` returns `403`. |
| **SCH-023** (`HR_EXECUTIVE`) `[Catalog Template]` | **HR Executive** — Human Resources | Operational HR coordinator handling staff profile updates, attendance logs, leave verification, and HR document collection. **Responsibilities**: Maintain staff directory, log/correct staff attendance (draft), track missing HR KYC docs, prepare HR summaries. | **Creation**: Invited by `SCHOOL_ADMIN`/`SCHOOL_OWNER`. **Assigns**: None. | **Dashboard**: `FR-DASH-008` (Scoped HR Ops widgets). **Modules**: `7` (Staff), `19` (HR ops), `32` (HR docs upload/view). | **Allowed**: `staff.view/create/update`, `hr.attendance.manage`, `hr.leave.view`, `documents.hr.upload`. **Restricted**: Cannot approve leaves (`hr.leave.approve` denied), cannot archive/terminate staff, cannot view/edit staff salary payouts or bank account numbers, cannot access student records. | **Scope**: Assigned `branchId`. **Reports/Exports**: Attendance/headcount views; no bulk salary/KYC export. **Sensitive**: Basic HR docs; bank accounts, salaries, and student data masked/blocked. | **Approval**: None (prepares for `HR_MANAGER`). **Suspension**: By `SCHOOL_ADMIN`/`OWNER`. **Deps**: `FR-HRM-001`. **AC**: Calling `hr.leave.approve` or `payroll.view` returns `403`. |
| **SCH-024** (`STAFF_MEMBER`) `[Default Seed]` | **Staff Member** — Human Resources | Baseline employee self-service role automatically paired with any teaching/non-teaching staff account. **Responsibilities**: View own profile, mark/view own attendance, apply for leaves, view circulars/calendar, download own published payslips. | **Creation**: Auto-assigned upon staff invite acceptance (`FR-AUTH-013`). **Assigns**: None. | **Dashboard**: `FR-DASH-015` (Self-Service Employee widgets if no primary functional role). **Modules**: Self-service slices of `19` (own leave/attendance), `20` (own published payslips), `28`–`30` (staff notices/calendar). | **Allowed**: `self.profile.view/update_limited`, `self.leave.apply`, `self.attendance.view`, `self.payslip.view/download`, `communication.view`, `events.view`. **Restricted**: Zero access to other employees' HR/salaries, student records, fees, or admin modules unless granted via another functional role. | **Scope**: Strictly `selfStaffId` within active `schoolId`/`branchId`. **Reports/Exports**: Own payslip PDF download only. **Sensitive**: Only own salary/leave data; other staff/student data strictly inaccessible. | **Approval**: None. **Suspension**: Revoked immediately upon staff resignation/termination (`Section 9`). **Deps**: `FR-STF-001`, `FR-PRL-001`. **AC**: Requesting `/payroll/payslips/{otherStaffId}` returns `403`. |

### 4.5 Operational Departments (14 Roles)

| Role ID & Key | Name & Category | Description & Responsibilities | Creation & Assignment Authority | Dashboards & Accessible Modules | Allowed vs. Restricted Permissions | Data Scope, Reporting, Export & Sensitive Access | Approval, Suspension, Dependencies & Acceptance Criteria |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SCH-025** (`LIBRARIAN`) `[Default Seed]` | **Librarian** — Operational Departments | Manages school library catalog, ISBN/copies, issue/return circulation, overdue tracking, reservations, and library fine assessment. **Responsibilities**: Catalog books, issue/return copies, manage overdue notices, import book catalogs, track damaged/lost items. | **Creation**: Invited by `SCHOOL_ADMIN`/`SCHOOL_OWNER`. **Assigns**: None. | **Dashboard**: `FR-DASH-009` (Librarian). **Modules**: `21` (Library), `28`–`30` (overdue alerts/notices), `31` (Library reports). | **Allowed**: `library.*`, `library.import/export`, `students.lookup_minimal` (name, admission no, class, photo for circulation), `staff.lookup_minimal`. **Restricted**: Cannot access student grades, medical info, parent financial ledgers, general school fees, payroll, or RBAC. | **Scope**: Assigned `branchId`(s), Library module only. **Reports/Exports**: Book inventory, circulation, overdue exports. **Sensitive**: Borrower name/class/ID only; parent addresses/phones/fees/grades masked/blocked. | **Approval**: Library fine waivers (if delegated) / damaged book write-offs (co-approved with Accountant/Principal). **Suspension**: By `SCHOOL_ADMIN`/`OWNER`. **Deps**: `FR-LIB-001`. **AC**: Calling `/students/{id}/medical` or `/fees` returns `403`. |
| **SCH-026** (`LIBRARY_ASSISTANT`) `[Catalog Template]` | **Library Assistant** — Operational Departments | Supports circulation desk operations (check-in/check-out, shelving, barcode scanning) under Librarian supervision. **Responsibilities**: Issue/return books, register reservations, assist catalog updates. | **Creation**: Invited by `SCHOOL_ADMIN`. **Assigns**: None. | **Dashboard**: `FR-DASH-009` (Desk Circulation widgets). **Modules**: `21` (Library circulation). | **Allowed**: `library.view`, `library.issue`, `library.return`, `library.catalog.create/update`, `students.lookup_minimal`. **Restricted**: Cannot waive/delete library fines, delete catalog history, bulk export borrower lists, or access other modules. | **Scope**: Assigned `branchId`, Library desk only. **Reports/Exports**: None (on-screen circulation lookup). **Sensitive**: Borrower lookup minimal fields only. | **Approval**: None. **Suspension**: By `SCHOOL_ADMIN`. **Deps**: `FR-LIB-001`. **AC**: Attempting `library.fine.waive` or `library.catalog.delete` returns `403`. |
| **SCH-027** (`TRANSPORT_MANAGER`) `[Default Seed]` | **Transport Manager** — Operational Departments | Oversees school fleet, drivers/attendants, routes, pickup/drop stops, student bus allocations, and maintenance/compliance logs. **Responsibilities**: Manage vehicles/routes/stops, assign students to routes, monitor vehicle fitness/insurance/driver licenses, coordinate transport fee sync. | **Creation**: Invited by `SCHOOL_ADMIN`/`SCHOOL_OWNER`. **Assigns**: None. | **Dashboard**: `FR-DASH-010` (Transport Manager). **Modules**: `22` (Transport), `28`–`30` (route alerts), `31` (Transport reports). | **Allowed**: `transport.*`, `transport.export`, `students.lookup_transport` (name, class, stop, guardian emergency contact for bus ops). **Restricted**: Cannot access exam marks, fee payment collection, accounting, HR salaries, or unassigned student records. | **Scope**: Assigned `branchIds[]`, Transport routes & assigned riders only. **Reports/Exports**: Route manifests, vehicle compliance exports. **Sensitive**: Rider emergency contacts & pickup addresses (for assigned transport students only); academic/financial records hidden. | **Approval**: Route changes & vehicle maintenance requests. **Suspension**: By `SCHOOL_ADMIN`/`OWNER`. **Deps**: `FR-TRN-001`. **AC**: Non-transport student addresses/medical details remain inaccessible (`403`). |
| **SCH-028** (`DRIVER`) `[Catalog Template]` | **Driver** — Operational Departments | Vehicle driver accessing strictly assigned route/stop manifests and emergency pickup contacts during active duty. **Responsibilities**: View assigned vehicle & route stops, view rider check-in roster & emergency contact phone for assigned route, submit trip/incident logs. | **Creation**: Invited by `SCHOOL_ADMIN` / `TRANSPORT_MANAGER` (via admin). **Assigns**: None. | **Dashboard**: `FR-DASH-015` (Assigned Route Card). **Modules**: `22` (Assigned route view only), `24` (Self-service `STAFF_MEMBER` if paired). | **Allowed**: `transport.route.view_assigned`, `transport.trip.log`, `students.lookup_route_roster` (name, photo, stop, masked/emergency contact). **Restricted**: Zero access to other routes, full school student directory, home fee ledgers, grades, medical files, or exports. | **Scope**: Strictly assigned `routeIds[]` / `vehicleId` in `branchId`. **Reports/Exports**: None. **Sensitive**: Only rider stop + emergency call trigger; parent email/bank/academic data completely hidden. | **Approval**: None. **Suspension**: Immediate access revocation on license expiry/suspension/termination. **Deps**: `FR-TRN-001`. **AC**: Querying Route B manifest by Route A Driver returns `403`. |
| **SCH-029** (`TRANSPORT_ATTENDANT`) `[Catalog Template]` | **Transport Attendant** — Operational Departments | Bus nanny/attendant assisting student boarding/alighting verification on assigned routes. **Responsibilities**: View assigned route student manifest, mark boarding/alighting checklist, view emergency stop info. | **Creation**: Invited by `SCHOOL_ADMIN`. **Assigns**: None. | **Dashboard**: `FR-DASH-015` (Boarding Checklist Card). **Modules**: `22` (Assigned route boarding only). | **Allowed**: `transport.route.view_assigned`, `transport.boarding.mark`, `students.lookup_route_roster`. **Restricted**: Identical strict restrictions as `DRIVER` plus cannot modify vehicle compliance or route definitions. | **Scope**: Strictly assigned `routeIds[]` in `branchId`. **Reports/Exports**: None. **Sensitive**: Rider boarding roster & emergency contact only. | **Approval**: None. **Suspension**: By `SCHOOL_ADMIN`/`OWNER`. **Deps**: `FR-TRN-001`. **AC**: Cannot modify route stops or view unassigned riders. |
| **SCH-030** (`HOSTEL_MANAGER`) `[Default Seed]` | **Hostel Manager** — Operational Departments | Manages boarding buildings, rooms, bed inventory, student hostel allocations, mess/hostel fee triggers, and out-pass policies. **Responsibilities**: Configure hostels/rooms/beds, allocate/transfer students, oversee wardens, approve extended leave/out-pass requests, monitor occupancy. | **Creation**: Invited by `SCHOOL_ADMIN`/`SCHOOL_OWNER`. **Assigns**: None. | **Dashboard**: `FR-DASH-011` (Hostel Manager). **Modules**: `23` (Hostel), `31` (Hostel occupancy reports), `28`–`30` (boarding alerts). | **Allowed**: `hostel.*`, `hostel.export`, `students.lookup_hostel` (boarding students' profile, guardian emergency & medical allergy flags). **Restricted**: Cannot access day-scholar records, exam marks, payroll, school accounting, or RBAC. | **Scope**: Assigned `branchIds[]`, boarding students only. **Reports/Exports**: Room occupancy & out-pass reports. **Sensitive**: Boarder guardian emergency & medical alert summary; parent bank/fee receipts & exam marks hidden. | **Approval**: Hostel bed allocations, room transfers, extended out-pass approvals. **Suspension**: By `SCHOOL_ADMIN`/`OWNER`. **Deps**: `FR-HST-001`. **AC**: Accessing day-scholar medical or exam records returns `403`. |
| **SCH-031** (`HOSTEL_WARDEN`) `[Catalog Template]` | **Hostel Warden** — Operational Departments | Floor/building warden supervising daily hostel roll-call, student welfare, and gate out-pass check-in/out for assigned hostel wings. **Responsibilities**: Conduct evening hostel attendance, verify/approve routine out-passes (per hostel limits), log room inspections/incidents. | **Creation**: Invited by `SCHOOL_ADMIN`. **Assigns**: None. | **Dashboard**: `FR-DASH-011` (Assigned Hostel Wing widgets). **Modules**: `23` (Assigned hostel building/wing only). | **Allowed**: `hostel.view` (assigned hostel), `hostel.rollcall.mark`, `hostel.outpass.manage`, `students.lookup_hostel` (assigned wing). **Restricted**: Cannot allocate/reassign hostel fee structures, view other hostel buildings, export bulk student data, or access academics/finance. | **Scope**: Strictly assigned `hostelIds[]` within `branchId`. **Reports/Exports**: Daily wing roll-call print only. **Sensitive**: Assigned boarder emergency contacts & medical alerts only. | **Approval**: Routine short out-passes within policy. **Suspension**: By `SCHOOL_ADMIN`/`OWNER`. **Deps**: `FR-HST-001`. **AC**: Warden of Girls Hostel A cannot view Boys Hostel B residents. |
| **SCH-032** (`INVENTORY_MANAGER`) `[Catalog Template]` | **Inventory Manager** — Operational Departments | Governs school consumables, fixed assets, vendor catalog, purchase orders, stock audits, and branch asset transfers. **Responsibilities**: Manage item/asset masters & vendors, create/submit purchase orders, approve routine stock issues, conduct physical stock reconciliation. | **Creation**: Invited by `SCHOOL_ADMIN`/`SCHOOL_OWNER`. **Assigns**: None. | **Dashboard**: `FR-DASH-015` (Inventory & Asset widgets). **Modules**: `24` (Inventory & Assets), `31` (Inventory reports). | **Allowed**: `inventory.*`, `inventory.purchase.request`, `inventory.export`, `staff.lookup_minimal` (custodian assignment). **Restricted**: Cannot self-approve high-value POs (`Section 11` requires Finance/Owner approval), cannot access student PII/exams/fees/HR salaries. | **Scope**: Assigned `branchIds[]`. **Reports/Exports**: Stock valuation, vendor PO, asset register exports. **Sensitive**: Vendor commercial info; zero student/parent PII or staff salary access. | **Approval**: Routine department stock issue requests (`Section 11`). **Suspension**: By `SCHOOL_ADMIN`/`OWNER`. **Deps**: `FR-INV-001`. **AC**: Calling `/students` or `/payroll` returns `403`. |
| **SCH-033** (`STOREKEEPER`) `[Catalog Template]` | **Storekeeper** — Operational Departments | Operational warehouse/store clerk handling physical goods receipt (GRN), stock issuance, and low-stock reporting. **Responsibilities**: Receive ordered stock against POs, issue consumables to approved staff requests, update asset maintenance logs. | **Creation**: Invited by `SCHOOL_ADMIN`. **Assigns**: None. | **Dashboard**: `FR-DASH-015` (Store Issue/Receipt widgets). **Modules**: `24` (Stock operations only). | **Allowed**: `inventory.view`, `inventory.stock.inward`, `inventory.stock.issue`, `inventory.asset.update_status`. **Restricted**: Cannot create/approve purchase orders, delete asset records, change vendor bank details, or access any student/finance/HR module. | **Scope**: Assigned `branchId` store/warehouse. **Reports/Exports**: Stock bin card print only. **Sensitive**: None (zero PII/financial access). | **Approval**: None. **Suspension**: By `SCHOOL_ADMIN`. **Deps**: `FR-INV-001`. **AC**: Attempting `inventory.purchase.approve` or negative-stock issue fails cleanly. |
| **SCH-034** (`RECEPTIONIST`) `[Default Seed]` | **Receptionist** — Operational Departments | Front-desk coordinator managing campus visitors, phone calls, inward/outward couriers, and initial walk-in admission enquiries. **Responsibilities**: Check-in/out visitors & print passes, log calls/postal mail, record walk-in admission enquiries, verify guardian pickup authorization when required. | **Creation**: Invited by `SCHOOL_ADMIN`/`SCHOOL_OWNER`. **Assigns**: None. | **Dashboard**: `FR-DASH-012` (Receptionist). **Modules**: `4` (Enquiry capture only), `25` (Front Office), `26` (Visitors), `29` (Public school calendar view). | **Allowed**: `front_office.*`, `visitors.*`, `admissions.enquiry.create/view`, `students.lookup_pickup_minimal` (name, class, photo, authorized guardian names for dismissal verification). **Restricted**: Cannot view student marks, fees, medical records, staff salaries, or export bulk parent contact lists; cannot delete visitor audit logs. | **Scope**: Assigned `branchId`, Front Desk scope. **Reports/Exports**: Daily visitor/enquiry log view (masked ID numbers). **Sensitive**: Visitor ID metadata masked after check-in; zero access to academic/financial data. | **Approval**: None (escalates unverified pickup to Class Teacher/Admin). **Suspension**: By `SCHOOL_ADMIN`/`OWNER`. **Deps**: `FR-FRO-001`, `FR-VIS-001`. **AC**: Cannot export full parent phone directory (`403`). |
| **SCH-035** (`FRONT_OFFICE_EXEC`) `[Catalog Template]` | **Front Office Executive** — Operational Departments | General office desk executive handling front-office logs, parent helpdesk queries, certificate intake/handover, and courier tracking. **Responsibilities**: Manage front-office enquiries/complaints, assist parents with printed circulars/schedules, log document handover. | **Creation**: Invited by `SCHOOL_ADMIN`. **Assigns**: None. | **Dashboard**: `FR-DASH-012` (Front Office widgets). **Modules**: `25`, `26`, `27` (handover tracking only), `29`. | **Allowed**: `front_office.*`, `visitors.view/create/checkout`, `certificates.handover.log`, `events.view`. **Restricted**: Cannot issue/approve TCs, collect fees, alter student profiles, or export bulk student/staff PII. | **Scope**: Assigned `branchId`. **Reports/Exports**: Front office enquiry log only. **Sensitive**: Minimal desk lookup; financial, medical, and salary fields blocked. | **Approval**: None. **Suspension**: By `SCHOOL_ADMIN`. **Deps**: `FR-FRO-001`. **AC**: Calling `certificates.approve` or `fees.collect` returns `403`. |
| **SCH-036** (`SECURITY_STAFF`) `[Catalog Template]` | **Security Staff** — Operational Departments | Campus gate personnel verifying visitor gate passes, vendor entries, and hostel/transport gate check-in/out timestamps. **Responsibilities**: Verify active visitor passes, record gate entry/exit, verify authorized student pickup pass/hostel out-pass QR/status. | **Creation**: Invited by `SCHOOL_ADMIN`. **Assigns**: None. | **Dashboard**: `FR-DASH-015` (Gate Security Check-in Card). **Modules**: `26` (Gate visitor check-in/out), `23` (Out-pass gate verification only). | **Allowed**: `visitors.view_active`, `visitors.checkin/checkout`, `hostel.outpass.verify_gate`. **Restricted**: Zero access to admissions, student academic/fee/medical profiles, HR, payroll, or bulk exports. | **Scope**: Assigned `branchId` gate terminal only. **Reports/Exports**: None. **Sensitive**: Active pass status & visitor name/photo only; visitor ID scans masked at gate. | **Approval**: None. **Suspension**: Immediate by `SCHOOL_ADMIN`/`OWNER`. **Deps**: `FR-VIS-001`, `FR-HST-001`. **AC**: Querying `/students` or `/admissions` returns `403`. |
| **SCH-037** (`IT_ADMIN`) `[Catalog Template]` | **IT Administrator** — Operational Departments | School-level technical administrator configuring school branding/settings, user accounts, SSO/biometric device keys, and school-level role templates (within delegation limits). **Responsibilities**: Manage school technical settings, help onboard staff accounts, manage active user sessions/account unlocks, configure biometric/printer/storage settings, inspect security logs. | **Creation**: Invited by `SCHOOL_OWNER`. **Assigns**: Non-owner operational/academic roles (`SCH-006`..`SCH-041`) if delegated `roles.assign` by Owner; **cannot** assign `SCHOOL_OWNER`, `FINANCE_MANAGER`, or grant self financial/exam approvals (`SoD`). | **Dashboard**: `FR-DASH-015` (System & User Ops widgets). **Modules**: `7` (account provisioning), `34` (Support tickets), `35` (Settings/Branding), `36` (RBAC within delegation), `37` (Security & Audit view), `38` (Backup export if delegated). | **Allowed**: `settings.configure`, `users.sessions.revoke`, `users.unlock`, `roles.view/assign_delegated`, `audit.security.view`, `support.tickets.manage`. **Restricted**: Cannot self-escalate to `SCHOOL_OWNER` or grant self finance/payroll/exam approval permissions; cannot edit/delete audit logs; cannot view staff salaries or student confidential exam/medical details. | **Scope**: Assigned `schoolId` / `branchIds[]`. **Reports/Exports**: Technical/security audit logs only. **Sensitive**: Account status & redacted IP/session metadata; auth hashes, OTPs, salaries, and student medical/exam details masked/blocked. | **Approval**: Account unlocks & support ticket escalations. **Suspension**: Immediately revocable by `SCHOOL_OWNER`. **Deps**: `FR-RBAC-001`, `FR-AUD-001`, `FR-SET-001`. **AC**: Attempting to assign `fees.refund.approve` to self fails `403 SoD/Escalation Block`. |
| **SCH-038** (`COMMUNICATION_MANAGER`) `[Catalog Template]` | **Communication Manager** — Operational Departments | Manages school-wide circulars, newsletters, event calendars, notification templates, and announcement campaigns across channels. **Responsibilities**: Draft/schedule announcements, manage Events & Calendar, configure SMS/WhatsApp/Email message templates, monitor notification delivery logs. | **Creation**: Invited by `SCHOOL_OWNER`/`SCHOOL_ADMIN`. **Assigns**: None. | **Dashboard**: `FR-DASH-015` (Communication & Delivery Metrics widgets). **Modules**: `28` (Communication), `29` (Events & Calendar), `30` (Notifications). | **Allowed**: `communication.*`, `events.*`, `notifications.templates.manage`, `notifications.logs.view`. **Restricted**: Cannot export full parent phone/email spreadsheets unless separately granted; cannot access student grades, medical files, fee balances, or HR salaries. | **Scope**: Assigned `branchIds[]`, audience targeting groups (by class/section/role without viewing sensitive records). **Reports/Exports**: Delivery status summaries only. **Sensitive**: Audience group selection only; private parent/student PII, fees, and marks hidden. | **Approval**: Publishes circulars (or submits to `PRINCIPAL` if school policy requires Principal sign-off on all-school circulars). **Suspension**: By `SCHOOL_ADMIN`/`OWNER`. **Deps**: `FR-COM-001`, `FR-EVT-001`, `FR-NTF-001`. **AC**: Cannot query `/fees/invoices` or `/students/{id}/grades`. |

### 4.6 Portal Users (3 Roles)

| Role ID & Key | Name & Category | Description & Responsibilities | Creation & Assignment Authority | Dashboards & Accessible Modules | Allowed vs. Restricted Permissions | Data Scope, Reporting, Export & Sensitive Access | Approval, Suspension, Dependencies & Acceptance Criteria |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SCH-039** (`PARENT`) `[Default Seed]` | **Parent** — Portal Users | Primary biological/adoptive parent with full authorized portal visibility and fee-payment capability for verified linked children. **Responsibilities**: Track child attendance/timetable/homework, pay school fees online, download receipts & published report cards, apply student leave, communicate via moderated school channels. | **Creation**: School-provisioned activation workflow (`FR-AUTH-014`); **never** public self-signup. **Assigns**: None. | **Dashboard**: `FR-DASH-013` (Parent). **Modules**: Self/Child-scoped slices of `5` (child profile), `8` (attendance), `11` (timetable), `13` (homework), `15` (published report cards), `16`–`17` (fees & online pay), `22`–`23` (assigned transport/hostel status), `28`–`30` (notices/events), `32` (own child docs). | **Allowed**: `portal.child.view`, `portal.attendance.view`, `portal.leave.request`, `portal.homework.view`, `portal.results.view_published`, `portal.fees.view/pay`, `portal.receipts.download`, `portal.communication.reply`. **Restricted**: Zero access to unlinked students, other parents, staff profiles, unpublished exam marks, or any admin/create/delete ERP actions. | **Scope**: Strictly `linkedStudentIds[]` within active `schoolId`. **Reports/Exports**: Own child's fee receipts & published report card PDFs only. **Sensitive**: Own children's details & own payment history; other families' records & internal teacher remarks hidden. | **Approval**: Approves own fee payments & child leave requests submission (school approves leave). **Suspension**: Auto-restricted if all linked children withdrawn/graduated (read-only archive access configurable) or manually suspended by `SCHOOL_ADMIN`. **Deps**: `FR-PAR-001`, `FR-AUTH-014`. **AC**: Accessing `/portal/students/{unlinkedChildId}` returns `403`. |
| **SCH-040** (`GUARDIAN`) `[Catalog Template]` | **Guardian** — Portal Users | Authorized secondary/legal guardian (e.g., grandparent, relative, local guardian for boarders) with configurable portal rights linked to specific student(s). **Responsibilities**: View child attendance/notices/pickup status, pay fees if authorized by primary parent/school, request hostel out-pass/leave if authorized. | **Creation**: School-provisioned & linked by `SCHOOL_ADMIN` (`FR-AUTH-014`) with explicit guardian flag (`canViewFees`, `canPayFees`, `canPickup`). **Assigns**: None. | **Dashboard**: `FR-DASH-013` (Guardian-scoped). **Modules**: Same child-scoped portal modules filtered by guardian relationship flags. | **Allowed**: `portal.child.view`, `portal.attendance.view`, `portal.homework.view`, `portal.communication.view`, plus optional `portal.fees.view/pay` if guardian flag enabled. **Restricted**: Same strict isolation as `PARENT`, plus restricted from billing/sensitive custody updates unless explicitly authorized as Legal Guardian. | **Scope**: Strictly `linkedStudentIds[]` with `guardianPermissions` flags. **Reports/Exports**: Permitted child PDFs only. **Sensitive**: Restricted per guardian flag; zero access to unlinked students. | **Approval**: None (submits pickup/out-pass requests per school policy). **Suspension**: Revocable immediately by `SCHOOL_ADMIN` or primary legal parent request. **Deps**: `FR-PAR-001`. **AC**: Guardian without `canViewFees` flag gets `403` on child fee invoices. |
| **SCH-041** (`STUDENT`) `[Default Seed]` | **Student** — Portal Users | Enrolled learner accessing personal academic schedule, homework, learning materials, attendance summary, and published results. **Responsibilities**: View personal timetable, submit online homework/assignments, check attendance %, view library books issued, download published report cards, read school circulars. | **Creation**: School-provisioned activation (`FR-AUTH-014`) when student portal is enabled for student's grade/age. **Assigns**: None. | **Dashboard**: `FR-DASH-014` (Student). **Modules**: Self-scoped slices of `5` (own profile), `8` (own attendance), `11`–`13` (timetable, syllabus, homework), `15` (published report cards), `21` (own borrowed books), `28`–`30` (student notices/events). | **Allowed**: `portal.self.view`, `portal.timetable.view`, `portal.homework.view/submit`, `portal.attendance.view`, `portal.results.view_published`, `portal.library.view_own`. **Restricted**: Cannot edit attendance/marks, view other students' marks/profiles, view confidential teacher notes/parent disputes, or make unauthorized billing concessions/actions (online fee view/pay off by default unless school enables). | **Scope**: Strictly `selfStudentId` within active `schoolId`/`academicYearId`. **Reports/Exports**: Own published report card / admit card PDF download only. **Sensitive**: Own academic info only; parent financial/KYC docs & other students' data strictly blocked. | **Approval**: None. **Suspension**: Auto-deactivated/archived on withdrawal/graduation (`BR-005`) or administrative lock. **Deps**: `FR-STU-001`, `FR-AUTH-014`. **AC**: Accessing `/portal/students/{otherStudentId}` or unpublished exam draft marks returns `403`. |

---

## 5. Permission Naming Convention, Standard Actions & Permission Dictionary

### 5.1 Naming Grammar

All canonical permission identifiers use lowercase dot-delimited `snake_case`:

- **2-Segment Format**: `<module>.<action>` (e.g., `students.view`, `attendance.mark`, `payroll.approve`)
- **3-Segment Format** (when sub-resource or maker-checker separation is required): `<module>.<resource>.<action>` (e.g., `fees.discount.request`, `fees.discount.approve`, `exams.results.publish`, `platform.support_access.approve`)

### 5.2 Standard Permission Actions (21 Canonical Actions)

| Action | Meaning & Operational Scope | Immutability & Least-Privilege Constraints |
| :--- | :--- | :--- |
| `view` | Read single record details (and scoped lookup where permitted) | Sensitive fields still masked unless `.view_sensitive` / role policy permits (`Section 12`). |
| `list` | Browse paginated collection views | Covered by `.view` in standard modules; separated where roster-only listing differs from profile details (e.g., `students.list`). |
| `search` | Query/filter records and global search results | Strictly scoped to active `schoolId`/`branchId` and authorized records. |
| `create` | Insert new entity records | Blocked on closed academic years and expired/suspended subscriptions. |
| `edit` | Open/modify editable fields in UI workflows | Maps canonically to `.update` on API guards (avoids duplicate `edit` vs. `update` grants while supporting UI edit state checks). |
| `update` | Mutate existing record fields | Blocked on finalized invoices, approved payroll, published locked exams, and audit logs. |
| `archive` | Soft-archive historical records (`status = ARCHIVED`) | Preferred default lifecycle action over hard `.delete` (`BR-015`). |
| `restore` | Reactivate soft-archived records | Restricted to senior admin/owner roles; logged in audit trail. |
| `delete` | Permanent/hard deletion | **Never granted by default** on financial, academic, student, or audit records; restricted strictly to draft cleanups or verified statutory erasure (`NFR-SEC-019`). |
| `approve` | Maker-checker positive sign-off | Subject to anti-self-approval (`SoD`) in sensitive workflows (`Section 11`). |
| `reject` | Maker-checker denial with mandatory reason | Paired with `.approve` authority or dedicated reviewer role; reason logged. |
| `assign` | Bind entities (roles to users, students to routes/beds/sections, tickets to agents) | Role assignment checks anti-escalation ceiling (`Section 8`). |
| `publish` | Transition verified drafts to live/visible state (exam results, report cards, notices, timetables) | Locked against silent post-publish modification (`BR-007`). |
| `unpublish` | Withdraw published item (circular/timetable/draft result with audit reason) | Restricted to Principal/Admin/Communication Manager; result unpublish requires audit unlock. |
| `import` | Bulk CSV/Excel ingestion via dry-run validator (`BR-017`) | Restricted to Admin/Librarian/HR/Accountant within module scope; formula injection blocked. |
| `export` | Bulk CSV/Excel/PDF dataset export | Audited (`FR-AUD-001`); watermarked/throttled for PII & financial exports. |
| `download` | Download individual private documents/PDFs via short-lived signed URL | Requires tenant + resource ownership verification. |
| `print` | Generate print-ready receipts, ID cards, admit cards, or passes | Logged for serialized documents (receipts, TCs, passes). |
| `configure` | Modify module rules, templates, grading scales, fee heads, or settings | Restricted to Owner/Admin/Manager roles. |
| `manage` | Composite administrative control over module configuration + lifecycle (excluding immutable audit deletion) | Granted selectively to domain heads/admins; decomposed in API checks. |
| `audit` | Inspect immutable audit trails, before/after diffs, and compliance logs | Strictly read-only; no `.update` or `.delete` exists on audit records. |

### 5.3 Complete Canonical Permission Dictionary

> Every identifier below is globally unique across the platform. Default role grants are reflected in Section 6.

#### A. Platform Control Plane (`platform.*`)
- `platform.dashboard.view` — View platform command center KPIs & aggregate charts (`PLT-001`..`009` scoped)
- `platform.schools.view` — List and inspect tenant school profiles & status (`PLT-001`..`005`, `PLT-008`)
- `platform.schools.approve` — Approve or reject onboarding schools (`PLT-001`, `PLT-002`)
- `platform.schools.suspend` — Suspend or reactivate school tenants (`PLT-001`, `PLT-002`)
- `platform.plans.manage` — Create/update/archive SaaS subscription plans (`PLT-001`, `PLT-002`, `PLT-005`)
- `platform.features.manage` — Toggle global/tenant feature flags and module entitlements (`PLT-001`, `PLT-002`)
- `platform.subscriptions.view` — View tenant subscription states & quotas (`PLT-001`, `PLT-002`, `PLT-005`)
- `platform.subscriptions.update` — Apply trial extensions or plan overrides (`PLT-001`, `PLT-005`)
- `platform.revenue.view` — View MRR/ARR and SaaS revenue analytics (`PLT-001`, `PLT-005`, `PLT-006`)
- `platform.invoices.view` — View platform SaaS invoices (`PLT-001`, `PLT-005`, `PLT-006`, `PLT-008`)
- `platform.invoices.export` — Export platform billing/GST reports (`PLT-001`, `PLT-005`, `PLT-006`)
- `platform.invoices.credit_note` — Issue credit notes for SaaS invoices (`PLT-001`, `PLT-005`)
- `platform.payments.view` — View SaaS payment gateway history (`PLT-001`, `PLT-005`, `PLT-006`)
- `platform.payments.reconcile` — Reconcile SaaS gateway payouts (`PLT-001`, `PLT-005`, `PLT-006`)
- `platform.refunds.request` — Initiate SaaS subscription refund request (`PLT-006`)
- `platform.refunds.approve` — Approve SaaS subscription refunds (`PLT-001`, `PLT-005`)
- `platform.tax.configure` — Configure SaaS GST/VAT rules (`PLT-001`, `PLT-005`)
- `platform.usage.view` — Monitor tenant student/branch/storage quotas (`PLT-001`, `PLT-002`, `PLT-005`, `PLT-009`)
- `platform.tickets.view` — View SaaS support tickets (`PLT-001`..`004`)
- `platform.tickets.reply` — Reply to school support tickets (`PLT-001`..`004`)
- `platform.tickets.assign` — Assign support tickets to agents (`PLT-001`..`003`)
- `platform.tickets.manage` — Close/escalate tickets & manage SLAs (`PLT-001`..`003`)
- `platform.leads.view` — View public demo/contact leads (`PLT-001`..`004`)
- `platform.helpcenter.manage` — Author/publish Help Center & Blog articles (`PLT-001`..`003`)
- `platform.announcements.manage` — Publish platform-wide banners/maintenance notices (`PLT-001`, `PLT-002`)
- `platform.settings.configure` — Modify global platform settings (`PLT-001`)
- `platform.roles.assign` — Assign/revoke platform roles within ceiling (`PLT-001`, `PLT-002` scoped)
- `platform.security.view` — View security alerts & brute-force events (`PLT-001`, `PLT-007`, `PLT-008`)
- `platform.security.manage` — Apply IP blocks & security policies (`PLT-001`, `PLT-007`)
- `platform.sessions.revoke` — Force-revoke compromised sessions globally (`PLT-001`, `PLT-007`)
- `platform.accounts.lock` — Lock/unlock compromised platform or owner accounts (`PLT-001`, `PLT-007`)
- `platform.audit.view` — Inspect immutable platform audit logs (`PLT-001`, `PLT-007`, `PLT-008`)
- `platform.audit.export` — Export platform audit logs (`PLT-001`, `PLT-008`)
- `platform.health.view` — View system/DB/Redis uptime telemetry (`PLT-001`, `PLT-009`)
- `platform.queues.view` — Inspect BullMQ queue/DLQ status (`PLT-001`, `PLT-009`)
- `platform.queues.retry` — Safely retry dead-letter background jobs (`PLT-001`, `PLT-009`)
- `platform.backups.view` — View automated backup metadata & checksums (`PLT-001`, `PLT-008`, `PLT-009`)
- `platform.backups.trigger` — Trigger verified backup/DR check (`PLT-001`, `PLT-009`)
- `platform.logs.view_redacted` — View PII-redacted technical diagnostics (`PLT-001`, `PLT-009`)
- `platform.support_access.request` — Request time-boxed `FR-SA-018` tenant support access (`PLT-003`, `PLT-004`)
- `platform.support_access.approve` — Approve time-boxed `FR-SA-018` support access (`PLT-001`, `PLT-003`)

#### B. School Governance, Multi-Branch, Academic Year & Onboarding (`school.*`, `branches.*`, `academic_years.*`, `onboarding.*`)
- `onboarding.manage` — Execute/resume 12-step school onboarding (`SCH-001`)
- `school.view` — View school legal profile & board affiliations (`SCH-001`..`005`, `SCH-037`)
- `school.update` — Update school profile details (`SCH-001`, `SCH-002`)
- `school.configure` — Configure institutional operational policies (`SCH-001`, `SCH-002`)
- `branches.view` — View school branches (`SCH-001`..`005`, `SCH-016`, `SCH-022`, `SCH-037`)
- `branches.create` — Create new branch within plan quota (`SCH-001`, `SCH-002`)
- `branches.update` — Edit assigned branch profile (`SCH-001`, `SCH-002`, `SCH-003`)
- `branches.archive` — Deactivate/archive non-sole branch (`SCH-001`)
- `academic_years.view` — View academic years and switch context (`All School Roles`)
- `academic_years.create` — Create new academic year (`SCH-001`, `SCH-002`, `SCH-004`)
- `academic_years.update` — Edit open academic year terms/dates (`SCH-001`, `SCH-002`)
- `academic_years.archive` — Close/lock historical academic year (`SCH-001`, `SCH-002`, `SCH-004`)
- `academic_years.override` — Audited temporary unlock of closed academic year (`SCH-001`, `SCH-004`)

#### C. Admissions, Students, Parents & Staff (`admissions.*`, `students.*`, `parents.*`, `staff.*`)
- `admissions.view` — View admission enquiries & applications (`SCH-001`..`004`, `SCH-013`, `SCH-014`)
- `admissions.create` — Create admission enquiry/application (`SCH-001`..`003`, `SCH-013`, `SCH-014`, `SCH-034`)
- `admissions.update` — Update application details & verification notes (`SCH-001`..`003`, `SCH-013`, `SCH-014`)
- `admissions.approve` — Approve/reject admission & trigger enrollment conversion (`SCH-001`..`004`, `SCH-013`)
- `admissions.import` — Bulk import admission enquiries/applicants (`SCH-001`, `SCH-002`, `SCH-013`)
- `admissions.export` — Export admission funnel reports (`SCH-001`..`004`, `SCH-013`)
- `students.list` — View minimal student class roster (`SCH-008`..`010`, `SCH-025`..`036` scoped)
- `students.view` — View student profile within authorized scope (`SCH-001`..`008`, `SCH-013`, `SCH-015`, `SCH-016`..`018`)
- `students.view_sensitive` — View masked ID numbers & medical details (`SCH-001`..`004`, `SCH-030` boarders)
- `students.create` — Enroll/create student record (`SCH-001`..`003`, `SCH-013` via conversion)
- `students.update` — Update student profile fields (`SCH-001`..`003`)
- `students.promote` — Execute academic year promotion/detention (`SCH-001`..`004`)
- `students.transfer.request` — Initiate inter-branch or TC transfer (`SCH-002`, `SCH-003`, `SCH-008`)
- `students.transfer.approve` — Approve transfer/withdrawal (`SCH-001`, `SCH-002`, `SCH-004`)
- `students.archive` — Withdraw/graduate/archive student (`SCH-001`, `SCH-002`, `SCH-004`)
- `students.import` — Bulk CSV/Excel student import (`SCH-001`, `SCH-002`)
- `students.export` — Export student directory (`SCH-001`..`004`, logged)
- `parents.view` — View parent/guardian profiles (`SCH-001`..`004`, `SCH-008`, `SCH-013`, `SCH-016`, `SCH-017`)
- `parents.create` — Create/link guardian records (`SCH-001`..`003`, `SCH-013`)
- `parents.update` — Update guardian contact/link flags (`SCH-001`..`003`)
- `parents.invite` — Trigger parent/student portal activation invite (`SCH-001`..`003`)
- `staff.view` — View staff directory (`SCH-001`..`007`, `SCH-022`, `SCH-023`, `SCH-037`)
- `staff.create` — Create staff profiles (`SCH-001`, `SCH-002`, `SCH-022`, `SCH-023`)
- `staff.update` — Update staff details & class/subject mappings (`SCH-001`..`004`, `SCH-022`, `SCH-023`)
- `staff.invite` — Send staff portal invitation (`SCH-001`, `SCH-002`, `SCH-022` scoped)
- `staff.archive` — Deactivate/archive resigned/terminated staff (`SCH-001`, `SCH-002`, `SCH-022`)
- `staff.import` — Bulk import staff directory (`SCH-001`, `SCH-002`, `SCH-022`)
- `staff.export` — Export staff directory (`SCH-001`, `SCH-002`, `SCH-022`)

#### D. Academics, Attendance, Exams & Certificates (`attendance.*`, `classes.*`, `subjects.*`, `timetable.*`, `curriculum.*`, `homework.*`, `exams.*`, `grades.*`, `certificates.*`)
- `attendance.view` — View student attendance records (`SCH-001`..`009`, `SCH-015`)
- `attendance.mark` — Mark daily/period attendance (`SCH-002`..`005`, `SCH-008`..`010`, `SCH-015`)
- `attendance.correct` — Edit attendance within cutoff or submit correction request (`SCH-002`..`005`, `SCH-008`, `SCH-015`)
- `attendance.approve` — Approve post-cutoff attendance corrections (`SCH-001`, `SCH-002`, `SCH-004`, `SCH-015` if delegated)
- `attendance.export` — Export attendance registers (`SCH-001`..`005`, `SCH-008`, `SCH-015`)
- `classes.view` — View classes, sections & capacities (`All Staff Roles`)
- `classes.manage` — Create/update/archive classes, sections & class teachers (`SCH-001`..`005`)
- `subjects.view` — View subjects & allocations (`All Academic Roles`)
- `subjects.manage` — Create/update/assign subjects (`SCH-001`..`006`)
- `timetable.view` — View assigned/published timetables (`All Academic & Portal Roles`)
- `timetable.manage` — Build timetables & assign daily substitutions (`SCH-001`..`006`)
- `timetable.publish` — Publish timetable to teachers/students/parents (`SCH-001`..`005`)
- `curriculum.view` — View syllabus & lesson plans (`SCH-001`..`009`, `SCH-041`)
- `curriculum.manage` — Author/update lesson plans (`SCH-005`..`009`)
- `curriculum.approve` — Review/approve syllabus plans (`SCH-004`..`007`)
- `homework.view` — View homework & submissions (`SCH-001`..`009`, `SCH-039`..`041`)
- `homework.manage` — Create/update/grade homework (`SCH-008`, `SCH-009`)
- `homework.submit` — Submit student assignment (`SCH-041`)
- `exams.view` — View exam schedules & draft marks (`SCH-001`..`009`, `SCH-011`, `SCH-012`)
- `exams.manage` — Configure exam cycles, schedules & invigilation (`SCH-001`..`005`, `SCH-011`)
- `exams.marks.enter` — Enter/save draft exam marks (`SCH-008`, `SCH-009`, `SCH-011`, `SCH-012`)
- `exams.marks.verify` — Verify submitted marks (`SCH-005`, `SCH-007` dept, `SCH-011`)
- `exams.results.approve` — Approve verified exam marks (`SCH-001`, `SCH-004`)
- `exams.results.publish` — Publish & lock results/report cards (`SCH-001`, `SCH-004`, `SCH-011` if delegated)
- `exams.results.unlock` — Audited unlock of published marks (`SCH-001`, `SCH-004`)
- `grades.configure` — Manage grading scales & report card templates (`SCH-001`, `SCH-002`, `SCH-004`, `SCH-011`)
- `grades.view` — View computed grades & report cards (`SCH-001`..`008`, `SCH-011`, `SCH-039`..`041` published only)
- `grades.print` — Generate/print report card PDFs (`SCH-001`..`005`, `SCH-008`, `SCH-011`)
- `certificates.view` — View certificate/ID card records (`SCH-001`..`004`, `SCH-011`, `SCH-035`)
- `certificates.create` — Draft/prepare certificates & ID cards (`SCH-002`, `SCH-003`, `SCH-012` admit cards)
- `certificates.approve` — Approve official TC/Bonafide issuance (`SCH-001`, `SCH-002`, `SCH-004`)
- `certificates.print` — Print/download issued certificates & ID cards (`SCH-001`..`004`, `SCH-011`, `SCH-012`, `SCH-035`)

#### E. Fees, Payments, Accounting, HR & Payroll (`fees.*`, `payments.*`, `accounting.*`, `hr.*`, `payroll.*`)
- `fees.view` — View student fee ledgers & due invoices (`SCH-001`..`003`, `SCH-016`..`019`, `SCH-021`)
- `fees.configure` — Manage fee heads, plans & installments (`SCH-001`, `SCH-016`, `SCH-017`)
- `fees.collect` — Collect offline/counter fees & issue receipts (`SCH-001`, `SCH-016`..`019`)
- `fees.receipt.print` — Print/download fee receipts (`SCH-001`, `SCH-016`..`019`)
- `fees.discount.request` — Request fee discount/concession (`SCH-002`, `SCH-003`, `SCH-017`, `SCH-018`)
- `fees.discount.approve` — Approve/reject fee concession (`SCH-001`, `SCH-004` policy, `SCH-016`)
- `fees.refund.request` — Request fee refund/credit note (`SCH-017`, `SCH-018`)
- `fees.refund.approve` — Approve/reject fee refund (`SCH-001`, `SCH-016`)
- `fees.reminder.send` — Send fee due reminders (`SCH-001`, `SCH-016`..`018`)
- `fees.export` — Export fee collection & defaulter reports (`SCH-001`, `SCH-016`, `SCH-017`, `SCH-021`)
- `payments.view` — View online gateway/UPI payment attempts (`SCH-001`, `SCH-016`..`018`, `SCH-021`)
- `payments.reconcile` — Reconcile gateway settlements & bounced cheques (`SCH-001`, `SCH-016`, `SCH-017`)
- `accounting.view` — View school income/expense ledgers (`SCH-001`, `SCH-016`, `SCH-017`, `SCH-021`)
- `accounting.create` — Create expense/journal vouchers (`SCH-001`, `SCH-016`, `SCH-017`)
- `accounting.update` — Edit draft unapproved vouchers (`SCH-001`, `SCH-016`, `SCH-017`)
- `accounting.approve` — Approve expense vouchers & period closings (`SCH-001`, `SCH-016`)
- `accounting.export` — Export financial statements (`SCH-001`, `SCH-016`, `SCH-017`, `SCH-021`)
- `hr.view` — View staff HR records & leave balances (`SCH-001`, `SCH-002`, `SCH-004`, `SCH-022`, `SCH-023`)
- `hr.attendance.manage` — Record/adjust staff attendance (`SCH-001`, `SCH-002`, `SCH-022`, `SCH-023`)
- `hr.leave.apply` — Apply for own leave (`SCH-024` & all staff)
- `hr.leave.approve` — Approve/reject staff leave requests (`SCH-001`, `SCH-004`, `SCH-022`)
- `hr.export` — Export HR attendance/leave reports (`SCH-001`, `SCH-022`)
- `payroll.view` — View payroll runs & salary structures (`SCH-001`, `SCH-016`, `SCH-020`, `SCH-021`)
- `payroll.configure` — Configure salary templates & statutory components (`SCH-001`, `SCH-020`)
- `payroll.create` — Generate/edit draft monthly payroll run (`SCH-001`, `SCH-020`)
- `payroll.submit` — Submit payroll run for approval (`SCH-020`)
- `payroll.approve` — Approve & lock monthly payroll (`SCH-001`, `SCH-016` SoD)
- `payroll.payslip.publish` — Release payslips to employees (`SCH-001`, `SCH-020`)
- `payroll.export` — Export payroll/bank payout sheets (`SCH-001`, `SCH-020`, `SCH-021` read-only)

#### F. Campus Operations (`library.*`, `transport.*`, `hostel.*`, `inventory.*`, `front_office.*`, `visitors.*`)
- `library.view` — Browse library catalog & circulation (`SCH-001`..`005`, `SCH-025`, `SCH-026`, `SCH-041` catalog)
- `library.manage` — Configure catalog, copy barcoding & policies (`SCH-001`, `SCH-002`, `SCH-025`, `SCH-026` catalog)
- `library.issue` — Issue books to members (`SCH-025`, `SCH-026`)
- `library.return` — Process book returns/renewals (`SCH-025`, `SCH-026`)
- `library.fine.waive` — Waive library overdue fine (`SCH-001`, `SCH-004`, `SCH-025`)
- `library.import` — Bulk import book catalog (`SCH-025`)
- `library.export` — Export circulation & inventory (`SCH-025`)
- `transport.view` — View vehicles, routes & allocations (`SCH-001`..`003`, `SCH-027`..`029`)
- `transport.manage` — Configure vehicles, drivers, routes & assign students (`SCH-001`..`003`, `SCH-027`)
- `transport.trip.log` — Log assigned route trip/boarding status (`SCH-027`..`029`)
- `transport.export` — Export route manifests (`SCH-001`..`003`, `SCH-027`)
- `hostel.view` — View hostels, rooms & boarders (`SCH-001`..`004`, `SCH-030`, `SCH-031`)
- `hostel.manage` — Configure hostels/beds & allocate boarders (`SCH-001`..`003`, `SCH-030`)
- `hostel.rollcall.mark` — Mark daily hostel attendance (`SCH-030`, `SCH-031`)
- `hostel.outpass.manage` — Create/approve/verify out-passes (`SCH-030`, `SCH-031`, `SCH-036` gate verify)
- `hostel.export` — Export hostel occupancy (`SCH-001`..`003`, `SCH-030`)
- `inventory.view` — View items, stock & fixed assets (`SCH-001`..`003`, `SCH-016`, `SCH-032`, `SCH-033`)
- `inventory.manage` — Manage item masters, vendors & branch transfers (`SCH-001`, `SCH-002`, `SCH-032`)
- `inventory.stock.inward` — Record goods receipt (GRN) (`SCH-032`, `SCH-033`)
- `inventory.stock.issue` — Issue stock to staff/departments (`SCH-032`, `SCH-033`)
- `inventory.purchase.request` — Create/submit purchase orders (`SCH-032`)
- `inventory.purchase.approve` — Approve purchase orders (`SCH-001`, `SCH-016`)
- `inventory.export` — Export stock & asset valuation (`SCH-001`, `SCH-016`, `SCH-032`)
- `front_office.view` — View call/courier/enquiry logs (`SCH-001`..`003`, `SCH-034`, `SCH-035`)
- `front_office.manage` — Create/update call, courier & enquiry logs (`SCH-002`, `SCH-003`, `SCH-034`, `SCH-035`)
- `visitors.view` — View campus visitor log (`SCH-001`..`004`, `SCH-034`..`036`)
- `visitors.checkin` — Check-in visitor & print gate pass (`SCH-034`..`036`)
- `visitors.checkout` — Check-out active visitor (`SCH-034`..`036`)

#### G. Engagement, Reporting, Documents, Billing, RBAC, Audit & Backup (`communication.*`, `events.*`, `notifications.*`, `reports.*`, `documents.*`, `billing.*`, `support.*`, `settings.*`, `roles.*`, `audit.*`, `backups.*`, `portal.*`)
- `communication.view` — Read announcements & circulars (`All Authenticated School Roles`)
- `communication.send` — Send scoped class/parent messages (`SCH-001`..`008`, `SCH-038`)
- `communication.publish` — Publish school/branch-wide circulars (`SCH-001`..`004`, `SCH-038`)
- `events.view` — View school calendar & holidays (`All Authenticated School Roles`)
- `events.manage` — Create/update/publish events & holidays (`SCH-001`..`005`, `SCH-038`)
- `notifications.templates.manage` — Configure notification templates (`SCH-001`, `SCH-002`, `SCH-038`)
- `notifications.logs.view` — View delivery logs (`SCH-001`, `SCH-002`, `SCH-037`, `SCH-038`)
- `reports.view` — View analytics dashboards & reports within domain scope (`SCH-001`..`008`, `SCH-011`, `SCH-013`, `SCH-015`..`017`, `SCH-021`..`022`, `SCH-025`, `SCH-027`, `SCH-030`, `SCH-032`)
- `reports.export` — Export authorized domain reports (`SCH-001`..`005`, `SCH-011`, `SCH-013`, `SCH-015`..`017`, `SCH-021`..`022`, `SCH-025`, `SCH-027`, `SCH-030`, `SCH-032`)
- `documents.view` — View/download authorized documents via signed URL (`Scoped per role`)
- `documents.upload` — Upload validated documents (`SCH-001`..`004`, `SCH-013`..`014`, `SCH-022`..`023`)
- `documents.archive` — Archive/remove expired draft documents (`SCH-001`, `SCH-002`, `SCH-022` HR)
- `billing.view` — View school SaaS subscription, quotas & invoices (`SCH-001`, delegated `SCH-016`)
- `billing.manage` — Upgrade/downgrade/pay/cancel SaaS subscription (`SCH-001`)
- `support.tickets.create` — Create & reply to SaaS support tickets (`SCH-001`..`004`, `SCH-037`)
- `support.tickets.manage` — Manage school support tickets & grant consent (`SCH-001`, `SCH-002`, `SCH-037`)
- `settings.view` — View school branding & settings (`SCH-001`, `SCH-002`, `SCH-037`)
- `settings.configure` — Edit branding, prefixes & school settings (`SCH-001`, `SCH-002`, `SCH-037`)
- `roles.view` — View roles & permission matrices (`SCH-001`, `SCH-002`, `SCH-037`)
- `roles.manage` — Create/edit/duplicate custom roles within ceiling (`SCH-001`, `SCH-002`)
- `roles.assign` — Assign/revoke roles to school users within ceiling (`SCH-001`, `SCH-002`, `SCH-003` branch, `SCH-037` delegated)
- `audit.view` — View immutable school security & activity audit logs (`SCH-001`, `SCH-002`, `SCH-021` finance, `SCH-037` security)
- `audit.export` — Export school audit logs (`SCH-001`, `SCH-021` finance)
- `backups.export` — Request full tenant logical archive export (`SCH-001`, `SCH-037` if delegated)
- `portal.child.view` — View linked child profile/attendance/homework/results (`SCH-039`, `SCH-040`)
- `portal.fees.pay` — Initiate online fee payment for linked child (`SCH-039`, `SCH-040` if enabled)
- `portal.leave.request` — Submit student leave request (`SCH-039`, `SCH-040` if enabled)
- `portal.self.view` — View own student portal profile, schedule & results (`SCH-041`)
- `portal.self.profile_update` — Update own permitted staff non-sensitive profile fields (`SCH-024`)

---

## 6. Complete Module Permission Matrix

> Matrix Legend: **R** = Read (`view/list/search`), **C** = Create, **U** = Update, **A/D** = Archive/Delete (`archive` default; `delete` restricted), **AP** = Approve/Reject/Publish, **I/E** = Import/Export/Print, **ADM** = Configure/Manage/Audit.

### 6.1 Public Website, Auth, Onboarding & Platform Administration

| Module / Area | Authorized Roles | R | C | U | A/D | AP | I/E | ADM | Data Access Scope & Sensitive Restrictions |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Public SaaS Website (`FR-WEB-*`)** | Anonymous Visitors, Prospects, School Owners | Public pages | Lead forms, Owner signup | — | — | — | — | `PLT-001`..`003` CMS | Zero tenant data exposed; private app routes `noindex`; spam/rate-limited. |
| **Authentication & Sessions (`FR-AUTH-*`)** | All Registered Users (Owner-only public signup) | Own sessions | Owner signup, invites | Password/MFA | Revoke session | Admin account unlock (`PLT-007`, `SCH-001`/`002`/`037`) | — | `PLT-007`, `SCH-037` | Hashes, OTPs, tokens never readable via any UI/API; MFA mandatory for `PLT-*`. |
| **School Onboarding (`FR-ONB-*`)** | `SCH-001` (Owner), `PLT-001`/`002` (Approval) | Own draft | Steps 1–11 | Steps 1–11 | — | `PLT-001`/`002` (`FR-SA-003`) | — | `PLT-001` | Strictly scoped to creating owner's pending `schoolId`; idempotent activation. |
| **Platform Super Admin (`FR-SA-*`)** | `PLT-001`..`PLT-009` (per Section 3) | Scoped by `PLT-*` | Plans, tickets, notices | Plans, subs, settings | Archive plan only | School approve/suspend, refunds, break-glass | SaaS invoices, audit (`PLT-001`/`005`/`006`/`008`) | `PLT-001`, `PLT-007` | Zero default tenant PII; `FR-SA-018` requires ticket + justification + expiry + audit. |

### 6.2 Core Tenant Governance & Administration (Modules 1–3, 33–38)

| # | Module | Authorized Roles | R | C | U | A/D | AP | I/E | ADM | Data Access Scope & Sensitive Field Restrictions |
| :-: | :--- | :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **1** | **School Administration** | `SCH-001`..`005`, `SCH-037` | `001`..`005`, `037` | `001` | `001`..`002` | — | — | — | `001`..`002` | Active `schoolId`; legal/trust IDs editable by Owner/Admin only. |
| **2** | **Multi-Branch Management** | `SCH-001`..`005`, `016`, `022`, `037` | `001`..`005`, `016`, `022`, `037` | `001`..`002` | `001`..`003` (own) | `001` (archive) | `001` | — | `001`..`002` | Branch-scoped staff see only assigned `branchIds[]`; plan `maxBranches` enforced. |
| **3** | **Academic Year Management** | All Staff (read), `SCH-001`..`004` (manage) | All School Roles | `001`..`002`, `004` | `001`..`002` | `001`..`002` (close/lock) | `001`, `004` (override) | — | `001`..`002` | Closed years read-only; override requires reason + audit. |
| **33** | **Subscription and Billing** | `SCH-001` (`SCH-016` view if delegated) | `001`, `016` (delegated) | `001` (checkout) | `001` (plan change) | `001` (cancel) | `001` | `001` (PDF invoices) | `001` | Gateway tokens masked; non-owners blocked from cancelling/changing plans. |
| **34** | **Help and Support** | `SCH-001`..`004`, `037` | `001`..`004`, `037` | `001`..`004`, `037` | `001`..`004`, `037` | — | `001` (support consent) | — | `001`, `002`, `037` | Tenant-scoped tickets only; internal SaaS notes hidden. |
| **35** | **School Branding and Settings** | `SCH-001`, `002`, `037` | `001`, `002`, `037` | — | `001`, `002`, `037` | — | — | — | `001`, `002`, `037` | Branding tokens sanitized; gateway API secrets masked after save. |
| **36** | **User Roles and Permissions** | `SCH-001`, `002`, `037` (delegated) | `001`, `002`, `037` | `001`, `002` | `001`, `002` | `001`, `002` (custom only) | `001`, `002` (assign) | — | `001`, `002` | Cannot edit `SCHOOL_OWNER` or escalate past own permissions. |
| **37** | **Security and Audit Logs** | `SCH-001`, `002`, `021` (finance), `037` (sec) | `001`, `002`, `021`, `037` | — (System only) | — (Immutable) | — (Immutable) | — | `001`, `021` (audit export) | `001`, `037` (sessions) | Strictly append-only; passwords/tokens/OTPs never logged. |
| **38** | **Backup and Recovery** | `SCH-001` (`037` if delegated) | `001`, `037` | `001` (export job) | — | — | `001` | `001` (archive download) | `PLT-001`/`009` (DR) | Exports strictly scoped to `schoolId`; short-lived encrypted download URL. |

### 6.3 Admissions, Students, Parents & Staff (Modules 4–7)

| # | Module | Authorized Roles | R | C | U | A/D | AP | I/E | ADM | Data Access Scope & Sensitive Field Restrictions |
| :-: | :--- | :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **4** | **Admissions** | `001`..`004`, `013`, `014`, `034` (enquiry) | `001`..`004`, `013`, `014`, `034` | `001`..`003`, `013`, `014`, `034` | `001`..`003`, `013`, `014` | `001`, `002` (archive) | `001`..`004`, `013` | `001`..`004`, `013` | `001`, `002`, `013` | Branch & cycle scoped; applicant KYC docs restricted to `001`..`003`, `013`, `014`. |
| **5** | **Students** | `001`..`010`, `013`, `015`..`018`, `025`..`031`, `034`, `039`..`041` | Full: `001`..`008`; Minimal: `009`..`010`, `025`..`031`, `034`; Self/Child: `039`..`041` | `001`..`003`, `013` | `001`..`003` | `001`, `002`, `004` (withdraw/archive) | `001`..`004` (promote/TC) | `001`..`004` | `001`, `002` | Medical & national ID fields restricted to `001`..`004` (plus boarder allergy flags for `030`). |
| **6** | **Parents and Guardians** | `001`..`004`, `008`, `013`, `016`..`018`, `039`..`040` | `001`..`004`, `008`, `013`, `016`..`018`; Self: `039`..`040` | `001`..`003`, `013` | `001`..`003` | `001`, `002` (unlink/archive) | — | `001`..`003` | `001`..`003` (invite) | `008` sees assigned class parents only; `039`/`040` see own linked records only. |
| **7** | **Teachers and Staff** | `001`..`007`, `022`..`024`, `037` | `001`..`007`, `022`, `023`, `037`; Self: `024` | `001`, `002`, `022`, `023` | `001`..`004`, `022`, `023` | `001`, `002`, `022` (archive) | `001`, `002`, `022` | `001`, `002`, `022` | `001`, `002`, `022`, `037` | Salary, bank & confidential KYC hidden from `003`..`007`, `037` unless HR/Payroll granted. |

### 6.4 Academics, Attendance, Exams & Certificates (Modules 8–15, 27)

| # | Module | Authorized Roles | R | C | U | A/D | AP | I/E | ADM | Data Access Scope & Sensitive Field Restrictions |
| :-: | :--- | :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **8** | **Attendance** | `001`..`010`, `015`, `039`..`041` | `001`..`009`, `015`; Self/Child: `039`..`041` | `002`..`005`, `008`..`010`, `015` | `002`..`005`, `008`, `015` (cutoff) | — (Audit history) | `001`, `002`, `004`, `015` (delegated) | `001`..`005`, `008`, `015` | `001`, `002`, `004` | Teachers scoped to assigned class/subject/slot; post-cutoff edits audited (`BR-006`). |
| **9** | **Classes and Sections** | `001`..`015`, `038` | All School Staff | `001`..`005` | `001`..`005` | `001`..`003` (archive) | — | `001`..`005` | `001`..`005` | Occupied section cannot be deleted; scoped to branch & academic year. |
| **10** | **Subjects** | `001`..`012`, `039`..`041` (enrolled) | All Academic & Portal | `001`..`006` | `001`..`006` | `001`..`004` (archive) | — | `001`..`005` | `001`..`006` | Subjects linked to exam marks cannot be hard-deleted. |
| **11** | **Timetable** | `001`..`010`, `039`..`041` | `001`..`010`, `039`..`041` (published) | `001`..`006` | `001`..`006` | `001`..`005` | `001`..`005` (publish) | `001`..`006` (print) | `001`..`005` | `009`/`010`/`041` view own/assigned timetables only. |
| **12** | **Curriculum and Lesson Planning** | `001`..`009`, `041` (published) | `001`..`009`, `041` (published) | `005`..`009` | `005`..`009` | `005`..`007` | `004`..`007` | `004`..`007` | `004`..`006` | Draft lesson plans hidden from students until published. |
| **13** | **Homework and Assignments** | `001`..`009`, `039`..`041` | `001`..`009`, `039`..`041` | `008`, `009`, `041` (submit) | `008`, `009` | `008`, `009` | — | `008`, `009` (download) | `004`..`006` | Scoped strictly to target class/section/subject; parents/students see own class only. |
| **14** | **Examinations** | `001`..`009`, `011`, `012`, `039`..`041` (schedule/published) | `001`..`009`, `011`, `012`, `039`..`041` | `001`..`005`, `011` | `008`, `009`, `011`, `012` (draft marks) | — (Locked after publish) | `001`, `004` (`005`/`007`/`011` verify) | `001`..`005`, `011` | `001`, `004`, `011` | Draft/unpublished marks strictly blocked from `039`..`041` and finance/ops roles. |
| **15** | **Grades and Report Cards** | `001`..`008`, `011`, `039`..`041` (published) | `001`..`008`, `011`, `039`..`041` (published) | `001`, `004`, `011` | `008` (remarks draft) | — | `001`, `004` (`011` if delegated) | `001`..`005`, `008`, `011`, `039`..`041` (own PDF) | `001`, `004`, `011` | `039`..`041` access ONLY `PUBLISHED` report cards for own student(s). |
| **27** | **Certificates and ID Cards** | `001`..`004`, `011`, `012`, `035` | `001`..`004`, `011`, `035` | `001`..`003`, `011`, `012` | `001`..`003` | — (Serialized audit) | `001`, `002`, `004` (TC) | `001`..`004`, `011`, `012`, `035` (print) | `001`, `002` | TC requires clearance check/override (`BR-004`); serial numbers immutable. |

### 6.5 Finance, HR & Payroll (Modules 16–20)

| # | Module | Authorized Roles | R | C | U | A/D | AP | I/E | ADM | Data Access Scope & Sensitive Field Restrictions |
| :-: | :--- | :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **16** | **Fees** | `001`..`003`, `016`..`019`, `021`, `039`, `040` (if enabled) | `001`..`003`, `016`..`019`, `021`; Own: `039`, `040` | `001`, `016`..`019` (collect/inv) | `001`, `016`, `017` (unpaid structures) | **None** (Receipts immutable; use reversal/credit note) | `001`, `004` (policy), `016` (discounts/refunds) | `001`, `016`..`019` (print), `021` (export) | `001`, `016`, `017` | Cashier `019` shift-only, no discounts/refunds; SoD on discounts & refunds. |
| **17** | **Online Payments** | `001`, `016`..`018`, `021`, `039`, `040` (if enabled) | `001`, `016`..`018`, `021`; Own: `039`, `040` | `039`, `040` (checkout) | System webhook / `016`..`017` reconcile | **None** (Immutable payment ledger) | `001`, `016` (gateway refund) | `001`, `016`, `017`, `021` | `001`, `016` | Gateway secret keys & full card/UPI details never stored/exposed. |
| **18** | **Accounting and Expenses** | `001`, `016`, `017`, `021` | `001`, `016`, `017`, `021` | `001`, `016`, `017` | `001`, `016`, `017` (drafts only) | **None** (Approved vouchers immutable) | `001`, `016` | `001`, `016`, `017`, `021` | `001`, `016` | Strict SoD on expense approval; bank details masked on list views. |
| **19** | **HR** | `001`, `002`, `004`, `022`..`024` | `001`, `002`, `004`, `022`, `023`; Self: `024` | `001`, `002`, `022`, `023`, `024` (leave) | `001`, `002`, `022`, `023` | `001`, `002`, `022` (archive) | `001`, `004`, `022` (leave) | `001`, `022` | `001`, `022` | Confidential HR docs hidden from non-HR roles; `024` sees own only. |
| **20** | **Payroll** | `001`, `016`, `020`, `021`, `024` (own payslip) | `001`, `016`, `020`, `021`; Self: `024` | `001`, `020` | `001`, `020` (draft run only) | **None** (Approved run immutable) | `001`, `016` (`BR-014`) | `001`, `020`, `021`; Self PDF: `024` | `001`, `020` | Salaries & bank accounts completely inaccessible to `003`..`015`, `025`..`041`. |

### 6.6 Campus Operations & Engagement (Modules 21–26, 28–32)

| # | Module | Authorized Roles | R | C | U | A/D | AP | I/E | ADM | Data Access Scope & Sensitive Field Restrictions |
| :-: | :--- | :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **21** | **Library** | `001`..`005`, `025`, `026`, `041` (catalog/own) | `001`..`005`, `025`, `026`, `041` | `025`, `026` | `025`, `026` | `025` (archive) | `001`, `004`, `025` (fine waive) | `025` | `001`, `002`, `025` | Borrower lookup excludes parent financial/medical/exam records. |
| **22** | **Transport** | `001`..`003`, `027`..`029`, `039`..`041` (own route) | `001`..`003`, `027`..`029`, `039`..`041` | `001`..`003`, `027` | `001`..`003`, `027`, `028`..`029` (trip log) | `001`..`003`, `027` | `001`, `027` | `001`..`003`, `027` | `001`, `002`, `027` | `028`/`029` see assigned route riders + emergency contact only. |
| **23** | **Hostel** | `001`..`004`, `030`, `031`, `036` (gate out-pass), `039`..`041` (own) | `001`..`004`, `030`, `031`, `036`, `039`..`041` | `001`..`003`, `030`, `031` | `001`..`003`, `030`, `031` | `001`..`003`, `030` | `030`, `031` (routine out-pass) | `001`..`003`, `030`, `031` (print) | `001`, `002`, `030` | Warden `031` scoped strictly to assigned hostel wing; zero day-scholar access. |
| **24** | **Inventory and Assets** | `001`..`003`, `016`, `032`, `033` | `001`..`003`, `016`, `032`, `033` | `032`, `033` | `032`, `033` | `001`, `032` (archive) | `001`, `016` (POs), `032` (issues) | `001`, `016`, `032` | `001`, `002`, `032` | `033` Storekeeper cannot approve POs or edit vendor banking info. |
| **25** | **Front Office** | `001`..`003`, `013`, `014`, `034`, `035` | `001`..`003`, `013`, `014`, `034`, `035` | `002`, `003`, `034`, `035` | `002`, `003`, `034`, `035` | `001`, `002` (archive) | — | `001`..`003`, `034`, `035` | `001`, `002` | Cannot export bulk parent/student directory. |
| **26** | **Visitors** | `001`..`004`, `034`..`036` | `001`..`004`, `034`..`036` | `034`..`036` | `034`..`036` (checkout) | **None** (Audit retained per `NFR-SEC-018`) | — | `034`, `035` (pass print) | `001`, `002` | Visitor ID scans encrypted & auto-masked after check-in; gate `036` sees active passes only. |
| **28** | **Communication** | All School Roles (receive); `001`..`008`, `038` (send) | All Authenticated School | `001`..`008`, `038` | `001`..`004`, `038` (drafts) | `001`..`004`, `038` (unpublish) | `001`, `004`, `038` | — | `001`, `002`, `038` | Teachers message assigned classes only; parents cannot message other parents. |
| **29** | **Events and Calendar** | All School Roles | All Authenticated School | `001`..`005`, `038` | `001`..`005`, `038` | `001`..`004`, `038` | `001`, `004`, `038` | `All` (ICS/print) | `001`, `002`, `004` | Targeted by branch/class/role visibility. |
| **30** | **Notifications** | System Workers + `001`, `002`, `037`, `038` (logs/templates) | All (own inbox); `001`, `002`, `037`, `038` (logs) | System / `038` | `001`, `002`, `038` (templates) | — | — | — | `001`, `002`, `038` | Push payloads omit child PII on lock screen (`FR-INT-006`). |
| **31** | **Reports and Analytics** | Domain-Scoped Staff (`001`..`008`, `011`, `013`, `015`..`017`, `020`..`022`, `025`, `027`, `030`, `032`) | Scoped per role | — | — | — | — | Scoped per role (`reports.export`) | `001` | Every report enforces `schoolId` + `branchId` + module RBAC + audit log on export. |
| **32** | **Document Management** | Scoped per role (`001`..`004`, `013`, `014`, `022`, `023`, `039`..`041` own) | Scoped per owner/dept | `001`..`004`, `013`, `014`, `022`, `023` | `001`..`003`, `022` | `001`, `002`, `022` (archive) | — | Signed URL download only | `001`, `002`, `037` | Private tenant bucket (`tenants/{schoolId}/...`); HR docs isolated from Academic/Fee staff. |

---

## 7. Multi-Tenant Access Control & Cross-School Boundaries

### 7.1 Hierarchical Isolation Boundaries

1. **Platform vs. School**: `PLT-*` users operate in the Platform scope; `SCH-*` users operate strictly within verified `schoolId`. Neither can cross into the other's domain except via justified, time-boxed `FR-SA-018` break-glass support.
2. **School A vs. School B**: Every record carries `schoolId`. API queries derive `schoolId` exclusively from the server-verified session/token context—never from request body/query overrides.
3. **Branch Isolation**: `BRANCH_ADMIN` and branch-assigned staff access only records belonging to `branchId ∈ membership.branchIds`.
4. **Academic Year Isolation**: Active vs. closed academic years (`academicYearId`). Closed years automatically enforce read-only mode across writes unless an audited `academic_years.override` is active (`BR-002`).
5. **Department / Class / Section / Subject Isolation**:
   - `DEPARTMENT_HEAD` sees only assigned department subjects/teachers.
   - `CLASS_TEACHER` accesses only assigned class-section(s); `SUBJECT_TEACHER` accesses only assigned `(classId, sectionId, subjectId)` tuples; `SUBSTITUTE_TEACHER` accesses only active `(date, period, classId, sectionId)` slots.
6. **Operational & Financial Departmental Isolation**:
   - `ACCOUNTANT` / `FINANCE_MANAGER` cannot access confidential draft/moderated exam marks or teacher lesson plans unless separately granted an academic role.
   - `DRIVER` / `TRANSPORT_ATTENDANT` see only assigned route/stop student roster and emergency pickup phone.
   - `LIBRARIAN` / `LIBRARY_ASSISTANT` see only borrower identity metadata required for circulation (`name`, `admissionNo`/`empNo`, `class`, `photo`).
7. **Individual / Portal Isolation**:
   - `PARENT` / `GUARDIAN` access only verified linked children (`linkedStudentIds[]`) within that school (`FR-PAR-001`).
   - `STUDENT` accesses only own record (`selfStudentId`), own timetable/homework, and `PUBLISHED` results.

### 7.2 Multiple School Memberships & Secure Switching

- One user account (`User.id`, unique email/mobile) may hold independent `TenantMembership` records across multiple schools (e.g., trustee owning two schools, visiting music teacher, parent with children in School A and School B).
- **Zero Permission Bleed**: Permissions, roles, branch assignments, and preferences are bound to `(userId, schoolId)` on `TenantMembership`—**never** globally on `User` and **never** merged across schools.
- **Server-Validated Switching (`FR-AUTH-017`, `FR-MT-013`)**:
  1. User requests switch to `(targetSchoolId, targetBranchId)`.
  2. Server verifies active `TenantMembership` (`status = ACTIVE`, school `status != SUSPENDED`) and branch authorization (`targetBranchId ∈ membership.branchIds`).
  3. Server rotates session context claims (`activeSchoolId`, `activeBranchId`), logs switch event in `FR-AUD-001`, and instructs frontend to purge tenant query caches and reload target branding/navigation.
  4. Multi-tab safety: Client sends `X-Active-School-Id` / context header matched against server session; mismatch returns `409 Context Changed — Reload Required` rather than writing into the wrong school.

---

## 8. Role Assignment, Custom Roles & Effective Permission Calculation

### 8.1 Custom Role Lifecycle (`FR-RBAC-001`)

| Capability | Rules & Constraints |
| :--- | :--- |
| **Create / Edit / Duplicate Custom Roles** | `SCHOOL_OWNER` (and `SCHOOL_ADMIN` within delegation ceiling) can create custom roles from scratch or duplicate an existing system/catalog template, naming it uniquely per `schoolId`. |
| **Protect Essential System Roles** | `PLATFORM_SUPER_ADMIN`, `SCHOOL_OWNER`, `PARENT`, `GUARDIAN`, and `STUDENT` system permission cores are immutable against destructive edits/deletion. Schools cannot remove critical governance permissions from `SCHOOL_OWNER`. |
| **Assign / Remove / Multiple Roles** | A user membership may hold multiple roles (e.g., `CLASS_TEACHER` + `EXAM_COORDINATOR`, or `STAFF_MEMBER` + `LIBRARIAN`). Removing a role immediately invalidates cached permissions & forces session permission refresh. |
| **Temporary & Delegated Roles** | Roles or supplemental permissions can be granted with `effectiveFrom`, `expiresAt`, `delegatedBy`, and `reason` (e.g., Acting Principal for 10 days, Substitute Teacher for 2 days). Expired grants auto-deactivate without manual intervention. |
| **Department & Branch Scoping** | Every role assignment binds an explicit scope (`ALL_BRANCHES` or `branchIds[]`, plus optional `departmentIds[]` / `classSectionIds[]`). |
| **Anti-Privilege Escalation** | **Hard Rule**: Actor `A` cannot create a role or assign a permission `P` unless `A` possesses `P` AND `P` is inside `A`'s delegable scope. No non-Owner can assign `SCHOOL_OWNER` or grant `roles.manage`/`audit.view`/`payroll.approve` unless already authorized by the Owner. |
| **Role Change History** | Every role creation, permission toggle, assignment, delegation, expiry, or revocation writes an immutable `FR-AUD-001` record with actor, target user/role, before/after diff, and timestamp. |

### 8.2 Effective Permission Calculation & Conflict Resolution

When a user holds multiple roles or overlapping scopes inside the same school, effective authorization is evaluated in strict precedence order (highest priority first):

1. **Tenant & Account Lock Check**: Account `LOCKED`/`SUSPENDED` OR School `SUSPENDED` -> **DENY ALL**.
2. **Subscription Entitlement Check**: Module/feature not included in school's active plan (or plan `EXPIRED` for mutations) -> **DENY** (`403 Plan Restriction`).
3. **Explicit Security / Immutability Policy**: Immutable records (audit logs, finalized receipts, approved payroll, locked published exams) and SoD anti-self-approval rules -> **DENY** regardless of role grants.
4. **Explicit Deny Overrides**: Any explicit restriction/denial on a user membership or branch policy overrides role grants -> **DENY**.
5. **Contextual Scope Match**: Requested resource's `schoolId`, `branchId`, `academicYearId`, `departmentId`, `classId/sectionId/subjectId`, or `linkedStudentId` must fall within the union of active, non-expired (`now < expiresAt`) role scopes granting that permission -> **ALLOW ONLY FOR INTERSECTING SCOPES** (a permission granted on Branch A does **not** carry over to a role held on Branch B).
6. **Default Fallback**: **DENY**.

---

## 9. Account Creation, Invitation & Lifecycle Workflows

> Privacy Rule: Never use real student, parent, or staff PII in development, seeds, or tests (`AGENTS.md` Rule 9).

| User Persona | Provisioning Path | Verification & Activation | Lifecycle, Suspension, Termination & Recovery |
| :--- | :--- | :--- | :--- |
| **Platform Admins (`PLT-001`..`009`)** | Protected internal bootstrap / dual-authorized `PLT-001` invitation only; **no public signup**. | Mandatory email verification + mandatory **TOTP MFA** enrollment on first login. | Suspended/revoked by `PLT-001`/`PLT-007` with immediate global session revocation (`FR-AUTH-009`). |
| **School Owner (`SCH-001`)** | Public self-registration (`FR-AUTH-001`) during Onboarding Step 1 (or verified ownership transfer). | Mandatory Email verification + Mobile OTP verification (`FR-AUTH-002`..`004`) + optional Super Admin approval (`FR-SA-003`). | Protected against accidental self-deletion; account recovery requires high-assurance Platform KYC (`FR-AUTH-011`). |
| **School Admins & Principals (`SCH-002`..`005`)** | Invited exclusively by `SCHOOL_OWNER` (or delegated `SCHOOL_ADMIN` for non-Owner roles) via signed invite link (`FR-AUTH-013`). | Invite expires in 72h (configurable); requires email/mobile verification + MFA if school policy mandates. | Suspended immediately by `SCHOOL_OWNER`; sessions revoked in Redis/DB immediately. |
| **Teachers & Staff (`SCH-006`..`038`)** | Created in Staff Directory (`FR-STF-001`), then sent time-limited invite (`FR-AUTH-013`) specifying `schoolId`, `branchIds[]`, and `roleIds[]`. | If email/mobile already exists in another school, user authenticates existing identity and explicitly accepts the new `TenantMembership` (prevents duplicate global accounts). | **Resignation/Termination**: Archiving/deactivating staff immediately revokes all active school sessions and tokens for that `schoolId` while preserving historical attendance/marks/payroll records (`BR-015`). |
| **Parents & Guardians (`SCH-039`..`040`)** | Created/linked to student in SIS (`FR-PAR-001`); school sends activation invite (`FR-AUTH-014`). **Never public self-signup.** | **Parent-Child Linkage Verification**: Activation requires OTP to school-registered phone/email + verification challenge (e.g., student admission number + DOB) before activating linked child view. | Duplicate guardian phone/email prompts linking to existing guardian profile; primary legal parent or `SCHOOL_ADMIN` can revoke secondary guardian access immediately. |
| **Students (`SCH-041`)** | Provisioned from SIS (`FR-STU-001`) when student portal access is enabled by school/grade policy. **Never public self-signup.** | Activated via school-issued invite + OTP/parent-verified activation code (`FR-AUTH-014`). | Deactivated/archived automatically upon `WITHDRAWN`, `TRANSFERRED`, or `GRADUATED` status (`BR-004`, `BR-005`). |

---

## 10. Role-Based Dashboard Access & Context Switching

### 10.1 Post-Login Redirection & Context Selection

1. **Single Context**: User authenticates -> server resolves `(activeSchoolId, activeBranchId, activeRoles[])` -> redirects directly to highest-priority permitted dashboard (`FR-AUTH-015`):
   - `PLT-*` -> `/platform` (`FR-DASH-001`)
   - `SCHOOL_OWNER` -> `/app/dashboard/owner` (`FR-DASH-002`)
   - `SCHOOL_ADMIN` / `BRANCH_ADMIN` -> `/app/dashboard/admin` (`FR-DASH-003`)
   - `PRINCIPAL` -> `/app/dashboard/principal` (`FR-DASH-004`)
   - `VICE_PRINCIPAL` -> `/app/dashboard/vice-principal` (`FR-DASH-005`)
   - `CLASS_TEACHER` / `SUBJECT_TEACHER` / `SUBSTITUTE_TEACHER` -> `/app/dashboard/teacher` (`FR-DASH-006`)
   - `FINANCE_MANAGER` / `ACCOUNTANT` / `FEE_COLLECTION_EXEC` -> `/app/dashboard/finance` (`FR-DASH-007`)
   - `HR_MANAGER` / `HR_EXECUTIVE` -> `/app/dashboard/hr` (`FR-DASH-008`)
   - `LIBRARIAN` / `LIBRARY_ASSISTANT` -> `/app/dashboard/library` (`FR-DASH-009`)
   - `TRANSPORT_MANAGER` -> `/app/dashboard/transport` (`FR-DASH-010`)
   - `HOSTEL_MANAGER` / `HOSTEL_WARDEN` -> `/app/dashboard/hostel` (`FR-DASH-011`)
   - `RECEPTIONIST` / `FRONT_OFFICE_EXEC` -> `/app/dashboard/front-office` (`FR-DASH-012`)
   - `PARENT` / `GUARDIAN` -> `/parent` (`FR-DASH-013`)
   - `STUDENT` -> `/student` (`FR-DASH-014`)
   - Specialized / Custom / Multi-hat Staff -> `/app/dashboard` (`FR-DASH-015` adaptive layout)
2. **Multiple School Memberships / Multiple Roles**:
   - If user belongs to >=2 schools, login presents a secure **School Context Picker** (or defaults to last active verified school with header switcher).
   - If user holds multiple roles in one school (e.g., `CLASS_TEACHER` + `EXAM_COORDINATOR`), dashboard either composes permitted widgets cleanly or offers a **Role Perspective Switcher** in the header without expanding permissions beyond authorized roles.
3. **Dashboard Element Filtering**: Statistics, Recharts charts, quick actions, sidebar menu items, header search/switchers, notifications, recent activity, reports, calendar events, and profile settings are filtered server-side before serialization. Hidden sidebar items remain strictly guarded on backend API routes (`403 Forbidden`).

---

## 11. Maker-Checker & Approval Workflows (`APPR-001`..`APPR-020`)

> **Anti-Self-Approval Rule**: For all financial, examination, privilege, and tenant-suspension workflows (`APPR-006`..`012`, `APPR-015`..`019`), the **Initiator cannot approve their own request** when strict Separation of Duties applies (only sole-owner small-school exceptions must be explicitly configured and flagged in Audit Logs).

| ID | Workflow | Initiator | Reviewer | Approver | Rejection Authority | Status Lifecycle | Escalation & Failure Handling | Audit Requirements |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **APPR-001** | **Student Admission** | `ADMISSION_EXEC` / `RECEPTIONIST` | `ADMISSION_MANAGER` | `ADMISSION_MANAGER` / `PRINCIPAL` / `SCHOOL_ADMIN` | Approver | `ENQUIRY -> APPLIED -> VERIFIED -> APPROVED/WAITLISTED/REJECTED -> ENROLLED` | Duplicate/seat-full blocks atomic enrollment cleanly; rejection logs reason. | Actor, doc check status, seat allocation, timestamp. |
| **APPR-002** | **Student Transfer (Branch / TC)** | `SCHOOL_ADMIN` / `BRANCH_ADMIN` / `CLASS_TEACHER` | `ACCOUNTANT` & `LIBRARIAN` (clearance) | `PRINCIPAL` / `SCHOOL_OWNER` / `SCHOOL_ADMIN` | Approver | `REQUESTED -> CLEARANCE_CHECK -> APPROVED -> TRANSFERRED` | Unpaid fees/books block TC unless explicit override permission + reason used (`BR-004`). | Clearance snapshot, override reason, TC serial no. |
| **APPR-003** | **Student Withdrawal** | `PARENT` (request) / `SCHOOL_ADMIN` | `ACCOUNTANT` / `CLASS_TEACHER` | `PRINCIPAL` / `SCHOOL_OWNER` / `SCHOOL_ADMIN` | Approver | `REQUESTED -> CLEARANCE_CHECK -> APPROVED -> WITHDRAWN` | Frees student quota slot cleanly (`BR-005`); preserves read-only historical ledger. | Effective date, reason, approver ID. |
| **APPR-004** | **Student Promotion** | `CLASS_TEACHER` / `SCHOOL_ADMIN` | `EXAM_COORDINATOR` / `VICE_PRINCIPAL` | `PRINCIPAL` / `SCHOOL_ADMIN` / `SCHOOL_OWNER` | Approver | `ELIGIBLE_DRAFT -> REVIEWED -> APPROVED -> PROMOTED` | Duplicate target-year promotion prevented transactionally (`BR-003`). | Batch/student IDs, promoted/detained status, actor. |
| **APPR-005** | **Attendance Correction (Post-Cutoff)** | `CLASS_TEACHER` / `SUBJECT_TEACHER` / `ATTENDANCE_COORD` | `ATTENDANCE_COORD` | `PRINCIPAL` / `SCHOOL_ADMIN` / `SCHOOL_OWNER` | Approver | `REQUESTED -> APPROVED/REJECTED` | Closed academic year or holiday blocks edit unless audited override (`BR-006`). | `oldStatus`, `newStatus`, reason, requester, approver. |
| **APPR-006** | **Fee Discounts** | `ACCOUNTANT` / `FEE_EXEC` / `SCHOOL_ADMIN` | `FINANCE_MANAGER` | `FINANCE_MANAGER` / `PRINCIPAL` / `SCHOOL_OWNER` | Approver | `REQUESTED -> APPROVED/REJECTED` | Exceeding slab threshold escalates to `SCHOOL_OWNER`; self-approval blocked (`BR-008`). | Student, invoice, amount/%, category, approver. |
| **APPR-007** | **Fee Concessions / Scholarships** | `ADMISSION_MGR` / `ACCOUNTANT` / `SCHOOL_ADMIN` | `FINANCE_MANAGER` | `PRINCIPAL` / `SCHOOL_OWNER` | Approver | `APPLIED -> VERIFIED -> APPROVED/REJECTED -> ACTIVE` | Cannot exceed fee head total; revocation never alters settled receipts (`BR-008`). | Supporting doc ref, concession rule, approver. |
| **APPR-008** | **Fee Refunds** | `ACCOUNTANT` / `FEE_EXEC` | `FINANCE_MANAGER` | `FINANCE_MANAGER` / `SCHOOL_OWNER` (high value) | Approver | `REQUESTED -> APPROVED -> PROCESSING -> REFUNDED/FAILED` | Cannot exceed net settled payment; gateway refund failure stays `FAILED` for safe retry (`BR-011`). | Original receipt ID, refund ref, mode, approver, reason. |
| **APPR-009** | **Financial Adjustments / Dishonored Cheque Reversals** | `ACCOUNTANT` | `FINANCE_MANAGER` | `FINANCE_MANAGER` / `SCHOOL_OWNER` | Approver | `DRAFT -> REVIEWED -> POSTED/REJECTED` | Original receipt never deleted; reversal voucher created (`BR-012`). | Linked voucher/receipt IDs, before/after balance. |
| **APPR-010** | **Expense Approval** | `ACCOUNTANT` / `INVENTORY_MGR` | `FINANCE_MANAGER` | `FINANCE_MANAGER` / `SCHOOL_OWNER` (tier limit) | Approver | `DRAFT -> SUBMITTED -> APPROVED/REJECTED -> PAID` | High-value expense escalates to `SCHOOL_OWNER`; self-approval blocked. | Vendor, invoice no, amount, approver. |
| **APPR-011** | **Payroll Approval** | `PAYROLL_MANAGER` | `HR_MANAGER` / `ACCOUNTANT` | `SCHOOL_OWNER` / `FINANCE_MANAGER` | Approver | `DRAFT -> REVIEWED -> APPROVED -> PAID` | Missing bank/tax info blocks run finalization; locked run immutable (`BR-014`). | Run month, headcount, totals, reviewer, approver. |
| **APPR-012** | **Examination Result Approval** | `CLASS_TEACHER` / `SUBJECT_TEACHER` | `DEPT_HEAD` / `VICE_PRINCIPAL` / `EXAM_COORD` | `PRINCIPAL` / `SCHOOL_OWNER` | `EXAM_COORD` / `PRINCIPAL` | `DRAFT -> SUBMITTED -> VERIFIED -> APPROVED` | Missing marks alert before approval; locked against silent edits (`BR-007`). | Exam ID, subject/class, verifier, approver. |
| **APPR-013** | **Report Card Publication** | `EXAM_COORDINATOR` | `VICE_PRINCIPAL` | `PRINCIPAL` / `SCHOOL_OWNER` | `PRINCIPAL` | `APPROVED_MARKS -> GENERATED -> PUBLISHED` | Unapproved marks strictly block publication; unpublish requires audit unlock (`BR-007`). | Publication timestamp, batch count, publisher ID. |
| **APPR-014** | **Certificate Issuance (TC / Bonafide)** | `SCHOOL_ADMIN` / `FRONT_OFFICE` | `ACCOUNTANT` / `LIBRARIAN` | `PRINCIPAL` / `SCHOOL_OWNER` / `SCHOOL_ADMIN` | Approver | `REQUESTED -> CLEARANCE -> APPROVED -> ISSUED` | Serial number assigned atomically; duplicate active TC blocked (`FR-CRT-001`). | Certificate serial no, student ID, clearance state. |
| **APPR-015** | **Inventory Purchases (PO)** | `INVENTORY_MANAGER` | `ACCOUNTANT` | `FINANCE_MANAGER` / `SCHOOL_OWNER` | Approver | `DRAFT -> SUBMITTED -> APPROVED/REJECTED -> ORDERED -> RECEIVED` | Storekeeper cannot approve PO; budget breach escalates to `SCHOOL_OWNER`. | PO no, vendor, line items, approver. |
| **APPR-016** | **Sensitive Data Exports** | `HR_MGR` / `ACCOUNTANT` / `EXAM_COORD` / `ADMIN` | `SCHOOL_ADMIN` (optional) | `SCHOOL_OWNER` / `PRINCIPAL` (for bulk PII/backup) | Approver | `REQUESTED -> APPROVED -> EXPORTED` (or instant audited for pre-authorized roles) | Formula-injection sanitized; short-lived signed URL expires cleanly (`FR-APP-017`). | Filter criteria, row count, watermark ID, actor. |
| **APPR-017** | **Role Assignment / Custom Role Elevation** | `SCHOOL_ADMIN` / `IT_ADMIN` | `SCHOOL_OWNER` (for privileged roles) | `SCHOOL_OWNER` / Delegated `SCHOOL_ADMIN` | Approver | `PENDING -> ACTIVE` (or instant within delegation ceiling) | Escalation beyond actor's permissions blocked `403` (`Section 8`). | Target user, role/perms diff, delegator, expiry. |
| **APPR-018** | **Privileged Support Access (`FR-SA-018`)** | `PLT-003` / `PLT-004` | `PLT-003` + School Owner consent (if configured) | `PLT-001` / `PLT-003` | Approver / `SCHOOL_OWNER` | `REQUESTED -> APPROVED -> ACTIVE_TIMED -> EXPIRED/REVOKED` | Self-approval blocked; expires automatically (15–30 min); audit outage fails closed. | Ticket ID, justification, expiry, all viewed actions. |
| **APPR-019** | **School Suspension** | `PLT-002` / `PLT-005` / `PLT-007` | `PLT-001` / `PLT-007` | `PLT-001` / `PLT-002` (non-emergency) | `PLT-001` | `ACTIVE -> WARNING/GRACE -> SUSPENDED` | Requires typed confirmation + written reason; preserves school data intact. | Reason, ticket/billing ref, actor, step-up auth. |
| **APPR-020** | **Subscription Changes (Upgrade/Downgrade/Cancel)** | `SCHOOL_OWNER` / `PLT-005` | Billing Checkout / Quota Check | `SCHOOL_OWNER` (self-serve) / `PLT-005` (override) | Billing Conflict Check | `REQUESTED -> PAYMENT_VERIFIED -> APPLIED` | Downgrade exceeding branch/student usage blocked until usage fits target limits (`FR-SUB-010`). | Old/new plan, proration, invoice ID, actor. |

---

## 12. Sensitive Data Permissions & Field-Level Masking

> Zero Credential Exposure Rule: Passwords, password hashes, OTPs, session/refresh tokens, MFA TOTP seeds, and external API/gateway secret keys are **never** returned in any API response or displayed in any administrative UI.

| # | Sensitive Data Category | Authorized Roles | Field Masking & Viewing Rules | Export, Logging & Storage Controls |
| :-: | :--- | :--- | :--- | :--- |
| **1** | **Student Personal Information** | `SCH-001`..`004` (full), `SCH-008` (class), `SCH-013` (applicants), `SCH-039`..`041` (own/linked) | Operational roles (`009`..`010`, `025`..`031`, `034`) receive minimal lookup DTOs (name, class, roll, photo) without home address/family income. | Exports restricted to `students.export`, logged in `FR-AUD-001`. |
| **2** | **Parent Contact Details** | `SCH-001`..`004`, `SCH-008` (own class), `SCH-013`, `SCH-016`..`018` (billing phone), `SCH-039`..`040` (own) | Masked (`+91-XXXXXX1234`) in summary tables where full reveal isn't needed; `DRIVER`/`ATTENDANT` see emergency call trigger/masked contact on active route only. | Bulk parent phone/email export blocked for Teachers, Receptionists, Librarians, and Ops staff. |
| **3** | **Student Medical Information** | `SCH-001`..`004` (`students.view_sensitive`), `SCH-030` (boarder allergies/medical alerts), `SCH-039` (own child) | Teachers (`008`) see critical emergency allergy badge summary only if school policy enables; full medical notes restricted. | Access to full medical profile logged; excluded from general CSV student exports by default. |
| **4** | **Identity Documents (Aadhaar/Passport/Birth/TC)** | `SCH-001`..`003`, `SCH-013`..`014` (admissions review), `SCH-022` (staff KYC), `SCH-039` (own child) | National ID numbers stored encrypted and masked in UI (`XXXX-XXXX-1234`); raw scans stored in private tenant object storage (`FR-MT-011`). | Served exclusively via short-lived signed URLs after RBAC + `schoolId` check; every download audited. |
| **5** | **Student Photographs** | `SCH-001`..`010`, `013`, `025`..`031`, `034`, `039`..`041` (own/class) | Served via authenticated signed/proxy URLs scoped to tenant—never publicly listable URLs. | Excluded from external marketing or unconsented public pages (`NFR-SEC-020`). |
| **6** | **Examination Results** | `SCH-001`..`009` (scoped), `SCH-011`, `SCH-012` (draft entry), `SCH-039`..`041` (`PUBLISHED` only) | Draft/submitted/verified marks hidden strictly from Parents, Students, Accountants, and Ops roles (`BR-007`). | Result unlock/moderation logged with actor, subject, before/after marks. |
| **7** | **Staff Salaries** | `SCH-001`, `SCH-016`, `SCH-020`, `SCH-021` (read-only), `SCH-024` (own payslip only) | Completely omitted from `Teachers`, `Branch Admin`, `Principal` (unless granted), `HR Exec`, `Receptionist`, and all Portal users. | Salary view/export requires finance/payroll permission; bank export requires step-up reauth. |
| **8** | **Payroll Information** | `SCH-001`, `SCH-016`, `SCH-020`, `SCH-021`, `SCH-024` (own) | Draft payroll runs invisible to employees until `APPROVED`/`PAID` (`BR-014`). | Payroll PDFs stored privately and accessible only to `selfStaffId` or Payroll Admin. |
| **9** | **Bank Account Details** | `SCH-001`, `SCH-016`, `SCH-020` (staff payout), `SCH-017` (school bank), `SCH-021` (masked) | Account numbers masked (`XXXXXX6789`) on standard screens; full reveal/export restricted to Owner/Finance/Payroll Manager with step-up auth & audit log. | Encrypted at rest (`NFR-SEC-007`); gateway API keys masked permanently (`****abcd`). |
| **10** | **School Financial Records** | `SCH-001`, `SCH-016`, `SCH-017`, `SCH-021`, `SCH-004` (summary read if policy permits) | Operational/academic roles see zero accounting ledgers or expense vouchers. | Approved vouchers immutable (`BR-011`, `BR-012`); financial exports audited. |
| **11** | **Payment Transactions** | `SCH-001`, `SCH-016`..`019` (scoped), `SCH-021`, `SCH-039`..`040` (own payments) | Stores only gateway order/payment IDs and masked instrument metadata (e.g., `UPI / ****1234`)—never raw CVV/card PAN/PIN. | Duplicate settlement locked by `BR-013`; SaaS billing separated from school fee ledger. |
| **12** | **Confidential Staff Documents** | `SCH-001`, `SCH-002` (non-salary if configured), `SCH-022`, `SCH-023` (non-confidential upload), `SCH-024` (own) | Disciplinary/appraisal/contract PDFs flagged `CONFIDENTIAL_HR` hidden from `HR_EXECUTIVE`, `VICE_PRINCIPAL`, and peers. | Signed download URLs expire in <=5–15 min; access logged. |
| **13** | **Emergency Contact Information** | `SCH-001`..`005`, `SCH-008` (class), `SCH-027`..`031` (assigned route/hostel), `SCH-034` (pickup check) | Operational roles see emergency contact name & phone strictly for assigned students/routes/boarders. | Misuse/bulk scraping prevented via rate limits and absence of bulk export. |
| **14** | **Authentication Information** | **System Auth Engine Only** | Passwords, Argon2id/bcrypt hashes, OTP hashes, session tokens, MFA secrets, and webhook signing secrets **never** exposed in UI/API/logs. | Masked completely; Admins can only trigger reset/revoke/unlock actions (`FR-AUTH-009`..`012`). |
| **15** | **Audit Logs** | `PLT-001`, `PLT-007`, `PLT-008` (Platform); `SCH-001`, `SCH-002`, `SCH-021` (fin), `SCH-037` (sec) | Append-only, immutable; entries redact secrets/passwords/tokens before persistence (`NFR-LOG-001`). | Zero update/delete endpoints; audit exports themselves logged. |

---

## 13. Authentication, Session Security & Subscription Access Interaction

### 13.1 Role-Specific Authentication & Session Controls

| Role Tier | MFA Requirement | Idle / Absolute Session Limits `[PROPOSED]` | Lockout & Login Limits | Step-Up Reauthentication Required For | Revocation & Permission-Change Behavior |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Platform Roles (`PLT-001`..`009`)** | **Mandatory TOTP MFA** (`NFR-SEC-005`) | Idle: `15–30 min`; Absolute: `8–12 h` | 5 failed attempts -> 15 min lock + security alert | Assigning `PLT-*` roles, school suspension, break-glass `FR-SA-018`, global security/billing config | Immediate global token/session invalidation in Redis; active break-glass session terminates at expiry or revocation. |
| **Privileged School Roles (`SCH-001`..`004`, `016`, `017`, `020`, `022`, `037`)** | **Strongly Recommended / School-Enforceable Mandatory MFA** | Idle: `30–60 min`; Absolute: `24 h` | 5 failed attempts -> 15 min lock + admin notify | Assigning/editing roles, approving refunds/payroll, unlocking published exams, exporting bulk PII/backups, cancelling subscription | Role edit, branch removal, or suspension immediately bumps `permissionVersion` in Redis/DB and invalidates affected sessions/caches. |
| **Standard Staff (`SCH-005`..`015`, `018`..`019`, `023`..`038`)** | Optional (School-Configurable) | Idle: `60 min`; Absolute: `24 h` | 5 failed attempts -> 15 min lock | Post-cutoff overrides (where permitted) | Deactivation/termination forces immediate logout across all devices (`FR-AUTH-010`). |
| **Portal Users (`PARENT`, `GUARDIAN`, `STUDENT`)** | Optional / OTP-assisted | Idle: `2–4 h` (web); Refresh rotation up to `7–30 d` configurable | 5 failed attempts -> 15 min lock | Changing primary recovery email/mobile | Guardian unlink or student withdrawal immediately revokes access to that child/school. |

- **Device & Session Management (`FR-AUTH-009`, `FR-AUTH-010`)**: Users can inspect active sessions (browser/OS, approximate location/IP subnet, last active, active school) and revoke individual or all sessions.
- **Suspicious Login Detection (`FR-SA-015`)**: New-device/anomalous-IP logins, rapid impossible-travel attempts, or refresh-token reuse trigger automated alerts and optional session challenge/lock.
- **Account Recovery (`FR-AUTH-011`)**: Never weakens MFA silently; staff recover via verified `SCHOOL_ADMIN`/`SCHOOL_OWNER` audit workflow; Owners recover via Platform KYC verification.

### 13.2 Subscription-Based Access Control Interaction

Every school request must satisfy **both** RBAC authorization and active Subscription Entitlements:

`Effective Access = Valid Session ∧ Active Membership ∧ (School != SUSPENDED) ∧ Plan Entitlement ∧ Contextual Scope ∧ Role Permission`

1. **Trial & Active Plans**: Modules included in the school's plan (plus active student/branch/storage quotas) permit authorized roles to operate normally.
2. **Module Not Included (`FR-SUB-007`)**: Even `SCHOOL_OWNER` cannot create/mutate records inside an unsubscribed module (`403 Module Not Included in Plan`), and sidebar hides/locks the module cleanly.
3. **Quota Limits (`FR-SUB-005`, `FR-SUB-006`)**: Creating a student beyond `maxStudents` or branch beyond `maxBranches` blocks creation with an upgrade prompt without affecting existing records.
4. **Grace Period (`FR-SUB-013`)**: Core operations continue normally for authorized roles; renewal warning banner shown only to `SCHOOL_OWNER` / `SCHOOL_ADMIN` / `FINANCE_MANAGER`.
5. **Expired Subscription (`FR-SUB-014`)**: Transitions tenant to **Restricted Read-Only + Billing/Export Mode**—staff mutations block cleanly, `SCHOOL_OWNER` retains access to Subscription & Billing (`FR-BIL-001`) and Data Export (`FR-BCK-001`), and **zero school data is ever deleted**.
6. **Suspended School (`FR-SA-004`)**: All school users are blocked at login/API (`Account/School Suspended — Contact Support`); reactivation restores exact prior roles and data intact.

---

## 14. Audit Logging & Conceptual Permission Enforcement Architecture

### 14.1 Mandatory Security & RBAC Audit Events

Every event below writes an **append-only, immutable** audit record (`tenantId` / `PLATFORM`, `actorUserId`, `actorRole`, `action`, `resourceType`, `resourceId`, `targetBranchId`, `beforeDiff`, `afterDiff`, `reason`, `ipAddress`, `userAgent`, `correlationId`, `outcome`, `timestamp`)—**excluding** plaintext passwords, OTPs, cookies, tokens, and unnecessary sensitive PII:

1. Successful & failed login attempts, MFA challenges, lockouts, and password resets
2. Role creation, duplication, modification, and deletion (custom roles)
3. Permission toggles on any role
4. Role assignment, temporary delegation, expiration, and removal
5. Account activation, suspension, and staff termination revocation
6. School switching and branch switching (`FR-AUTH-017`)
7. Sensitive record access (full student medical/ID view, full bank/salary view, signed document downloads)
8. Financial approvals (fee discounts, concessions, refunds, reversals, expense & payroll approvals)
9. Bulk data exports (`CSV`/`XLSX`/`PDF`) and tenant backup archive exports
10. Record archiving and authorized statutory deletions
11. Privileged break-glass support access (`FR-SA-018`) requests, approvals, actions, and expirations
12. Unauthorized access attempts (`403 Forbidden`, cross-tenant probe, escalation block, expired invite reuse).

### 14.2 Conceptual Enforcement Architecture (No Code Implemented in Phase 1.4)

| Layer | Conceptual Enforcement Responsibility | Fail-Closed Rule |
| :--- | :--- | :--- |
| **Frontend Routes (Next.js)** | Route-level capability checks redirect unauthorized users to `/access-denied` (`FR-APP-026`) or role dashboard. | Never assumed sufficient for security; API always re-verifies. |
| **Sidebar & Header Navigation** | Filters visible menu groups and switchers dynamically from server-issued entitlements + user permissions. | Hiding a menu link never substitutes for backend guard enforcement. |
| **UI Buttons & Actions** | Disables/hides `Create`, `Approve`, `Export`, `Delete` buttons when permission or subscription flag is absent. | Server rejects direct API call (`403`) even if UI button is forged. |
| **Backend API Endpoints (NestJS)** | Ordered guard pipeline: `AuthGuard -> MfaGuard -> TenantContextGuard -> SubscriptionGuard -> RbacPermissionGuard -> ScopeGuard`. | Missing decorator or missing `schoolId` fails closed (`401`/`403`). |
| **Service Layer** | Enforces record ownership, SoD anti-self-approval, academic-year lock, and branch/class/route scope checks inside domain methods. | Never trusts client-passed `schoolId`, `branchId`, `roleNames`, or `permissions`. |
| **Database Queries (PostgreSQL + Prisma)** | All tenant queries automatically scoped by verified `schoolId` (plus `branchId`/assignment predicates); composite tenant indexes/constraints prevent collisions. | Cross-tenant ID lookup returns `404`/`403` without leaking existence. |
| **File Downloads (`FR-INT-007`)** | Backend verifies `schoolId` + document RBAC + ownership before minting short-lived signed S3 URL under `tenants/{schoolId}/...`. | Direct public bucket access disabled. |
| **Report Generation (`FR-RPT-001`)** | Re-validates requester's role, branch scope, and export permission both on job creation and before delivering output. | Cross-branch/unpermitted columns stripped server-side. |
| **Background Jobs (BullMQ)** | Every job carries verified `{ schoolId, branchId, actorUserId, correlationId }`; worker hydrates & validates active tenant/user state before processing. | Malformed or tenant-missing job fails safely to DLQ. |
| **Cache Access (Redis)** | Namespaced keys `tenant:{schoolId}:perm:{userId}:v{permVersion}:...`; role/membership updates bump `permVersion` immediately. | Cache miss/outage falls back to authoritative DB check, never permitting stale elevated access. |
| **Notifications (`FR-NTF-001`)** | Recipient resolution strictly filtered within `schoolId`; lock-screen push omits sensitive PII (`FR-INT-006`). | Cross-tenant recipient mismatch aborts dispatch & alerts security log. |
| **Bulk Imports & Exports** | Dry-run validates tenant scope, uniqueness (`BR-001`), and permissions; exports sanitize spreadsheet formulas (`=,+,-,@`) and log audit record. | Partial/unauthorized rows rejected cleanly before commit. |

---

## 15. Conceptual UI/UX Requirements for RBAC & Access Screens

> Design Tokens (`NFR-UI-001`..`012`): Approved palette **`#2563EB`**, **`#4338CA`**, **`#7C3AED`**, **`#9333EA`**, **`#C026D3`** (`#C0263D` prohibited); **`Plus Jakarta Sans`** headings + **`Inter`** body; glassmorphism sidebar/header; soft pastel status backgrounds; rounded modern cards; Recharts/Motion; Light & Dark themes; WCAG 2.1 AA contrast; full keyboard navigation; `prefers-reduced-motion` support. **No actual UI pages are built in Phase 1.4.**

| Conceptual Screen | Core Purpose & UX Requirements |
| :--- | :--- |
| **User Management** | Searchable, filterable (by role, branch, status, MFA state) user table with status badges (soft pastel pills), quick role tags, branch scope badges, suspend/unlock actions with confirmation dialog, and responsive mobile cards. |
| **Role Management** | Card/table overview of System Default Roles (`Locked Core` badge), Catalog Templates, and Custom Roles showing active member counts, branch scope type, and `Duplicate` / `Edit` / `Archive` actions. |
| **Create Role** | Step/sectioned form allowing role name, description, optional "Start from Template" clone, delegation ceiling indicator, and interactive permission selector. |
| **Edit Role** | Side-by-side diff summary of changed permissions before saving, warning banner showing count of active users impacted, and protected-system-role lock indicators for immutable core permissions. |
| **Permission Matrix** | Grouped, expandable accordion sections across all 38 ERP modules + Governance; instant keyword search, filter by action type (`View`, `Approve`, `Export`, `Sensitive`), plain-English descriptions + scope badges on every permission, and "Select All in Module (Within My Ceiling)" toggle. |
| **Staff Invitation** | Guided modal/drawer for single or CSV bulk staff invites selecting Role(s), Branch(es), optional Department/Class scope, and optional temporary `expiresAt` date, plus resend/revoke status table. |
| **Active Sessions** | Clean device list (browser/OS icon, IP subnet, active school/branch, last active time, `Current Session` gradient pill) with `Sign Out Device` and `Sign Out All Other Devices` actions. |
| **Audit Logs** | Filterable timeline/table by date range, actor, module, action, branch, and outcome (`Allowed`/`Denied`) with slide-over drawer displaying sanitized JSON before/after diffs and correlation ID. |
| **Access Denied (`403`)** | Calm soft-pastel illustrated state explaining whether restriction is due to **Role Permission**, **Branch Scope**, or **Subscription Plan**, showing zero leaked record data and offering `Return to My Dashboard` CTA. |
| **School & Branch Switcher** | Glassmorphic header dropdown displaying active school logo/name, branch list with quick search (for multi-branch owners), and clear loading/transition state on switch. |
| **Role Context Switcher** | Clean header/profile switcher for multi-role staff (e.g., switching perspective between `Teacher` and `Exam Coordinator` dashboards) with visible active-role pill. |

---

## 16. Security Acceptance Criteria, MVP Prioritization & Open Decisions

### 16.1 Security Acceptance Test Scenarios (`TC-RBAC-001` .. `TC-RBAC-020`)

| Test ID | Security Scenario | Negative Test Case (Must Fail Closed) | Positive Test Case (Must Succeed) | Mapped SRS & Permission IDs |
| :--- | :--- | :--- | :--- | :--- |
| **TC-RBAC-001** | Cross-school data access prevention | School A Admin requests `/students/{schoolB_studentId}` or supplies `schoolId=B` in payload -> returns `403`/`404` & logs attempt. | School A Admin requests School A student -> returns `200` within `schoolId=A`. | `FR-MT-004`, `NFR-SEC-001`, `students.view` |
| **TC-RBAC-002** | Unauthorized branch access | Branch 1 Admin queries Branch 2 fee/student endpoint -> returns `403`. | School Owner switches to Branch 2 via `FR-AUTH-017` -> accesses Branch 2 cleanly. | `FR-MT-005`, `branches.view`, `students.view` |
| **TC-RBAC-003** | Unauthorized academic year access | Teacher attempts `POST /attendance` or `PATCH /marks` inside closed `2025-2026` year -> returns `403 Year Locked`. | Principal with `academic_years.override` unlocks closed year with audit reason -> edit allowed & logged. | `FR-MT-003`, `BR-002`, `academic_years.override` |
| **TC-RBAC-004** | Direct API access without permission | Cashier (`SCH-019`) calls `POST /fees/discounts/approve` directly via HTTP client -> returns `403 Forbidden`. | Finance Manager (`SCH-016`) approves another user's discount request -> `200 OK`. | `NFR-SEC-002`, `NFR-SEC-014`, `fees.discount.approve` |
| **TC-RBAC-005** | URL & record ID manipulation (IDOR/BOLA) | Authenticated user increments `/invoices/{other_id}` or `/documents/{other_id}` -> returns `403`/`404`. | Authorized Accountant/Parent requests own/tenant invoice ID -> returns `200`. | `NFR-SEC-014`, `fees.view`, `documents.view` |
| **TC-RBAC-006** | Unauthorized role assignment | `BRANCH_ADMIN` or `HR_MANAGER` attempts `POST /roles/assign` for `SCHOOL_OWNER` or `FINANCE_MANAGER` -> returns `403`. | `SCHOOL_OWNER` assigns `ACCOUNTANT` role to staff member -> `200` & logged. | `Section 8`, `FR-RBAC-001`, `roles.assign` |
| **TC-RBAC-007** | Privilege escalation | `SCHOOL_ADMIN` without `payroll.approve` tries creating custom role containing `payroll.approve` -> returns `403 Escalation Blocked`. | `SCHOOL_OWNER` creates custom role with subset of own permissions -> `201 Created`. | `Section 8`, `NFR-SEC-003`, `roles.manage` |
| **TC-RBAC-008** | Parent accessing another parent's child | Parent A queries `/portal/students/{parentB_childId}` or `/portal/fees/{parentB_invoiceId}` -> returns `403`. | Parent A switches between own two linked siblings -> views each child cleanly. | `FR-PAR-001`, `FR-DASH-013`, `portal.child.view` |
| **TC-RBAC-009** | Student accessing another student's records | Student 1 requests `/portal/students/{student2_id}` or unpublished exam draft marks -> returns `403`. | Student 1 views own timetable, homework & `PUBLISHED` report card -> `200`. | `FR-STU-001`, `BR-007`, `portal.self.view` |
| **TC-RBAC-010** | Teacher accessing unassigned class | Grade 5A Teacher attempts `POST /attendance` or `GET /students/{grade6B_id}` -> returns `403`. | Grade 5A Teacher marks Grade 5A attendance within cutoff -> `201`. | `Section 7.1`, `attendance.mark`, `students.view` |
| **TC-RBAC-011** | Unauthorized financial approvals (SoD) | Accountant submits fee refund (`APPR-008`) and attempts to approve same refund ID -> returns `403 SoD Violation`. | Separate Finance Manager approves Accountant's refund request -> `200` & audited. | `Section 11`, `BR-011`, `fees.refund.approve` |
| **TC-RBAC-012** | Unauthorized data export | Teacher / Receptionist / Cashier calls `GET /students/export` or `GET /reports/finance/export` -> returns `403`. | School Admin exports filtered student CSV -> `200`, formula-escaped & logged. | `FR-APP-017`, `NFR-SEC-015`, `students.export` |
| **TC-RBAC-013** | Subscription entitlement bypass | `SCHOOL_OWNER` on Starter Plan (without Hostel) calls `POST /hostel/rooms` directly -> returns `403 Plan Restriction`. | After upgrading plan via verified payment webhook, `POST /hostel/rooms` succeeds -> `201`. | `FR-SUB-007`, `Section 13.2`, `hostel.manage` |
| **TC-RBAC-014** | Expired invitation reuse | Invited staff/parent attempts to accept expired or already-used invite token -> returns `400/410 Token Invalid/Expired`. | Admin resends fresh invite; user verifies OTP and activates membership once -> `200`. | `FR-AUTH-013`, `FR-AUTH-014`, `staff.invite` |
| **TC-RBAC-015** | Revoked permission enforcement | Active session user has `fees.refund.approve` revoked by Owner -> next API call within seconds returns `403` (cache busted). | Remaining permitted endpoints (e.g., `fees.view`) continue working cleanly. | `Section 8`, `Section 14.2`, `roles.assign` |
| **TC-RBAC-016** | Suspended account / school access | Suspended staff or user in `SUSPENDED` school calls any protected endpoint with prior valid token -> returns `401/403`. | Reactivating user/school allows fresh authenticated login -> `200`. | `FR-SA-004`, `FR-AUTH-012`, `platform.schools.suspend` |
| **TC-RBAC-017** | Unauthorized file downloads | User from School B or unauthorized Teacher requests signed URL for confidential HR doc / admission KYC -> returns `403`. | Authorized HR Manager requests signed URL for School A HR doc -> short-lived URL works; expires after TTL. | `FR-MT-011`, `FR-DOC-001`, `documents.view` |
| **TC-RBAC-018** | Multiple-role permission conflicts | User holds `CLASS_TEACHER` (Branch 1) + `SUBJECT_TEACHER` (Branch 2, expired temporary grant) tries Branch 2 edit -> returns `403`; explicit deny overrides grant. | Active non-expired intersecting scope (Branch 1 Class 5A attendance) succeeds -> `200`. | `Section 8.2`, `NFR-SEC-003` |
| **TC-RBAC-019** | Tenant-aware background jobs | BullMQ worker receives malformed job missing `schoolId` or mismatched `actorId/schoolId` -> rejects job to DLQ without DB write. | Valid tenant-scoped PDF/notification job executes strictly inside target `schoolId` -> `COMPLETED`. | `FR-MT-012`, `Section 14.2` |
| **TC-RBAC-020** | Tenant-aware caching | School A updates permission/fee setting -> School B's cached keys remain untouched and School A's stale key is invalidated immediately. | Cache hit for School A returns only `tenant:{schoolA}:...` values. | `FR-MT-012`, `Section 14.2` |

### 16.2 MVP vs. Future Release Role & RBAC Prioritization

- **Must Have (MVP — Release 1.0)**:
  - **Platform Roles**: `PLT-001` (Super Admin), `PLT-002` (Platform Admin), `PLT-003` (Support Manager), `PLT-005` (Billing Manager), `PLT-007` (Security Admin), `PLT-008` (Auditor), `PLT-009` (Tech Ops).
  - **Recommended MVP School Roles (16 Default Seed Roles)**: `SCHOOL_OWNER`, `SCHOOL_ADMIN`, `BRANCH_ADMIN`, `PRINCIPAL`, `VICE_PRINCIPAL`, `CLASS_TEACHER`, `SUBJECT_TEACHER`, `ACCOUNTANT`, `HR_MANAGER`, `LIBRARIAN`, `TRANSPORT_MANAGER`, `HOSTEL_MANAGER`, `RECEPTIONIST`, `STAFF_MEMBER`, `PARENT`, `STUDENT`. *(Plus core RBAC engine: permission guards, branch/year/class/child isolation, custom role CRUD, staff/parent/student invites, session revocation, audit logs, and core approval workflows.)*
- **Should Have (Release 1.1)**:
  - Remaining specialized Platform roles (`PLT-004`, `PLT-006`) and specialized School templates (`EXAM_COORDINATOR`, `ADMISSION_MANAGER`, `FEE_COLLECTION_EXEC`, `PAYROLL_MANAGER`, `FINANCE_AUDITOR`, `IT_ADMIN`, `COMMUNICATION_MANAGER`, `GUARDIAN`, `SUBSTITUTE_TEACHER`, `ATTENDANCE_COORDINATOR`), plus temporary/expiring role delegations and step-up reauthentication UI prompts.
- **Could Have (Release 1.2)**:
  - Granular campus sub-roles (`LIBRARY_ASSISTANT`, `DRIVER`, `TRANSPORT_ATTENDANT`, `HOSTEL_WARDEN`, `INVENTORY_MANAGER`, `STOREKEEPER`, `FRONT_OFFICE_EXEC`, `SECURITY_STAFF`, `DEPARTMENT_HEAD`, `ACADEMIC_COORDINATOR`, `EXAM_STAFF`, `ADMISSION_EXECUTIVE`, `HR_EXECUTIVE`).
- **Future Release (Release 2.0+)**:
  - Biometric terminal device tokens, GPS driver app scoped tokens, mobile push device-bound RBAC scopes (`FR-INT-010`..`012`).

### 16.3 Existing Environment Constraints & Open Questions Requiring Approval

**Environment Constraints Recorded**:
1. Workspace path remains fixed at `C:\xampp2\htdocs\twm\School ERP Software` (no relocation/rename), governed by [docs/02-htdocs-security-precautions.md](./02-htdocs-security-precautions.md).
2. **Outstanding Infrastructure Prerequisite**: Docker Desktop is installed on the host machine, **but its engine is currently unable to start due to an unresolved WSL 2 or Windows virtualization issue**. This remains an unresolved prerequisite before database and containerization phases (no Docker troubleshooting or Windows settings edits performed in Phase 1.4).
3. `Node.js v26.14.0` compatibility with Next.js, NestJS, and Prisma must be verified during project initialization.

**Open Questions Requiring User Approval**:
1. **Default Seed Role Count**: Approve auto-seeding the **16 Essential Default School Roles** on new tenant creation while keeping the other **25 specialized templates** available as one-click catalog presets + custom roles (`Section 1.3`)?
2. **Sole-Accountant / Small-School SoD Mode**: For very small schools with only 1 Accountant and 1 Owner, should `SCHOOL_OWNER` approve concessions/refunds/payroll, or allow an explicit school setting enabling Accountant self-approval with mandatory Owner alert?
3. **Break-Glass Support Consent (`FR-SA-018`)**: Should Platform Support troubleshooting access require explicit real-time click-approval from the `SCHOOL_OWNER` by default, or allow ticket-based read-only access with immediate owner email/audit notification?
4. **MFA Enforcement Defaults**: Approve mandatory TOTP MFA for all `PLT-*` roles and optional (school-toggleable mandatory) MFA for `SCHOOL_OWNER` / `FINANCE_MANAGER` / `ACCOUNTANT`?
5. **Proposed Session Idle Timeouts**: Approve proposed idle timeouts (`15–30 min` Platform, `30–60 min` Privileged School, `60 min` Standard Staff, `2–4 h` Portal)?
