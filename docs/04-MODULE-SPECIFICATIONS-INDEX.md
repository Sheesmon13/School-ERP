# Master Module Specifications Index

**Document ID**: MOD-INDEX-001  
**Version**: 1.1  
**Phase**: Phase 1.5.2 — Admissions and Student Management  
**Last Updated**: 2026-12-03  
**Traceability Baselines**: [docs/02-SOFTWARE-REQUIREMENTS.md](./02-SOFTWARE-REQUIREMENTS.md) (`SRS-SERP-001`), [docs/03-USER-ROLES-AND-PERMISSIONS.md](./03-USER-ROLES-AND-PERMISSIONS.md) (`RBAC-SERP-001`)

---

## 1. Purpose, Governance & Roadmap Reconciliation

This Master Index maps all **38 approved School ERP modules** across **10 Phase 1.5 specification subphases (`1.5.1` through `1.5.10`)**. Every module appears **exactly once**.

### Roadmap & Identifier Reconciliation Notes (Transparent Reporting)

1. **6-Subphase vs. 10-Subphase Reconciliation**: In Phase 1.5.1 (`v1.0`), `MOD-INDEX-001` temporarily grouped future modules into 6 subphases (`1.5.1`–`1.5.6`). In `v1.1`, the roadmap is formally reconciled to the **10-subphase structure (`1.5.1`–`1.5.10`)**, preserving all completed Phase 1.5.1 specifications (`MOD-01`–`MOD-06`) intact and allocating all 38 modules across `1.5.1`–`1.5.10` *(subphases `1.5.3`–`1.5.10` remain proposed pending per-subphase user approval)*.
2. **Attendance Module Identifier (`MOD-11`) vs. File Path (`10-ATTENDANCE.md`)**:
   - Completed Phase 1.5.1 specs (`01`–`06`) and `MOD-INDEX-001` `v1.0` assigned `MOD-10` to *Teachers and Staff* and `MOD-11` to *Attendance*.
   - Phase 1.5.2 assigns *Attendance* to `docs/modules/10-ATTENDANCE.md`. To avoid silently altering completed `MOD-01`–`MOD-06` cross-references, `MOD-11` is **preserved** as the Module Identifier for Attendance inside `docs/modules/10-ATTENDANCE.md`, and `MOD-10` remains reserved for *Teachers and Staff* (placed in Proposed Phase 1.5.4).

---

## 2. Complete 38-Module Map Across 10 Phase 1.5 Subphases

| # | Module ID | Module Name | SRS Ref | Phase 1.5 Subphase | Specification Document | Status |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | `MOD-01` | School Administration | `FR-SCH-001` | **1.5.1** — School Administration & Academic Foundation | [01-SCHOOL-ADMINISTRATION.md](./modules/01-SCHOOL-ADMINISTRATION.md) | **Complete (Approved)** |
| **2** | `MOD-02` | Multi-Branch Management | `FR-BRN-001` | **1.5.1** — School Administration & Academic Foundation | [02-MULTI-BRANCH-MANAGEMENT.md](./modules/02-MULTI-BRANCH-MANAGEMENT.md) | **Complete (Approved)** |
| **3** | `MOD-03` | Academic Year Management | `FR-ACY-001` | **1.5.1** — School Administration & Academic Foundation | [03-ACADEMIC-YEAR-MANAGEMENT.md](./modules/03-ACADEMIC-YEAR-MANAGEMENT.md) | **Complete (Approved)** |
| **4** | `MOD-04` | Classes and Sections | `FR-CLS-001` | **1.5.1** — School Administration & Academic Foundation | [04-CLASSES-AND-SECTIONS.md](./modules/04-CLASSES-AND-SECTIONS.md) | **Complete (Approved)** |
| **5** | `MOD-05` | Subjects | `FR-SBJ-001` | **1.5.1** — School Administration & Academic Foundation | [05-SUBJECTS.md](./modules/05-SUBJECTS.md) | **Complete (Approved)** |
| **6** | `MOD-06` | Timetable | `FR-TT-001` | **1.5.1** — School Administration & Academic Foundation | [06-TIMETABLE.md](./modules/06-TIMETABLE.md) | **Complete (Approved)** |
| **7** | `MOD-07` | Admissions | `FR-ADM-001` | **1.5.2** — Admissions and Student Management | [07-ADMISSIONS.md](./modules/07-ADMISSIONS.md) | **Complete (Pending Approval)** |
| **8** | `MOD-08` | Students | `FR-STU-001` | **1.5.2** — Admissions and Student Management | [08-STUDENTS.md](./modules/08-STUDENTS.md) | **Complete (Pending Approval)** |
| **9** | `MOD-09` | Parents and Guardians | `FR-PAR-001` | **1.5.2** — Admissions and Student Management | [09-PARENTS-AND-GUARDIANS.md](./modules/09-PARENTS-AND-GUARDIANS.md) | **Complete (Pending Approval)** |
| **10** | `MOD-11` | Attendance | `FR-ATT-001` | **1.5.2** — Admissions and Student Management | [10-ATTENDANCE.md](./modules/10-ATTENDANCE.md) | **Complete (Pending Approval)** |
| **11** | `MOD-12` | Curriculum and Lesson Planning | `FR-CUR-001` | **1.5.3** — Academic and Examination Management | *Planned (`11-CURRICULUM-AND-LESSON-PLANNING.md`)* | Pending Phase 1.5.3 Approval |
| **12** | `MOD-13` | Homework and Assignments | `FR-HWK-001` | **1.5.3** — Academic and Examination Management | *Planned (`12-HOMEWORK-AND-ASSIGNMENTS.md`)* | Pending Phase 1.5.3 Approval |
| **13** | `MOD-14` | Examinations | `FR-EXM-001` | **1.5.3** — Academic and Examination Management | *Planned (`13-EXAMINATIONS.md`)* | Pending Phase 1.5.3 Approval |
| **14** | `MOD-15` | Grades and Report Cards | `FR-GRD-001` | **1.5.3** — Academic and Examination Management | *Planned (`14-GRADES-AND-REPORT-CARDS.md`)* | Pending Phase 1.5.3 Approval |
| **15** | `MOD-10` | Teachers and Staff | `FR-STF-001` | **1.5.4** — Staff, HR and Payroll Management *(Proposed)* | *Planned (`15-TEACHERS-AND-STAFF.md`)* | Pending Subphase Approval |
| **16** | `MOD-20` | HR | `FR-HRM-001` | **1.5.4** — Staff, HR and Payroll Management *(Proposed)* | *Planned (`16-HR.md`)* | Pending Subphase Approval |
| **17** | `MOD-21` | Payroll | `FR-PRL-001` | **1.5.4** — Staff, HR and Payroll Management *(Proposed)* | *Planned (`17-PAYROLL.md`)* | Pending Subphase Approval |
| **18** | `MOD-17` | Fees | `FR-FEE-001` | **1.5.5** — Fees, Payments and School Accounting *(Proposed)* | *Planned (`18-FEES.md`)* | Pending Subphase Approval |
| **19** | `MOD-18` | Online Payments | `FR-PAY-001` | **1.5.5** — Fees, Payments and School Accounting *(Proposed)* | *Planned (`19-ONLINE-PAYMENTS.md`)* | Pending Subphase Approval |
| **20** | `MOD-19` | Accounting and Expenses | `FR-ACC-001` | **1.5.5** — Fees, Payments and School Accounting *(Proposed)* | *Planned (`20-ACCOUNTING-AND-EXPENSES.md`)* | Pending Subphase Approval |
| **21** | `MOD-22` | Library | `FR-LIB-001` | **1.5.6** — Library, Transport and Hostel Operations *(Proposed)* | *Planned (`21-LIBRARY.md`)* | Pending Subphase Approval |
| **22** | `MOD-23` | Transport | `FR-TRN-001` | **1.5.6** — Library, Transport and Hostel Operations *(Proposed)* | *Planned (`22-TRANSPORT.md`)* | Pending Subphase Approval |
| **23** | `MOD-24` | Hostel | `FR-HST-001` | **1.5.6** — Library, Transport and Hostel Operations *(Proposed)* | *Planned (`23-HOSTEL.md`)* | Pending Subphase Approval |
| **24** | `MOD-25` | Inventory and Assets | `FR-INV-001` | **1.5.7** — Inventory, Front Office, Visitors & Certificates *(Proposed)* | *Planned (`24-INVENTORY-AND-ASSETS.md`)* | Pending Subphase Approval |
| **25** | `MOD-26` | Front Office | `FR-FRO-001` | **1.5.7** — Inventory, Front Office, Visitors & Certificates *(Proposed)* | *Planned (`25-FRONT-OFFICE.md`)* | Pending Subphase Approval |
| **26** | `MOD-27` | Visitors | `FR-VIS-001` | **1.5.7** — Inventory, Front Office, Visitors & Certificates *(Proposed)* | *Planned (`26-VISITORS.md`)* | Pending Subphase Approval |
| **27** | `MOD-16` | Certificates and ID Cards | `FR-CRT-001` | **1.5.7** — Inventory, Front Office, Visitors & Certificates *(Proposed)* | *Planned (`27-CERTIFICATES-AND-ID-CARDS.md`)* | Pending Subphase Approval |
| **28** | `MOD-28` | Communication | `FR-COM-001` | **1.5.8** — Communication, Events and Notifications *(Proposed)* | *Planned (`28-COMMUNICATION.md`)* | Pending Subphase Approval |
| **29** | `MOD-29` | Events and Calendar | `FR-EVT-001` | **1.5.8** — Communication, Events and Notifications *(Proposed)* | *Planned (`29-EVENTS-AND-CALENDAR.md`)* | Pending Subphase Approval |
| **30** | `MOD-30` | Notifications | `FR-NTF-001` | **1.5.8** — Communication, Events and Notifications *(Proposed)* | *Planned (`30-NOTIFICATIONS.md`)* | Pending Subphase Approval |
| **31** | `MOD-31` | Reports and Analytics | `FR-RPT-001` | **1.5.9** — Reports, Analytics and Document Management *(Proposed)* | *Planned (`31-REPORTS-AND-ANALYTICS.md`)* | Pending Subphase Approval |
| **32** | `MOD-32` | Document Management | `FR-DOC-001` | **1.5.9** — Reports, Analytics and Document Management *(Proposed)* | *Planned (`32-DOCUMENT-MANAGEMENT.md`)* | Pending Subphase Approval |
| **33** | `MOD-33` | Subscription and Billing | `FR-BIL-001` | **1.5.10** — SaaS Governance, Security, Settings & Continuity *(Proposed)* | *Planned (`33-SUBSCRIPTION-AND-BILLING.md`)* | Pending Subphase Approval |
| **34** | `MOD-34` | Help and Support | `FR-HLP-001` | **1.5.10** — SaaS Governance, Security, Settings & Continuity *(Proposed)* | *Planned (`34-HELP-AND-SUPPORT.md`)* | Pending Subphase Approval |
| **35** | `MOD-35` | School Branding and Settings | `FR-SET-001` | **1.5.10** — SaaS Governance, Security, Settings & Continuity *(Proposed)* | *Planned (`35-SCHOOL-BRANDING-AND-SETTINGS.md`)* | Pending Subphase Approval |
| **36** | `MOD-36` | User Roles and Permissions | `FR-RBAC-001` | **1.5.10** — SaaS Governance, Security, Settings & Continuity *(Proposed)* | *Planned (`36-USER-ROLES-AND-PERMISSIONS-MODULE.md`)* | Pending Subphase Approval |
| **37** | `MOD-37` | Security and Audit Logs | `FR-AUD-001` | **1.5.10** — SaaS Governance, Security, Settings & Continuity *(Proposed)* | *Planned (`37-SECURITY-AND-AUDIT-LOGS.md`)* | Pending Subphase Approval |
| **38** | `MOD-38` | Backup and Recovery | `FR-BCK-001` | **1.5.10** — SaaS Governance, Security, Settings & Continuity *(Proposed)* | *Planned (`38-BACKUP-AND-RECOVERY.md`)* | Pending Subphase Approval |

---

## 3. Cross-Module Dependency & Recommended Implementation Order (`1.5.1` + `1.5.2`)

```text
[MOD-01 School Admin] -> [MOD-02 Multi-Branch] -> [MOD-03 Academic Years] -> [MOD-04 Classes & Sections] -> [MOD-05 Subjects]
                                                                                     │
         ┌───────────────────────────────────────────────────────────────────────────┘
         ▼
[MOD-07 Admissions] ──(atomic conversion)──▶ [MOD-08 Students] ◀──▶ [MOD-09 Parents & Guardians]
                                                     │
                                                     ▼
               [MOD-10 Teachers & Staff] ──▶ [MOD-11 Attendance] ──▶ [MOD-30 Notifications] / [MOD-31 Reports]
```

### Dependency & Prerequisite Notes

1. **Enrollment & Student-Parent-Fee Atomicity**: `MOD-07` Admissions converts an approved applicant into `MOD-08` Student, links `MOD-09` Parent/Guardian, and optionally creates initial fee obligation in `MOD-17` Fees inside an idempotent, rollback-safe transaction.
2. **Staff & Attendance Coupling**: `MOD-11` Attendance covers both Student Attendance (depends on `MOD-01` holidays, `MOD-03` year, `MOD-04` class/section, `MOD-08` student enrollment, `MOD-09` parent absence alerts) and Staff Attendance (conceptual interface feeding `MOD-10` Teachers/Staff, `MOD-20` HR, and `MOD-21` Payroll).
3. **Document & Storage Coupling**: `MOD-07`, `MOD-08`, `MOD-09`, and `MOD-11` (leave medical notes) rely on `MOD-32` Document Management private signed storage (`tenants/{schoolId}/...`).

---

## 4. Shared UI/UX & Governance Baseline

- **Colors**: `#2563EB` (Royal Blue), `#4338CA` (Indigo), `#7C3AED` (Violet), `#9333EA` (Purple), `#C026D3` (Fuchsia Accent) — `#C0263D` prohibited.
- **Typography**: `Plus Jakarta Sans` (headings/KPIs) and `Inter` (body/tables/forms, `tabular-nums` for admission numbers, dates, attendance counts).
- **Surfaces & Themes**: Glassmorphism sticky header & collapsible sidebar, soft pastel status badges/empty states, rounded cards, Recharts charts, Motion for React transitions (`prefers-reduced-motion` honored), Light & Dark themes, WCAG 2.1 AA contrast, keyboard navigation.
- **Unresolved Decisions Carried Forward (Not Treated as Approved)**: Default seed roles (`16` vs. `41`), small-school sole-accountant SoD exception, break-glass consent mode (`FR-SA-018`), MFA/session timeout defaults, commercial pricing/trial/grace terms, manual vs. auto onboarding approval, numerical NFR targets, DPDP Act 2023 child-data legal review, and Docker Desktop WSL 2 / Windows virtualization engine prerequisite.
