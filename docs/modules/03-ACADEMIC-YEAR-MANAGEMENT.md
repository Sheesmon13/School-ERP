# Module Specification: MOD-03 — Academic Year Management

**Module Identifier**: `MOD-03`  
**Module Name**: Academic Year Management  
**SRS Traceability**: `FR-ACY-001`, `FR-MT-003`, `FR-ONB-007`, `FR-APP-008`, `BR-002`, `BR-003`, `BR-015`  
**RBAC Traceability**: `SCH-001` (`SCHOOL_OWNER`), `SCH-002` (`SCHOOL_ADMIN`), `SCH-003` (`BRANCH_ADMIN`), `SCH-004` (`PRINCIPAL`), `SCH-005` (`VICE_PRINCIPAL`), All School Roles (`academic_years.view`)  
**Phase**: Phase 1.5.1 — School Administration and Academic Foundation  
**Last Updated**: 2026-12-03

---

## 1. Module Purpose & Business Objectives

- **Purpose**: Governs institutional academic sessions (e.g., `2026–2027`, default April 1–March 31 for India, configurable for international calendars), academic terms/semesters, session switching, controlled year rollover, historical read-only protection, and transition approvals.
- **Business Objectives**:
  1. Partition enrollments, attendance, exams, timetables, and fee schedules cleanly by academic session.
  2. Guarantee zero accidental mutation of closed/archived academic years (`BR-002`).
  3. Enable smooth year-end rollover by copying eligible structural templates (classes, sections, subjects, promotion mappings) while **strictly prohibiting automatic duplication of financial transactions or historical attendance records**.

---

## 2. Functional & Non-Functional Requirements

### 2.1 Functional Requirements (`MOD03-FR-*`)

| Req ID | Requirement Name | Description & Expected Behaviour | SRS / RBAC Ref | Priority |
| :--- | :--- | :--- | :--- | :--- |
| **MOD03-FR-001** | **Academic Year Listing & Overview** | Lists all `UPCOMING`, `ACTIVE`, `CLOSING`, and `CLOSED`/`ARCHIVED` academic years for the school/branch with current-year highlight, term count, and rollover status. | `FR-ACY-001` | Must Have |
| **MOD03-FR-002** | **Create & Edit Academic Year** | Creates/updates academic year name, code, start date, end date, and branch scope; blocks overlapping active/upcoming date ranges within the same branch. | `FR-ACY-001`, `FR-ONB-007` | Must Have |
| **MOD03-FR-003** | **Terms & Semesters Management** | Configures 1 to N academic terms/semesters inside an academic year (e.g., Term 1: Apr–Sep, Term 2: Oct–Mar; or Quarters/Semesters) with non-overlapping dates inside parent year bounds. | `FR-ACY-001`, `FR-EXM-001` | Must Have |
| **MOD03-FR-004** | **Academic Calendar Integration** | Links academic year & term dates to institutional holidays (`MOD-01`) and academic events (`MOD-29`), showing non-working days and exam windows. | `FR-EVT-001` | Should Have |
| **MOD03-FR-005** | **Academic Year Switching & Historical Read-Only Access** | Header year switcher updates `activeAcademicYearId` in UI/API context. Selecting a `CLOSED`/`ARCHIVED` year displays a prominent `"Historical Year — Read-Only"` banner and disables all create/edit/delete mutations cleanly. | `FR-APP-008`, `FR-MT-003`, `BR-002` | Must Have |
| **MOD03-FR-006** | **Academic Year Activation & Closing Approval** | Transitions an `UPCOMING` year to `ACTIVE` (demoting prior active year only via controlled transition approval) and closes completed years (`ACTIVE -> CLOSED -> ARCHIVED`), requiring Principal/Owner approval. | `BR-002`, `APPR-004` | Must Have |
| **MOD03-FR-007** | **Guided Academic Year Rollover Wizard** | Safely initializes Year `N+1` by copying **only eligible structural configurations** (Classes & Sections `MOD-04`, Promotion Maps, Subjects & Class-Subject mappings `MOD-05`, optional Fee Structure *templates* `MOD-17`, optional Timetable *templates* `MOD-06`). **Explicit Prohibition**: Never copies fee payments, receipts, invoices, exam marks, or historical attendance logs. | `BR-002`, `BR-003` | Must Have |
| **MOD03-FR-008** | **Audited Closed-Year Override** | Allows strictly authorized `SCHOOL_OWNER` / `PRINCIPAL` (`academic_years.override`) to open a time-boxed, written-reason audited correction window on a `CLOSED` year when clerical fixes are legally required. | `BR-002`, `FR-AUD-001` | Should Have |

### 2.2 Non-Functional Requirements (`MOD03-NFR-*`)

| Req ID | Requirement | Target / Constraint | SRS Ref |
| :--- | :--- | :--- | :--- |
| **MOD03-NFR-001** | Server-Side Year Lock Guard | NestJS guard checks `academicYear.status`; mutations targeting `CLOSED`/`ARCHIVED` years reject `403 Academic Year Locked` unless valid audited override token exists. | `NFR-SEC-014`, `BR-002` |
| **MOD03-NFR-002** | Idempotent Rollover | Rollover wizard uses idempotency token and transactional writes so retry/refresh never duplicates Year `N+1` classes or subjects. | `NFR-REL-001` |

---

## 3. Authorized Roles & Permission Identifiers

- `academic_years.view` — **All Authenticated School Roles** (for switching & viewing authorized year data)
- `academic_years.create` — `SCH-001`, `SCH-002`, `SCH-004`
- `academic_years.update` — `SCH-001`, `SCH-002` (open/upcoming years only)
- `academic_years.archive` — `SCH-001`, `SCH-002`, `SCH-004` (closing/archiving transition)
- `academic_years.override` — `SCH-001`, `SCH-004` (time-boxed closed-year unlock + audit).

---

## 4. Sidebar Menu Structure & Proposed Routes

```text
Academic Years (under Academics / Setup)
├── Academic Years List    -> /app/academic-years
├── Create Academic Year   -> /app/academic-years/new
├── Year Detail & Terms    -> /app/academic-years/[yearId]
└── Year Rollover Wizard   -> /app/academic-years/[yearId]/rollover
```

---

## 5. Page-Level Specifications (`MOD-03` — 4 Pages)

### Page 1: Academic Years Listing
- **URL Route**: `/app/academic-years` | **Purpose**: View all academic sessions, current active year badge, term breakdown, and initiate creation/activation/closing/rollover.
- **Authorized Roles & Permissions**: View: `SCH-001`..`005`, `SCH-011`, `SCH-016`, `SCH-037` (`academic_years.view`); Manage: `academic_years.create`/`update`/`archive`.
- **Breadcrumbs**: `Dashboard / Academics / Academic Years`
- **Page Header**: Title `Academic Year Management`, Current Active Session Pill (`2026–2027 (Active)`).
- **Primary / Secondary Actions**: Primary: `+ Create Academic Year` (`academic_years.create`); Secondary: `Start Year Rollover` (`academic_years.create`).
- **Statistics Cards (4)**: `Current Active Year` | `Configured Terms` | `Days Remaining in Session` | `Historical Closed Years`.
- **Search & Filters**: Search by year name/code; filter by `Branch` (if branch-overridden) and `Status` (`UPCOMING`, `ACTIVE`, `CLOSED`, `ARCHIVED`).
- **Data Table Columns**: `Year Name`, `Branch Scope`, `Start Date`, `End Date`, `Terms`, `Current Badge`, `Status`, `Actions` (`View/Terms`, `Edit`, `Set Active`, `Rollover to Next`, `Close/Archive`, `Audited Unlock`).
- **Modals & Dialogs**: Confirmation dialogs for `Set Active` (warns switch of default session for all staff/portals), `Close Academic Year` (runs pre-close readiness checklist + typed confirmation), and `Audited Unlock` (requires reason + auto-expiry duration).
- **States**: Skeleton loaders; soft-pastel empty state if no upcoming year configured; `403` screen if unauthorized.
- **Mobile Layout**: Timeline cards highlighting the current year with gradient border (`#2563EB` -> `#7C3AED`).
- **Acceptance Criteria**: Only one `ACTIVE` current academic year exists per `(schoolId, branchId)` scope at a time.

### Page 2: Create / Edit Academic Year
- **URL Route**: `/app/academic-years/new` (and modal/subroute for open year edits) | **Purpose**: Create new session or edit an `UPCOMING`/`ACTIVE` session's metadata and terms.
- **Authorized Roles & Permissions**: `SCH-001`, `SCH-002`, `SCH-004` (`academic_years.create` / `academic_years.update`).
- **Breadcrumbs**: `Dashboard / Academics / Academic Years / Create`
- **Forms**: `Academic Year Form` (`Form 3.1`) + inline `Terms / Semesters Builder` (`Form 3.2`).
- **Acceptance Criteria**: Overlapping dates in same branch rejected; terms outside `[startDate, endDate]` rejected inline.

### Page 3: Academic Year Detail, Terms & Readiness Checklist
- **URL Route**: `/app/academic-years/[yearId]` | **Purpose**: Inspect terms/semesters, academic calendar dates, module linkage counts (classes, enrolled students, unpublished exams, pending fee arrears), and close/archive readiness.
- **Authorized Roles & Permissions**: `SCH-001`..`005` (`academic_years.view`, actions gated by `archive`/`override`).
- **Breadcrumbs**: `Dashboard / Academics / Academic Years / [Year Name]`
- **Widgets**: Pre-Close Readiness Checklist (warns if unpublished exam results or pending student promotions exist before closing—never silently deletes anything); Academic Terms table.
- **Acceptance Criteria**: Closed year displays `"Read-Only"` lock pill and hides edit buttons.

### Page 4: Academic Year Rollover Wizard
- **URL Route**: `/app/academic-years/[yearId]/rollover` | **Purpose**: 4-step wizard (`1. Select Target Year -> 2. Select Eligible Configs to Copy -> 3. Review Impact & Exclusions -> 4. Confirm & Execute`) copying structural setup safely.
- **Authorized Roles & Permissions**: `SCH-001`, `SCH-002`, `SCH-004` (`academic_years.create`).
- **Breadcrumbs**: `Dashboard / Academics / Academic Years / [Year Name] / Rollover`
- **Explicit Exclusion Notice**: UI explicitly displays locked informational badge: *"Historical attendance records, exam marks, fee receipts, and financial transactions are NEVER duplicated during rollover."*
- **Acceptance Criteria**: Target year receives selected classes/sections/subjects/promotion maps cleanly; zero duplicate fee receipts or attendance rows created.

---

## 6. Form-Level Specifications (`MOD-03` — 3 Forms)

### Form 3.1: Academic Year Form (`ACY_YEAR_FORM`)

| Field Name | Internal Field ID | Input Type | Req/Opt | Default | Validation Rules | Allowed Values | Editable Roles | Sensitive Class | Error Message | Business Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Academic Year Name | `yearName` | Text | Required | e.g. `2026-2027` | 4–40 chars; unique per `(schoolId, branchId)` | Text | `SCH-001`, `SCH-002`, `SCH-004` | Config | "Academic year name must be unique." | Shown in header year switcher. |
| Year Code | `yearCode` | Text | Required | `AY26-27` | 3–20 chars uppercase alphanumeric/dash | `[A-Z0-9-]+` | `SCH-001`, `SCH-002` | Internal ID | "Enter valid unique year code." | Used in admission/TC prefixes if configured. |
| Applicable Branch | `branchId` | Select | Required | `ALL_BRANCHES` (or active branch) | Valid school branch or school-wide | School branches | `SCH-001`, `SCH-002` | Scope | "Select valid branch scope." | Supports branch-specific academic calendars if needed. |
| Start Date | `startDate` | Date | Required | `YYYY-04-01` | Valid date; no overlap with other years in same branch | ISO Date | `SCH-001`, `SCH-002`, `SCH-004` | Config | "Start date overlaps with an existing academic year." | Locked once attendance/fee transactions exist. |
| End Date | `endDate` | Date | Required | `YYYY+1-03-31` | Strictly `> startDate`; max span 24 months | ISO Date | `SCH-001`, `SCH-002`, `SCH-004` | Config | "End date must be after start date." | Bounds term dates & attendance marking. |
| Set as Current Active | `isCurrent` | Switch | Optional | `false` | Only via activation approval if another year is active | Boolean | `SCH-001`, `SCH-002`, `SCH-004` | Critical Config | "Confirm transition to change the active academic year." | Triggers transition approval/confirmation. |

### Form 3.2: Term / Semester Item Form (`ACY_TERM_FORM`)

| Field Name | Internal Field ID | Input Type | Req/Opt | Default | Validation Rules | Allowed Values | Editable Roles | Sensitive Class | Error Message | Business Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Term Name | `termName` | Text | Required | `Term 1` | 2–60 chars; unique within `academicYearId` | Text | `SCH-001`, `SCH-002`, `SCH-004` | Config | "Term name must be unique in this year." | Used in Exams & Report Cards (`MOD-14`/`15`). |
| Term Type | `termType` | Select | Required | `TERM` | Valid enum | `TERM`, `SEMESTER`, `QUARTER`, `TRIMESTER` | `SCH-001`, `SCH-002`, `SCH-004` | Config | "Select valid term type." | Supports Indian & international schools. |
| Term Start & End Date | `termStartDate`, `termEndDate` | Date Pickers | Required | Within year | Inside `[year.startDate, year.endDate]`; `termEndDate > termStartDate`; no overlap with sibling terms | ISO Date | `SCH-001`, `SCH-002`, `SCH-004` | Config | "Term dates must fall within academic year and not overlap." | Governs term-based fee installments & exams. |
| Display Order | `sortOrder` | Number | Required | `1` | Positive integer >= 1 | Integer | `SCH-001`, `SCH-002`, `SCH-004` | Config | "Order must be >= 1." | Orders terms chronologically. |

### Form 3.3: Rollover Configuration Selection Form (`ACY_ROLLOVER_FORM`)

| Field Name | Internal Field ID | Input Type | Req/Opt | Default | Validation Rules | Allowed Values | Editable Roles | Sensitive Class | Error Message | Business Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Source Academic Year | `sourceYearId` | Select | Required | Current active year | Existing year in same school/branch | School years | `SCH-001`, `SCH-002`, `SCH-004` | Config | "Select source academic year." | Read-only snapshot source. |
| Target Academic Year | `targetYearId` | Select | Required | New upcoming year | `!= sourceYearId`; `status = UPCOMING` | Upcoming years | `SCH-001`, `SCH-002`, `SCH-004` | Config | "Target year must be an upcoming session." | Blocks rolling into a closed year. |
| Copy Classes & Sections | `copyClasses` | Checkbox | Required | `true` | Boolean (copies structure + capacities, not student enrollments) | Boolean | `SCH-001`, `SCH-002`, `SCH-004` | Config | — | Student enrollments move via Promotion (`BR-003`). |
| Copy Subjects & Mappings | `copySubjects` | Checkbox | Required | `true` | Requires `copyClasses = true` if copying class-subject maps | Boolean | `SCH-001`, `SCH-002`, `SCH-004` | Config | "Enable Classes copy to copy class-subject mappings." | Preserves curriculum structure. |
| Copy Class Promotion Maps | `copyPromotionMaps` | Checkbox | Optional | `true` | Boolean | Boolean | `SCH-001`, `SCH-002`, `SCH-004` | Config | — | Guides Year `N -> N+1` promotion. |
| Copy Fee Structure Templates | `copyFeeTemplates` | Checkbox | Optional | `false` | Copies fee head/slab *definitions* only (never student invoices/payments) | Boolean | `SCH-001`, `SCH-016` (if allowed) | Financial Config | — | Zero financial transactions duplicated. |
| Copy Timetable Templates | `copyTimetableTemplates` | Checkbox | Optional | `false` | Copies into `DRAFT` state in target year | Boolean | `SCH-001`, `SCH-002`, `SCH-004` | Config | — | Must be verified & published separately. |

---

## 7. Cross-Module Dependencies & Approval Workflows

- **Transition Approval (`BR-002`)**: Activating a new academic year or closing a completed year requires `SCH-001` (`SCHOOL_OWNER`) or `SCH-004` (`PRINCIPAL`) sign-off after reviewing pre-close readiness checks (pending promotions, unpublished exam marks).
- **Module Dependencies**:
  - **Admissions (`MOD-07`)**: Applications target an `UPCOMING` or `ACTIVE` academic year.
  - **Students & Promotion (`MOD-08`)**: Student enrollments are `(studentId, academicYearId, classId, sectionId)`; promotion bridges `Year N -> Year N+1` (`BR-003`).
  - **Attendance (`MOD-11`)**: Attendance dates strictly validated within active academic year dates; historical year attendance read-only.
  - **Examinations (`MOD-14`)**: Exam cycles bind to `academicYearId` + optional `termId`.
  - **Fees (`MOD-17`)**: Fee structures bind to `academicYearId`; unpaid arrears link forward cleanly as opening dues without altering closed-year receipts (`BR-002`).
  - **Reports & Portals (`MOD-31`, `MOD-39`/`41`)**: Header year switcher filters historical report cards & receipts cleanly.

---

## 8. Edge Cases, Acceptance Criteria & MVP Classification

- **Edge Cases**: Trying to shrink `endDate` earlier than already-recorded attendance/exam dates (blocked); rolling over twice to the same target year (blocked/idempotent merge warning); closing year while `OVERDUE` unpaid student balances exist (allowed, as balances link forward as opening arrears cleanly).
- **Acceptance Test Scenarios**:
  - `TC-MOD03-001` *(Positive)*: Owner creates `2027-2028` (`UPCOMING`), runs Rollover from `2026-2027` -> classes, sections, and subjects appear in `2027-2028`, while `2027-2028` has **0** attendance records and **0** fee receipts.
  - `TC-MOD03-002` *(Negative)*: Admin attempts to create `2026-2027-B` with overlapping dates in same branch -> rejected `409 Date Range Overlap`.
  - `TC-MOD03-003` *(Negative)*: Teacher switches to closed `2025-2026` and sends `POST /attendance` -> returns `403 Academic Year Locked`.
  - `TC-MOD03-004` *(Positive)*: Principal uses `academic_years.override` with written reason to unlock closed year temporarily -> audit record created with before/after diff and auto-relock expiry.
- **MVP Classification**: **Must Have (MVP 1.0)** for year CRUD, terms, active switcher, closed-year lock, and structural rollover; **Should Have (Release 1.1)** for audited temporary unlock workflow.
