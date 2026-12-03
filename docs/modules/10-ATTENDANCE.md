# Module Specification: MOD-11 — Attendance

> **Identifier & File Path Reconciliation Note**: Per [docs/04-MODULE-SPECIFICATIONS-INDEX.md](../04-MODULE-SPECIFICATIONS-INDEX.md) (`MOD-INDEX-001`), **Attendance** retains Module Identifier **`MOD-11`** (`FR-ATT-001`) so cross-references in completed Phase 1.5.1 specs (`MOD-01`–`MOD-06`, where `MOD-10` is *Teachers and Staff*) remain consistent, while this document is saved at `docs/modules/10-ATTENDANCE.md` per Phase 1.5.2 assignment.

**Module Identifier**: `MOD-11`  
**Module Name**: Attendance  
**SRS Traceability**: `FR-ATT-001`, `FR-INT-010`, `BR-006`, `BR-016`, `NFR-SEC-017`  
**RBAC Traceability**: `SCH-001`..`005`, `SCH-008`..`010` (Teachers/Substitutes), `SCH-015` (`ATTENDANCE_COORDINATOR`), `SCH-022`..`024` (Staff Attendance boundary), `SCH-039`..`041` (Parent/Student views & leave requests)  
**Phase**: Phase 1.5.2 — Admissions and Student Management  
**Last Updated**: 2026-12-03

---

## 1. Module Purpose & Business Objectives

- **Purpose**: Manages daily and period/subject-wise student attendance, configurable attendance statuses and calculation formulas, student/parent leave requests with document support and attendance sync, post-cutoff correction approvals, attendance locking, automated absence/late/low-attendance notifications, conceptual staff attendance boundaries (`MOD-10`/`20`/`21`), attendance reports, and future hardware integration boundaries.
- **Business Objectives**:
  1. Enable rapid, frictionless daily/period attendance marking with zero duplicate submission corruption.
  2. Enforce strict attendance calculation rules (**Holidays and Not Marked days never count as absences**).
  3. Maintain tamper-evident post-cutoff correction approvals (`BR-006`) and parent absence notifications without leaking unnecessary sensitive details.

---

## 2. Functional & Non-Functional Requirements

### 2.1 Functional Requirements (`MOD11-FR-*`)

| Req ID | Requirement Name | Description & Expected Behaviour | SRS / RBAC Ref | Priority |
| :--- | :--- | :--- | :--- | :--- |
| **MOD11-FR-001** | **Attendance Dashboard** | Displays 11 KPIs & charts: Total Enrolled Students, Present, Absent, Late Arrivals, Approved Leave, Attendance %, Unmarked Classes/Sections, Class-wise & Section-wise Attendance breakdown, Monthly Attendance Trends (Recharts line/area chart), and Pending Correction Requests. | `FR-ATT-001`, `FR-RPT-001` | Must Have |
| **MOD11-FR-002** | **Student Attendance Marking (Daily, Period & Subject)** | Supports Daily (homeroom), Period-wise, and Subject-wise attendance (school-configurable per stage) with Bulk "Mark All Present + Exceptions" UX, Individual marking, Draft Save, Final Submit, and Date/Enrollment validation (blocks before `admissionDate`, after `withdrawalDate`, or on Holidays). | `FR-ATT-001`, `MOD-06` | Must Have |
| **MOD11-FR-003** | **Configurable Statuses & Percentage Formula** | Supports `PRESENT`, `ABSENT`, `LATE`, `HALF_DAY`, `APPROVED_LEAVE`, `MEDICAL_LEAVE`, `SCHOOL_ACTIVITY`, `HOLIDAY`, and `NOT_MARKED`. Formula clearly configurable per school (default numerator = `PRESENT + LATE + HALF_DAY*(0.5 configurable) + SCHOOL_ACTIVITY` [and optionally excused leaves]; denominator = `Total Instructional Marked Days`; **`HOLIDAY` and `NOT_MARKED` NEVER enter absent or denominator totals**). | `FR-ATT-001` | Must Have |
| **MOD11-FR-004** | **Submission, Locking & Audited Corrections** | Same-day/within-cutoff edits allowed to authorized marker (`BR-006`); once locked or past school-configured cutoff window, edits require formal Correction Request (`APPR-005`) with mandatory reason and Principal/Admin/delegated Coordinator approval, logging `oldStatus`, `newStatus`, `actor`, `approver`, `reason`, `timestamp`. | `BR-006`, `APPR-005` | Must Have |
| **MOD11-FR-005** | **Student Leave Request & Attendance Sync** | Allows Parents (`SCH-039`/`040`) or authorized staff to submit Leave Requests (`leaveType`, `startDate`, `endDate`, `reason`, optional private medical doc via `MOD-32`), supports Approve/Reject/Cancel workflows, and automatically marks approved dates as `APPROVED_LEAVE` / `MEDICAL_LEAVE` in attendance registers. | `FR-ATT-001`, `FR-PAR-001` | Must Have |
| **MOD11-FR-006** | **Staff Attendance Conceptual Interface (HR/Payroll Boundary)** | Defines conceptual Staff Attendance tracking (`checkIn`, `checkOut`, `PRESENT`/`LATE`/`EARLY_DEPARTURE`/`HALF_DAY`/`ON_LEAVE`, staff leave sync, correction approval) owned operationally by `MOD-20` HR & consumed by `MOD-21` Payroll—keeping student and staff attendance ledgers cleanly separated. | `FR-HRM-001`, `FR-PRL-001` | Should Have (with HR/Payroll) |
| **MOD11-FR-007** | **Attendance Notifications & Alert Governance** | Dispatches authorized notifications for Absence, Late Arrival, Leave Approval/Rejection, Correction Update, Low Attendance Warning (configurable threshold e.g., `<75%`), and Teacher Unmarked-Class Reminders via BullMQ (`MOD-30`). Enforces parent opt-in/custody rules (`MOD-09`), deduplication key `(studentId, date, eventType)`, retries, and **zero unnecessary sensitive info (e.g., medical diagnosis) in SMS/Push text**. | `FR-NTF-001`, `FR-MT-012` | Must Have |
| **MOD11-FR-008** | **Attendance Reports & Exports** | Generates 10 reports: Daily, Weekly, Monthly, Academic Year, Student-wise, Class-wise, Section-wise, Staff Attendance (HR-scoped), Low Attendance, and Correction Audit reports with authorized PDF & XLSX/CSV exports (`FR-APP-017`). | `FR-RPT-001`, `FR-APP-017` | Must Have |
| **MOD11-FR-009** | **Future Hardware & Offline Attendance Integrations** | Conceptual extension contracts for **RFID**, **QR Code**, **Biometric** (`FR-INT-010`), **Mobile App** (`FR-INT-012`), and **Offline Attendance Sync** (queued idempotent sync). Classified strictly as **Future Release (`Release 2.0+`)**. **Prohibition**: Facial recognition or biometric collection must NOT be enabled by default and requires separate privacy, legal, and security review before adoption. | `FR-INT-010`, `FR-INT-012`, `NFR-SEC-023` | Future Release |

### 2.2 Non-Functional Requirements (`MOD11-NFR-*`)

| Req ID | Requirement | Target / Constraint | SRS Ref |
| :--- | :--- | :--- | :--- |
| **MOD11-NFR-001** | Concurrency & Duplicate Prevention | Composite uniqueness on `(schoolId, academicYearId, sectionId, date, periodSlotId_or_DAILY, studentId)` + optimistic version check prevents duplicate registers or silent concurrent overwrite. | `NFR-DB-001`, `NFR-CONC-001` |
| **MOD11-NFR-002** | Notification Deduplication | Re-saving attendance within cutoff window checks `notificationDispatched` marker so parents don't receive duplicate absence SMS bursts. | `FR-MT-012` |

---

## 3. Authorized Roles & Permission Identifiers

- `attendance.view` — `SCH-001`..`009` (teachers scoped to assigned classes/subjects), `SCH-015`
- `attendance.mark` — `SCH-002`..`005`, `SCH-008`..`010` (substitute scoped to covered slot only), `SCH-015`
- `attendance.correct` — `SCH-002`..`005`, `SCH-008`, `SCH-015` (within cutoff OR creates correction request post-cutoff)
- `attendance.approve` — `SCH-001`, `SCH-002`, `SCH-004`, `SCH-015` (only if explicitly delegated per school policy)
- `attendance.export` — `SCH-001`..`005`, `SCH-008` (own class), `SCH-015`
- `portal.child.view` / `portal.leave.request` (`SCH-039`, `SCH-040`), `portal.self.view` (`SCH-041`).

---

## 4. Sidebar Menu Structure & Proposed Routes

```text
Attendance (Sidebar Group)
├── Attendance Dashboard     -> /app/attendance
├── Mark Attendance          -> /app/attendance/mark
├── Attendance Calendar      -> /app/attendance/calendar
├── Leave Requests           -> /app/attendance/leaves
├── Correction Requests      -> /app/attendance/corrections
├── Staff Attendance (Concept)-> /app/hr/attendance (managed under HR boundary)
└── Attendance Reports       -> /app/attendance/reports
```

---

## 5. Page-Level Specifications (`MOD-11` — 6 Pages)

### Page 1: Attendance Dashboard
- **URL Route**: `/app/attendance` | **Purpose**: Real-time daily attendance pulse, unmarked class alerts, monthly trend chart, and pending correction/leave approvals.
- **Authorized Roles & Permissions**: `SCH-001`..`005`, `SCH-008` (class-scoped), `SCH-015` (`attendance.view`).
- **Dashboard Cards & Charts**: `Total Enrolled`, `Present`, `Absent`, `Late`, `Approved Leave`, `Attendance %`, `Unmarked Classes`; Recharts `Monthly Attendance Trend` + `Class/Section Attendance Bar Chart`; `Pending Correction Requests` & `Pending Leave Requests` lists.
- **Mobile Layout**: Compact KPI strip + priority `"Mark Unmarked Classes"` cards.

### Page 2: Attendance Marking Interface (Daily / Period / Bulk)
- **URL Route**: `/app/attendance/mark` | **Purpose**: Fast, keyboard- and touch-friendly register for marking Daily or Period/Subject attendance.
- **Authorized Roles & Permissions**: `attendance.mark` (strictly scoped to assigned class/section/slot).
- **Controls**: Select `Date` (blocks future/holiday/closed-year), `Class & Section`, `Mode` (`Daily` or `Period Slot` from `MOD-06`), `Mark All Present` bulk button, per-student status pills (`P`, `A`, `L`, `HD`, `AL`, `ML`, `SA`), optional arrival time (for `LATE`) & remark.
- **Actions**: `Save Draft`, `Submit & Lock / Notify Parents` (confirmation dialog showing `X Present, Y Absent — Send Absence Alerts?`).
- **Validation & Concurrency**: Optimistic `updatedAt` check warns if another authorized user submitted the same class/date concurrently; blocks students whose `admissionDate > date` or `withdrawalDate < date`.
- **Mobile Layout**: Student cards with large >=44px single-tap `P / A / L` segmented toggle buttons.

### Page 3: Attendance Calendar (Student / Class Monthly Grid)
- **URL Route**: `/app/attendance/calendar` | **Purpose**: Visual monthly calendar showing status badges per day (`Present`, `Absent`, `Late`, `Leave`, `Holiday`, `Not Marked`) with soft-pastel color coding and summary percentages.
- **Authorized Roles & Permissions**: Staff (`attendance.view` within scope), Parent (`portal.child.view`), Student (`portal.self.view`).
- **Acceptance Criteria**: Holidays display pastel grey/lavender `Holiday` tag and are excluded from absence/total instructional denominators.

### Page 4: Leave Request & Approval Interface
- **URL Route**: `/app/attendance/leaves` (and `/parent/leaves`) | **Purpose**: Submit, review, approve, reject, or cancel student leave requests with optional medical attachment (`MOD-32` private storage).
- **Authorized Roles & Permissions**: Parents submit (`portal.leave.request`); Class Teacher/Principal/Admin/Coordinator view & approve per school policy.
- **Table Columns**: `Student`, `Class/Sec`, `Leave Type`, `Dates (Days)`, `Submitted By`, `Attachment`, `Status Pill`, `Actions` (`Approve`, `Reject`, `Cancel`).
- **Acceptance Criteria**: Approving leave automatically populates `APPROVED_LEAVE`/`MEDICAL_LEAVE` on overlapping instructional days (skipping holidays).

### Page 5: Attendance Correction Requests
- **URL Route**: `/app/attendance/corrections` | **Purpose**: Maker-checker review queue for editing locked/post-cutoff historical attendance (`BR-006`, `APPR-005`).
- **Authorized Roles & Permissions**: Request: `attendance.correct`; Approve/Reject: `attendance.approve` (`SCH-001`, `SCH-002`, `SCH-004`, delegated `SCH-015`).
- **Table Columns**: `Date`, `Student`, `Class/Sec`, `Original Status -> Requested Status`, `Reason`, `Requested By`, `Status`, `Actions` (`Approve`, `Reject`).
- **Acceptance Criteria**: Self-approval blocked when school enforces SoD; approval updates register & writes immutable `FR-AUD-001` diff.

### Page 6: Attendance Reports
- **URL Route**: `/app/attendance/reports` | **Purpose**: Filterable analytics and export center for all 10 attendance report types (`Daily`, `Weekly`, `Monthly`, `Academic Year`, `Student-wise`, `Class-wise`, `Section-wise`, `Staff` [HR-gated], `Low Attendance`, `Corrections`).
- **Authorized Roles & Permissions**: `attendance.view` + `reports.view` (`attendance.export` for PDF/XLSX/CSV).
- **Acceptance Criteria**: Staff attendance report tab strictly hidden & `403` blocked for users lacking `hr.view`.

---

## 6. Form-Level Specifications (`MOD-11` — 3 Major Forms)

### Form 11.1: Bulk / Individual Attendance Submission Form (`ATT_MARK_FORM`)

| Field Name | Internal Field ID | Input Type | Req/Opt | Default | Validation Rules | Allowed Values | Editable Roles | Sensitive Class | Error Message | Business Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Attendance Date | `attendanceDate` | Date | Required | Today | Inside active year; `<= today` (configurable); not a `Holiday` | Valid working date | `002`..`005`, `008`..`010`, `015` | Scope | "Attendance cannot be marked on a holiday or future date." | Closed years locked (`BR-002`). |
| Class, Section & Optional Period | `classId`, `sectionId`, `periodSlotId` | Dependent Selects | Req (`periodSlotId` if period mode) | User assigned | User authorized for `(classId, sectionId, periodSlotId)` | Authorized classes/slots | Same as above | Scope | "You are not assigned to mark attendance for this class." | Enforces teacher/substitute scope. |
| Student Entries | `entries[]` (`studentId`, `status`, `arrivalTime`, `remark`) | Repeater Grid | Required | `PRESENT` (or existing) | `studentId` active on `attendanceDate` (`admissionDate <= date <= exitDate`); valid status | `PRESENT`, `ABSENT`, `LATE`, `HALF_DAY`, `APPROVED_LEAVE`, `MEDICAL_LEAVE`, `SCHOOL_ACTIVITY` | Same as above | Student Attendance | "Cannot mark attendance before admission or after withdrawal." | `HOLIDAY`/`NOT_MARKED` not manually marked as absence. |
| Send Notifications? | `dispatchAlerts` | Checkbox | Optional | `true` | Boolean | `true` / `false` | `002`..`005`, `008`, `015` | Alert Trigger | — | Deduplicates against already-sent alerts. |

### Form 11.2: Leave Request Form (`ATT_LEAVE_FORM`)

| Field Name | Internal Field ID | Input Type | Req/Opt | Default | Validation Rules | Allowed Values | Editable Roles | Sensitive Class | Error Message | Business Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Student | `studentId` | Select | Required | Linked child | Active student in user's linked children / class scope | Linked/class students | `039`, `040`, `001`..`004`, `008` | Child Scope | "Select an authorized student." | Enforces `CUSTODY_RESTRICTED` block. |
| Leave Type | `leaveType` | Select | Required | `GENERAL` | Valid enum | `GENERAL`, `MEDICAL`, `FAMILY_EVENT`, `SCHOOL_REPRESENTATION` | Same | Academic | "Select leave type." | Maps to `APPROVED_LEAVE` or `MEDICAL_LEAVE`. |
| Start Date & End Date | `startDate`, `endDate` | Date Pickers | Required | Today | `endDate >= startDate`; within open academic year; no overlapping active leave | Valid dates | Same | Schedule | "Leave dates overlap an existing request or are invalid." | Skips holidays when syncing register. |
| Reason | `reason` | Textarea | Required | `""` | Min 5, max 500 chars | UTF-8 text | Same | Sensitive Note | "Provide a brief leave reason (5–500 chars)." | Excluded from SMS/push text. |
| Supporting Document | `attachmentFile` | File Upload | Optional (Configurable Req for >3d Medical) | `null` | PDF/PNG/JPG <= 5 MB; private S3 (`MOD-32`) | `.pdf`, `.png`, `.jpg` | Same | **Medical Private Doc** | "Upload valid PDF/image under 5 MB." | Restricted viewing (`MOD-08` Sec 9). |

### Form 11.3: Post-Cutoff Attendance Correction Request Form (`ATT_CORRECTION_FORM`)

| Field Name | Internal Field ID | Input Type | Req/Opt | Default | Validation Rules | Allowed Values | Editable Roles | Sensitive Class | Error Message | Business Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Target Attendance Record | `attendanceRecordId` | Read-only Ref | Required | Selected row | Existing record in open academic year | Record ID | `002`..`005`, `008`, `015` | Scope | "Target attendance record not found." | — |
| Requested New Status | `requestedStatus` | Select | Required | Current status | `!= currentStatus`; valid markable status | `PRESENT`, `ABSENT`, `LATE`, `HALF_DAY`, `APPROVED_LEAVE`, `MEDICAL_LEAVE`, `SCHOOL_ACTIVITY` | Same | Academic | "New status must differ from current status." | — |
| Correction Reason | `reason` | Textarea | Required | `""` | Min 10, max 500 chars | Text | Same | Audit | "Provide a detailed correction reason (min 10 chars)." | Stored immutably in audit trail (`BR-006`). |

---

## 7. Cross-Module Dependencies, Edge Cases & MVP Classification

- **Cross-Module Dependencies**: `MOD-01` (Working days & Holidays), `MOD-02` (Branches), `MOD-03` (Academic Year bounds & closed-year lock), `MOD-04` (Classes/Sections), `MOD-06` (Period slots & Substitutions), `MOD-08` (Student enrollment/admission/withdrawal dates), `MOD-09` (Parent custody & notification preferences), `MOD-10` / `MOD-20` / `MOD-21` (Staff Attendance boundary), `MOD-29` (Events/Holidays), `MOD-30` (Notifications), `MOD-31` (Reports), `MOD-32` (Leave medical docs).
- **Critical Edge Cases Handled**:
  - **Holidays & Not Marked**: Never counted as absences or inside percentage denominators.
  - **Before Enrollment / After Withdrawal**: Marking UI & API exclude/reject dates outside `[admissionDate, withdrawalDate]`.
  - **Concurrent Updates & Duplicate Submissions**: Composite unique key + optimistic locking prevent duplicate rows or silent race overwrites.
  - **Failed Notifications**: BullMQ retries with exponential backoff; notification outage never rolls back saved attendance.
- **Test Scenarios**:
  - `TC-MOD11-001` *(Positive)*: Class Teacher marks 38 Present, 2 Absent for Grade 5A -> saves once, sends deduplicated absence notice to 2 verified active Parents only.
  - `TC-MOD11-002` *(Negative)*: Attempting to mark attendance on declared Diwali Holiday or before student's `admissionDate` -> blocked `400`.
  - `TC-MOD11-003` *(Negative)*: Teacher edits attendance 48 hours past 24h cutoff directly -> blocked `403 Cutoff Elapsed — Submit Correction Request`.
  - `TC-MOD11-004` *(Positive)*: Attendance percentage calculation over 20 school days with 2 Holidays, 1 Not Marked, 15 Present, 2 Absent -> calculates `15 / 17 = 88.24%` (never penalizing Holiday or Not Marked).
  - `TC-MOD11-005` *(Negative)*: Parent A requests leave or views attendance for unlinked Student B -> returns `403 Forbidden`.
- **MVP Classification**: **Must Have (MVP 1.0)** for Dashboard, Daily Attendance, Statuses & Percentage Engine, Leave Requests, Post-Cutoff Corrections, Absence Notifications, and Core Reports; **Should Have (Release 1.1)** for Period/Subject-wise attendance, Low-Attendance automated alerts, and Staff Attendance HR bridge; **Future Release (`Release 2.0+`)** for RFID/QR/Biometric/Mobile/Offline sync (`MOD11-FR-009` — requiring separate legal/privacy/security review).
