# Module Specification: MOD-04 — Classes and Sections

**Module Identifier**: `MOD-04`  
**Module Name**: Classes and Sections  
**SRS Traceability**: `FR-CLS-001`, `FR-ONB-008`, `FR-STU-001`, `BR-003`, `NFR-DB-001`  
**RBAC Traceability**: `SCH-001`..`SCH-005` (Manage), `SCH-006`..`SCH-015` (View/Scoped), All School Staff (`classes.view`)  
**Phase**: Phase 1.5.1 — School Administration and Academic Foundation  
**Last Updated**: 2026-12-03

---

## 1. Module Purpose & Business Objectives

- **Purpose**: Defines grade/class hierarchies (configurable across CBSE, ICSE, State Boards, Pre-Primary, IB/IGCSE, or custom levels), sections/divisions (`A`, `B`, `C`), student capacities, classroom allocations, class & assistant teacher mappings, promotion target mappings, and class/section student rosters.
- **Business Objectives**:
  1. Support board-agnostic configurable class structures (e.g., Nursery–Class XII, Grade 1–12, Stream sections like `XI-Science-A`) per branch and academic year.
  2. Prevent duplicate `(schoolId, branchId, academicYearId, className/code)` and `(classId, sectionName)` combinations.
  3. Provide clean seat-capacity visibility for Admissions (`MOD-07`) and student promotion pipelines (`MOD-08`).

---

## 2. Functional & Non-Functional Requirements

### 2.1 Functional Requirements (`MOD04-FR-*`)

| Req ID | Requirement Name | Description & Expected Behaviour | SRS / RBAC Ref | Priority |
| :--- | :--- | :--- | :--- | :--- |
| **MOD04-FR-001** | **Class Listing & Board Templates** | Lists classes for the active `(branchId, academicYearId)` ordered by `displayOrder`, showing section count, total capacity, enrolled students, and next promotion class. Supports one-click board templates. | `FR-CLS-001`, `FR-ONB-008` | Must Have |
| **MOD04-FR-002** | **Create & Edit Class** | Configures `classCode`, `className`, `gradeLevel` (numeric/stage band), `displayOrder`, `stream` (optional for Senior Secondary), `nextPromotionClassId`, and `status`. | `FR-CLS-001` | Must Have |
| **MOD04-FR-003** | **Section Listing, Create & Edit** | Manages sections under a class (`sectionName`, `studentCapacity`, `classroomRef`, `classTeacherStaffId`, `assistantTeacherStaffId`, `status`) with strict uniqueness within `(classId)`. | `FR-CLS-001`, `FR-STF-001` | Must Have |
| **MOD04-FR-004** | **Class Teacher & Assistant Teacher Assignment** | Assigns primary Class Teacher (`SCH-008`) and optional Assistant/Co-Class Teacher from active branch staff; updates teacher's contextual class scope automatically. | `FR-STF-001`, `Section 7.1` (`RBAC`) | Must Have |
| **MOD04-FR-005** | **Classroom Allocation** | Links section to physical classroom/room code (shared master with Timetable `MOD-06`) and checks room seat capacity warning. | `FR-CLS-001`, `FR-TT-001` | Should Have |
| **MOD04-FR-006** | **Class-wise & Section-wise Student Roster** | Displays enrolled students in a class or section (with seat occupancy meter, roll numbers, and quick navigation to Student 360 once `MOD-08` exists), strictly filtered by user scope. | `FR-STU-001` | Must Have |
| **MOD04-FR-007** | **Class Promotion Mapping** | Maps each Class in Year `N` to its target Next Class in Year `N` / `N+1` (or `GRADUATION_TERMINAL` for Class XII/X terminal grades) to power `BR-003` bulk promotion. | `BR-003` | Must Have |
| **MOD04-FR-008** | **Safe Archive & Deletion Protection** | Blocks deleting or archiving any class/section that currently has active enrolled students, active timetable slots, or historical attendance/marks; offers `Archive` only when safely empty or at year close. | `BR-015`, `FR-CLS-001` | Must Have |

### 2.2 Non-Functional Requirements (`MOD04-NFR-*`)

| Req ID | Requirement | Target / Constraint | SRS Ref |
| :--- | :--- | :--- | :--- |
| **MOD04-NFR-001** | Composite Uniqueness | Uniqueness enforced per `(schoolId, branchId, academicYearId, classCode/className)` and `(classId, sectionName)` regardless of casing/whitespace (`"Grade 1 "` == `"grade 1"`). | `NFR-DB-001` |
| **MOD04-NFR-002** | Contextual Teacher Scope Sync | Changing `classTeacherStaffId` invalidates affected teacher's RBAC scope cache immediately (`permVersion` / scope cache). | `FR-MT-012` |

---

## 3. Authorized Roles & Permission Identifiers

- `classes.view` — **All School Staff Roles** (teachers see assigned classes or basic roster lookups per `Section 7.1`)
- `classes.manage` — `SCH-001`, `SCH-002`, `SCH-003` (assigned branch), `SCH-004`, `SCH-005`
- `students.view` / `students.list` — Required to view Class/Section Student Roster (`SCH-001`..`008`, scoped)
- `reports.view`, `reports.export` — `SCH-001`..`005` for Class & Section strength/capacity reports.

---

## 4. Sidebar Menu Structure & Proposed Routes

```text
Classes & Sections (under Academics)
├── Classes & Sections List   -> /app/classes
├── Create / Manage Class     -> /app/classes/new (or modal)
├── Class Detail & Sections   -> /app/classes/[classId]
├── Section Roster            -> /app/classes/[classId]/sections/[sectionId]
└── Promotion Mapping         -> /app/classes/promotion-map
```

---

## 5. Page-Level Specifications (`MOD-04` — 4 Primary Views)

### Page 1: Classes & Sections Directory
- **URL Route**: `/app/classes` | **Purpose**: View all classes and expandable/nested sections for the active branch & academic year, with capacity utilization and teacher assignments.
- **Authorized Roles & Permissions**: `classes.view` (`All Staff`, scoped); Manage actions (`classes.manage`).
- **Breadcrumbs**: `Dashboard / Academics / Classes & Sections`
- **Primary / Secondary Actions**: Primary: `+ Add Class` (`classes.manage`); Secondary: `Apply Board Template`, `Promotion Mapping` (`/app/classes/promotion-map`), `Export Strength Report` (`reports.export`).
- **Statistics Cards (4)**: `Total Classes` | `Total Sections` | `Total Enrolled / Capacity` | `Sections Missing Class Teacher`.
- **Search & Filters**: Search class/section/teacher; filter by `Stage/Wing` (`Pre-Primary`, `Primary`, `Middle`, `Secondary`, `Senior Secondary`), `Status` (`ACTIVE`, `ARCHIVED`).
- **Data Table Columns**: `Order`, `Class Code`, `Class Name`, `Stage / Board`, `Sections`, `Enrolled / Capacity`, `Next Promotion Class`, `Status`, `Actions` (`View Sections`, `Add Section`, `Edit`, `Archive`).
- **Forms & Modals**: `Class Form Modal` (`Form 4.1`), `Section Form Modal` (`Form 4.2`), `Board Template Importer Modal`, `Archive Confirmation Dialog`.
- **States**: Skeleton rows; soft-pastel empty state with `Apply Board Preset` CTA on brand-new branches; `403` read-only locks on closed academic years.
- **Mobile Layout**: Expandable class accordion cards listing section chips (`Sec A · 32/40 · Ms. Rao`).
- **Acceptance Criteria**: Duplicate `(branchId, academicYearId, className)` rejected; closed year disables `+ Add Class` & edit buttons.

### Page 2: Class Detail & Section Management
- **URL Route**: `/app/classes/[classId]` | **Purpose**: Manage all sections inside a class, assign Class/Assistant teachers, allocate rooms, and view class-wise student roster & mapped subjects.
- **Authorized Roles & Permissions**: `classes.view`; edits require `classes.manage`.
- **Breadcrumbs**: `Dashboard / Academics / Classes & Sections / [Class Name]`
- **Tabs**: `Sections`, `Class-wise Student Roster`, `Mapped Subjects (MOD-05)`, `Strength Report`.
- **Section Table Columns**: `Section Name`, `Class Teacher`, `Assistant Teacher`, `Classroom`, `Enrolled / Capacity`, `Status`, `Actions` (`View Roster`, `Edit Section`, `Archive`).
- **Acceptance Criteria**: Archiving section with `enrolledCount > 0` blocked with clear error `"Transfer or withdraw all active students before archiving section"`.

### Page 3: Section Student Roster & Analytics
- **URL Route**: `/app/classes/[classId]/sections/[sectionId]` | **Purpose**: Section-wise student list (`Roll No`, `Admission No`, `Student Name`, `Gender`, `Status`) and quick seat/attendance summary.
- **Authorized Roles & Permissions**: `classes.view` + (`students.view` or `students.list`), strictly scoped (`CLASS_TEACHER` sees own assigned section only).
- **Breadcrumbs**: `Dashboard / Academics / Classes / [Class Name] / Section [Section Name]`
- **Primary / Secondary Actions**: `Print Roster` (`FR-APP-018`), `Export Section List` (restricted by `students.export`).
- **Acceptance Criteria**: Grade 4A Class Teacher navigating to Grade 4B Section URL receives `403 Forbidden`.

### Page 4: Class Promotion Mapping
- **URL Route**: `/app/classes/promotion-map` | **Purpose**: Visual ordered table mapping every current class to its target next-grade class (or `Graduate / Terminal`).
- **Authorized Roles & Permissions**: `SCH-001`..`SCH-005` (`classes.manage`).
- **Breadcrumbs**: `Dashboard / Academics / Classes & Sections / Promotion Mapping`
- **Acceptance Criteria**: Prevents circular mapping (`Class 5 -> Class 5` or `Class 5 -> Class 4` blocked unless explicit repeat flag).

---

## 6. Form-Level Specifications (`MOD-04` — 2 Forms)

### Form 4.1: Class Form (`CLS_CLASS_FORM`)

| Field Name | Internal Field ID | Input Type | Req/Opt | Default | Validation Rules | Allowed Values | Editable Roles | Sensitive Class | Error Message | Business Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Class Code | `classCode` | Text | Required | `""` | Uppercase alphanumeric/dash 1–16 chars; unique per `(branchId, academicYearId)` | `[A-Z0-9-]+` | `SCH-001`..`005` | Internal | "Class code must be unique in this branch and year." | Used in timetable & report card codes. |
| Class Name | `className` | Text | Required | `""` | 1–60 chars; case-insensitive unique per `(branchId, academicYearId)` | Text (`Nursery`, `Class I`, `Grade 10`, `XI - Science`) | `SCH-001`..`005` | Internal | "This class name already exists in this branch and year." | Configurable per board. |
| Grade Level / Stage | `gradeLevel`, `academicStage` | Number + Select | Required | `1` / `PRIMARY` | Integer `-3` (Pre-Nursery) to `12` (or custom) | `PRE_PRIMARY`, `PRIMARY`, `MIDDLE`, `SECONDARY`, `SENIOR_SECONDARY` | `SCH-001`..`005` | Internal | "Select valid grade level and stage." | Helps sorting & board reporting. |
| Display Order | `displayOrder` | Number | Required | Next order | Positive integer >= 1 | Integer | `SCH-001`..`005` | Config | "Display order must be a positive number." | Orders dropdowns & reports. |
| Next Promotion Class | `nextPromotionClassId` | Select | Optional | `null` | Different class with higher order OR `TERMINAL_GRADUATION` | Active classes / `GRADUATE` | `SCH-001`..`005` | Academic Rule | "Invalid promotion target class." | Consumed by `BR-003`. |
| Status | `status` | Select | Required | `ACTIVE` | Valid enum | `ACTIVE`, `ARCHIVED` | `SCH-001`..`005` | Internal | "Cannot archive class with active students." | Checks active student count = 0. |

### Form 4.2: Section Form (`CLS_SECTION_FORM`)

| Field Name | Internal Field ID | Input Type | Req/Opt | Default | Validation Rules | Allowed Values | Editable Roles | Sensitive Class | Error Message | Business Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Parent Class | `classId` | Read-only/Select | Required | Current class | Active class in current `(branchId, academicYearId)` | School classes | `SCH-001`..`005` | Scope | "Select a valid class." | Immutable after students enrolled. |
| Section Name | `sectionName` | Text | Required | `A` | 1–20 chars; case-insensitive unique within `classId` | `A`, `B`, `Rose`, `Science-A` | `SCH-001`..`005` | Internal | "Section name already exists in this class." | Prevents duplicate `Grade 5 - A`. |
| Student Capacity | `studentCapacity` | Number | Required | `40` | Integer `1`..`500`; if students enrolled, `>= currentEnrolledCount` (or warn) | Positive integer | `SCH-001`..`005` | Operational | "Capacity cannot be less than currently enrolled students." | Used by Admissions (`MOD-07`). |
| Classroom Allocation | `classroomId` | Select | Optional | `null` | Valid active room in same `branchId` | Branch classrooms | `SCH-001`..`005` | Facility | "Selected classroom belongs to a different branch." | Shared with Timetable (`MOD-06`). |
| Class Teacher | `classTeacherStaffId` | Searchable Select | Optional | `null` | Active teaching staff assigned to `branchId` | Branch teachers | `SCH-001`..`005` | Access/Academic | "Teacher must be active in this branch." | Grants `SCH-008` scope for this section. |
| Assistant Teacher | `assistantTeacherStaffId` | Searchable Select | Optional | `null` | Active branch staff; `!= classTeacherStaffId` | Branch teachers | `SCH-001`..`005` | Academic | "Assistant teacher cannot be the same as Class Teacher." | Co-teacher backup. |
| Status | `status` | Select | Required | `ACTIVE` | Valid enum | `ACTIVE`, `ARCHIVED` | `SCH-001`..`005` | Internal | "Transfer active students before archiving section." | Pre-checks active enrollments. |

---

## 7. Cross-Module Dependencies & Implementation Order

- **Cross-Module Dependencies**:
  - **Upstream**: `MOD-02` Multi-Branch, `MOD-03` Academic Years, `MOD-10` Teachers/Staff (nullable initially for Class Teacher).
  - **Downstream**: `MOD-05` Subjects (class-subject mappings), `MOD-06` Timetable (class/section/room slots), `MOD-07` Admissions (seat availability), `MOD-08` Students (enrollments & roll numbers), `MOD-11` Attendance, `MOD-13` Homework, `MOD-14`/`15` Exams & Report Cards, `MOD-17` Fees (class-based fee structures), `MOD-31` Reports, `MOD-39`/`41` Portals.
- **Recommended Order**: **4th module** (immediately after `MOD-03`), with teacher FK binding finalized alongside `MOD-10`.

---

## 8. Edge Cases, Acceptance Criteria & MVP Classification

- **Edge Cases**: Case-insensitive duplicate `"Class 1"` vs `"class 1"` or section `"A"` vs `"a"`; shrinking section capacity below currently enrolled students; assigning a teacher from Branch B to a section in Branch A (blocked); deleting a class mapped to an open fee structure.
- **Acceptance Test Scenarios**:
  - `TC-MOD04-001` *(Positive)*: Branch Admin creates `Grade 6` with sections `A` and `B` and assigns teachers in Branch 1 -> succeeds `201`.
  - `TC-MOD04-002` *(Negative)*: Admin attempts to create duplicate section `a` under `Grade 6` in same branch/year -> rejected `409 Duplicate Section`.
  - `TC-MOD04-003` *(Negative)*: Admin attempts to assign Branch 2 teacher to Branch 1 section -> rejected `400 Cross-Branch Staff Mismatch`.
  - `TC-MOD04-004` *(Negative)*: Admin attempts to archive section containing 25 enrolled students -> rejected `409 Active Students Present`.
- **MVP Classification**: **Must Have (MVP 1.0)** (complete module).
