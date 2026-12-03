# Module Specification: MOD-05 — Subjects

**Module Identifier**: `MOD-05`  
**Module Name**: Subjects  
**SRS Traceability**: `FR-SBJ-001`, `FR-CUR-001`, `FR-EXM-001`, `FR-GRD-001`, `BR-015`  
**RBAC Traceability**: `SCH-001`..`SCH-006` (Manage), `SCH-007` (`DEPARTMENT_HEAD` view/dept), `SCH-008`..`009`, `SCH-011` (`subjects.view`), `SCH-039`..`041` (enrolled view)  
**Phase**: Phase 1.5.1 — School Administration and Academic Foundation  
**Last Updated**: 2026-12-03

---

## 1. Module Purpose & Business Objectives

- **Purpose**: Manages the school's subject catalog (Core, Elective, Optional, Practical/Lab, Language, Co-Scholastic), subject groups (e.g., Science PCM/PCB, Commerce, Second Language options), branch & academic-year availability, class-subject curriculum mappings, teacher-subject allocations, and archival safety.
- **Business Objectives**:
  1. Provide a clean, reusable subject master per school with branch & academic-year scoping.
  2. Power downstream Timetable (`MOD-06`), Homework (`MOD-13`), Curriculum (`MOD-12`), Examinations (`MOD-14`), and Report Cards (`MOD-15`).
  3. Guarantee zero deletion of subjects linked to historical marks, homework, or report cards (`BR-015`).

---

## 2. Functional & Non-Functional Requirements

### 2.1 Functional Requirements (`MOD05-FR-*`)

| Req ID | Requirement Name | Description & Expected Behaviour | SRS / RBAC Ref | Priority |
| :--- | :--- | :--- | :--- | :--- |
| **MOD05-FR-001** | **Subject Master Listing & Search** | Lists subjects with code, name, category (`CORE`, `ELECTIVE`, `OPTIONAL`, `PRACTICAL`, `LANGUAGE`, `CO_SCHOLASTIC`), department, branch/year availability, and status. | `FR-SBJ-001` | Must Have |
| **MOD05-FR-002** | **Create, Edit & Archive Subject** | Creates/edits subject catalog entries (`subjectCode` unique per `schoolId`, `subjectName`, category, credit/weekly periods hint, board code) and safely archives unused subjects. | `FR-SBJ-001` | Must Have |
| **MOD05-FR-003** | **Subject Groups & Elective Pools** | Groups related subjects (e.g., `Second Language Group: Hindi / Sanskrit / French`, `Class XI Stream Electives`) with selection rules (`minSelect`, `maxSelect`). | `FR-SBJ-001` | Should Have |
| **MOD05-FR-004** | **Class-Subject Mapping (Year & Branch Scoped)** | Maps subjects onto specific Classes within `(branchId, academicYearId)`, defining whether mandatory/elective, weekly period count, theory/practical split, and report-card display order. | `FR-SBJ-001`, `MOD-04` | Must Have |
| **MOD05-FR-005** | **Teacher-Subject Assignment** | Assigns qualified branch teachers (`SCH-009` / `SCH-008`) to `(classId, sectionId, subjectId)` in the active academic year, granting scoped marks-entry/homework/period-attendance permissions (`Section 7.1`). | `FR-STF-001`, `Section 7.1` (`RBAC`) | Must Have |
| **MOD05-FR-006** | **Historical Reference Protection** | Blocks hard deletion of any subject referenced by exam marks, report cards, homework, syllabus units, or published timetables; allows `Archive` (`INACTIVE`/`ARCHIVED`) cleanly without breaking past transcripts. | `BR-015`, `FR-SBJ-001` | Must Have |

### 2.2 Non-Functional Requirements (`MOD05-NFR-*`)

| Req ID | Requirement | Target / Constraint | SRS Ref |
| :--- | :--- | :--- | :--- |
| **MOD05-NFR-001** | Unique Code & Mapping Integrity | Composite uniqueness on `(schoolId, subjectCode)` and `(branchId, academicYearId, classId, subjectId)`. | `NFR-DB-001` |
| **MOD05-NFR-002** | Teacher Scope Cache Sync | Updating teacher-subject allocations immediately updates affected teacher's contextual RBAC scope cache. | `FR-MT-012` |

---

## 3. Authorized Roles & Permission Identifiers

- `subjects.view` — `SCH-001`..`012`, `SCH-039`..`041` (portal users view only enrolled class/elective subjects)
- `subjects.manage` — `SCH-001`..`006` (Academic Coordinator `SCH-006` scoped to assigned wings/branches; `SCH-003` scoped to assigned branch)
- `reports.view`, `reports.export` — `SCH-001`..`005` for subject allocation & teacher workload summaries.

---

## 4. Sidebar Menu Structure & Proposed Routes

```text
Subjects (under Academics)
├── Subjects Catalog         -> /app/subjects
├── Subject Groups           -> /app/subjects/groups
├── Class-Subject Mapping    -> /app/subjects/class-mapping
└── Teacher Allocations      -> /app/subjects/teacher-assignments
```

---

## 5. Page-Level Specifications (`MOD-05` — 4 Pages)

### Page 1: Subjects Catalog
- **URL Route**: `/app/subjects` | **Purpose**: View, search, create, edit, and archive the school's subject catalog across categories and departments.
- **Authorized Roles & Permissions**: View: `subjects.view`; Manage: `subjects.manage` (`SCH-001`..`006`).
- **Breadcrumbs**: `Dashboard / Academics / Subjects`
- **Primary / Secondary Actions**: Primary: `+ Add Subject` (`subjects.manage`); Secondary: `Subject Groups`, `Class Mapping`, `Teacher Allocations`, `Export Subjects CSV` (`reports.export`).
- **Statistics Cards (4)**: `Total Active Subjects` | `Core Subjects` | `Elective / Language` | `Unassigned Class Subjects`.
- **Search & Filters**: Search code/name; filter by `Category` (`CORE`, `ELECTIVE`, `OPTIONAL`, `PRACTICAL`, `LANGUAGE`, `CO_SCHOLASTIC`), `Department`, `Branch Availability`, `Status` (`ACTIVE`, `ARCHIVED`).
- **Data Table Columns**: `Subject Code`, `Subject Name`, `Category Badge (pastel)`, `Department`, `Practical?`, `Mapped Classes`, `Status`, `Actions` (`Edit`, `Map to Classes`, `Archive`/`Restore`).
- **Forms & Modals**: `Subject Form Modal` (`Form 5.1`), `Archive Confirmation Dialog` (warns if mapped to active classes/timetables; blocks hard delete if historical refs exist).
- **States**: Skeleton table; soft-pastel empty state with `+ Add Subject`; `403` screen for unauthorized roles.
- **Mobile Layout**: Compact cards showing code pill, subject name, category tag, and quick edit menu.
- **Acceptance Criteria**: Attempting to hard-delete subject with historical exam marks returns `409 Referenced By Academic History`.

### Page 2: Subject Groups & Elective Pools
- **URL Route**: `/app/subjects/groups` | **Purpose**: Define grouped elective/language pools (`minSelect`, `maxSelect`) for senior classes and board streams.
- **Authorized Roles & Permissions**: View: `subjects.view`; Manage: `subjects.manage`.
- **Breadcrumbs**: `Dashboard / Academics / Subjects / Subject Groups`
- **Forms**: `Subject Group Modal` (`Group Name`, `Target Classes`, `Subjects in Pool`, `Min/Max Choices`).
- **Acceptance Criteria**: Pool cannot have `minSelect > maxSelect` or `maxSelect > poolSize`.

### Page 3: Class-Subject Mapping
- **URL Route**: `/app/subjects/class-mapping` | **Purpose**: Matrix/list assigning subjects to classes for the active `(branchId, academicYearId)`, setting mandatory/elective flag, weekly periods, and practical linkage.
- **Authorized Roles & Permissions**: View: `subjects.view`; Manage: `subjects.manage`.
- **Breadcrumbs**: `Dashboard / Academics / Subjects / Class Mapping`
- **Primary / Secondary Actions**: `Add Subject to Class`, `Copy Mapping from Previous Year` (if not copied in rollover).
- **Table Columns**: `Class`, `Subject Code & Name`, `Category`, `Mandatory / Elective`, `Weekly Periods`, `Include in Report Card?`, `Display Order`, `Actions` (`Edit`, `Remove`).
- **Acceptance Criteria**: Removing a subject from a class is blocked if active exam marks exist in the current academic year for that class-subject.

### Page 4: Teacher-Subject Allocations
- **URL Route**: `/app/subjects/teacher-assignments` | **Purpose**: Assign subject teachers to `(classId, sectionId, subjectId)` tuples and view teacher weekly subject load.
- **Authorized Roles & Permissions**: View: `subjects.view`; Manage: `SCH-001`..`005` (`subjects.manage`).
- **Breadcrumbs**: `Dashboard / Academics / Subjects / Teacher Allocations`
- **Search & Filters**: Filter by `Class`, `Section`, `Subject`, `Teacher`, or `Unassigned Only`.
- **Table Columns**: `Class & Section`, `Subject`, `Assigned Primary Teacher`, `Co-Teacher (Opt)`, `Weekly Periods`, `Actions` (`Assign / Change Teacher`, `Unassign`).
- **Acceptance Criteria**: Only active staff belonging to the active `branchId` appear in teacher selector.

---

## 6. Form-Level Specifications (`MOD-05` — 2 Major Forms)

### Form 5.1: Subject Master Form (`SBJ_SUBJECT_FORM`)

| Field Name | Internal Field ID | Input Type | Req/Opt | Default | Validation Rules | Allowed Values | Editable Roles | Sensitive Class | Error Message | Business Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Subject Code | `subjectCode` | Text | Required | `""` | Uppercase alphanumeric/dash 2–16 chars; unique per `schoolId` | `[A-Z0-9-]+` | `SCH-001`..`006` | Internal | "Subject code must be unique within the school." | Printed on timetables & board sheets. |
| Subject Name | `subjectName` | Text | Required | `""` | 2–100 chars | Text | `SCH-001`..`006` | Internal | "Enter a valid subject name." | Supports regional/language Unicode titles. |
| Short Name | `shortName` | Text | Optional | `""` | Max 12 chars | Text (`MATH`, `PHY`) | `SCH-001`..`006` | Config | "Short name max 12 characters." | Used in compact timetable grids. |
| Subject Category | `category` | Select | Required | `CORE` | Valid enum | `CORE`, `ELECTIVE`, `OPTIONAL`, `PRACTICAL`, `LANGUAGE`, `CO_SCHOLASTIC` | `SCH-001`..`006` | Academic | "Select subject category." | Governs grading & elective selection. |
| Department | `departmentId` | Select | Optional | `null` | Active `SchoolDepartment` (`MOD-01`) | School departments | `SCH-001`..`006` | Scope | "Invalid department selection." | Drives `DEPARTMENT_HEAD` scope. |
| Has Practical Component | `hasPractical` | Switch | Required | `false` | Boolean | `true` / `false` | `SCH-001`..`006` | Exam Config | — | Links theory + lab slots in Timetable & Exams. |
| Applicable Branches | `branchScope` | Multi-select | Required | `["ALL"]` | `ALL` or specific `branchIds[]` | School branches | `SCH-001`, `SCH-002` | Scope | "Select at least one branch." | Supports campus-specific electives. |
| Status | `status` | Select | Required | `ACTIVE` | Valid enum | `ACTIVE`, `ARCHIVED` | `SCH-001`..`006` | Lifecycle | "Cannot archive while active class mappings exist." | Soft-archive preserves history (`BR-015`). |

### Form 5.2: Class-Subject & Teacher Allocation Form (`SBJ_CLASS_MAP_FORM`)

| Field Name | Internal Field ID | Input Type | Req/Opt | Default | Validation Rules | Allowed Values | Editable Roles | Sensitive Class | Error Message | Business Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Academic Year & Branch | `academicYearId`, `branchId` | Context Read-only | System | Active context | Open academic year & active branch | Context IDs | `SCH-001`..`006` | Scope | "Switch to an open academic year to edit mappings." | Closed years read-only (`BR-002`). |
| Class | `classId` | Select | Required | Selected class | Active class in context | Branch/year classes | `SCH-001`..`006` | Scope | "Select a valid class." | — |
| Subject | `subjectId` | Searchable Select | Required | `null` | Active subject available to branch; not already mapped to `classId` | Active subjects | `SCH-001`..`006` | Academic | "Subject is already mapped to this class." | Prevents duplicate mapping. |
| Requirement Type | `requirementType` | Select | Required | `MANDATORY` | Valid enum | `MANDATORY`, `ELECTIVE`, `OPTIONAL` | `SCH-001`..`006` | Academic | "Select requirement type." | Electives allow per-student choice (`MOD-08`). |
| Weekly Periods Target | `weeklyPeriods` | Number | Optional | `5` | Integer `1`..`30` | `1`..`30` | `SCH-001`..`006` | Timetable Hint | "Weekly periods must be between 1 and 30." | Guides Timetable (`MOD-06`) balance check. |
| Include in Report Card | `includeInReportCard` | Switch | Required | `true` | Boolean | `true` / `false` | `SCH-001`..`005` | Exam/Grade | — | Supports non-graded activity periods. |
| Section Teacher Allocations | `sectionTeachers[]` | Repeater (`sectionId` -> `staffId`) | Optional | `[]` | Active branch teaching staff | Branch teachers | `SCH-001`..`005` | Access Scope | "Teacher must belong to this branch." | Grants `SUBJECT_TEACHER` contextual scope. |

---

## 7. Cross-Module Dependencies & Implementation Order

- **Dependencies**:
  - **Upstream**: `MOD-01` (Departments), `MOD-02` (Branches), `MOD-03` (Academic Years), `MOD-04` (Classes/Sections), `MOD-10` (Teachers for teacher-subject allocation).
  - **Downstream**: `MOD-06` Timetable (slots allocate mapped subjects + teachers), `MOD-12` Curriculum, `MOD-13` Homework, `MOD-14` Examinations (marks entry gated by teacher-subject allocation), `MOD-15` Report Cards (subject display order & co-scholastic grouping), `MOD-39`/`41` Portals.
- **Recommended Order**: **5th module** (catalog & class-mapping right after `MOD-04`; teacher allocations finalized with `MOD-10`).

---

## 8. Edge Cases, Acceptance Criteria & MVP Classification

- **Edge Cases**: Archiving a subject still scheduled in an active published timetable (blocked until slot removed/replaced); assigning elective pool where student selects 0 when `minSelect = 1`; teacher transferred to another branch automatically invalidating old branch subject allocations.
- **Acceptance Test Scenarios**:
  - `TC-MOD05-001` *(Positive)*: Academic Coordinator maps `PHY-11` (`PRACTICAL` + `CORE`) to `Class XI Science` and assigns Branch 1 Physics Teacher -> teacher immediately gains scoped access in `MOD-13`/`MOD-14`.
  - `TC-MOD05-002` *(Negative)*: Admin attempts to delete `MATH-10` referenced in `2025-2026` published report cards -> blocked `409` with prompt to Archive instead.
  - `TC-MOD05-003` *(Negative)*: Admin attempts to map duplicate `ENG-06` twice to `Class VI` in same year -> rejected `409 Duplicate Class Subject Mapping`.
- **MVP Classification**: **Must Have (MVP 1.0)** for Subject Master, Class-Subject Mapping, Teacher Allocations, and Archive Protection; **Should Have (Release 1.1)** for Subject Groups & Elective Pools.
