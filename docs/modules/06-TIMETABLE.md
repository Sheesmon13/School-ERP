# Module Specification: MOD-06 — Timetable

**Module Identifier**: `MOD-06`  
**Module Name**: Timetable  
**SRS Traceability**: `FR-TT-001`, `FR-DASH-005`/`006`/`013`/`014`, `NFR-ACC-001`, `NFR-UI-001`..`012`  
**RBAC Traceability**: `SCH-001`..`SCH-006` (Manage/Publish), `SCH-008`..`010` (View own/substitutions), `SCH-039`..`041` (View published)  
**Phase**: Phase 1.5.1 — School Administration and Academic Foundation  
**Last Updated**: 2026-12-03

---

## 1. Module Purpose & Business Objectives

- **Purpose**: Manages school/branch period structures (instructional periods, short breaks, lunch breaks, school assembly), weekly class-section timetables, teacher/classroom schedules, multi-rule conflict detection, draft-review-publish governance, daily substitute teacher allocations, temporary schedule overrides, printing/PDF exports, and portal views.
- **Business Objectives**:
  1. Eliminate scheduling collisions (double-booked teachers, rooms, or classes) via real-time server + UI conflict detection.
  2. Support accessible timetable authoring (conceptual drag-and-drop paired with full keyboard-accessible slot assignment).
  3. Deliver accurate daily/weekly schedules to Teachers, Students, and Parents only after formal publication.
  4. **Scope Clarification**: Automated AI/algorithmic timetable generation is classified strictly as a **Future Release enhancement** (`Release 2.0+`).

---

## 2. Functional & Non-Functional Requirements

### 2.1 Functional Requirements (`MOD06-FR-*`)

| Req ID | Requirement Name | Description & Expected Behaviour | SRS / RBAC Ref | Priority |
| :--- | :--- | :--- | :--- | :--- |
| **MOD06-FR-001** | **Timetable Dashboard & Multi-View Switcher** | Displays timetable completion KPIs (published sections, unscheduled periods, today's substitutions, detected conflicts) and views for **Class**, **Section**, **Teacher**, and **Room** timetables in Daily & Weekly modes. | `FR-TT-001` | Should Have (MVP if prioritized) |
| **MOD06-FR-002** | **Period, Break, Lunch & Assembly Templates** | Configures named bell-schedule templates per branch/stage (e.g., Assembly 08:00–08:15, Period 1–4, Short Break, Lunch Break, Period 5–8) strictly bounded within `MOD-01`/`MOD-02` working hours and non-overlapping times. | `FR-TT-001`, `MOD-01` | Must Have (for Timetable) |
| **MOD06-FR-003** | **Timetable Creation, Editing & Duplication** | Builds weekly grid slots assigning `subjectId`, `teacherStaffId`, and optional `classroomId` per `(dayOfWeek, periodSlotId)` in `DRAFT` status; supports duplicating timetable from another section or previous academic year (`MOD-03`) into `DRAFT`. | `FR-TT-001` | Should Have |
| **MOD06-FR-004** | **Conceptual Drag-and-Drop & Keyboard Alternative** | Allows dragging subject/teacher cards onto grid cells on desktop AND provides full keyboard/modal slot-picker (`Enter`/`Space` to open cell editor, arrow navigation, `Move Slot` dropdown) for WCAG 2.1 AA compliance (`NFR-UI-011`). | `NFR-ACC-001`, `NFR-UI-011` | Should Have |
| **MOD06-FR-005** | **8-Rule Real-Time Conflict Detection Engine** | Evaluates and flags/blocks all 8 conflict types (`Section 2.3`) before saving/publishing any slot or substitution. | `FR-TT-001` | Must Have (for Timetable) |
| **MOD06-FR-006** | **Draft, Approval & Publication Workflow** | Follows `DRAFT -> SUBMITTED (optional) -> APPROVED -> PUBLISHED` lifecycle. Drafts are invisible to Teachers/Students/Parents; publishing snapshots effective timetable cleanly. | `FR-TT-001`, `FR-DASH-005` | Should Have |
| **MOD06-FR-007** | **Substitute Teacher Allocation & Temporary Changes** | Assigns a temporary `SUBSTITUTE_TEACHER` (`SCH-010`) or covering regular teacher for a specific `(date, period, section)` when the primary teacher is on leave/absent, plus temporary room swaps—without mutating the master weekly template. | `FR-TT-001`, `SCH-010` | Should Have |
| **MOD06-FR-008** | **Timetable Printing & PDF Export** | Generates clean light-ink A4 landscape/portrait printable views and tenant-branded PDFs for Section, Teacher, and Room timetables. | `FR-APP-017`/`018`, `FR-INT-008` | Should Have |
| **MOD06-FR-009** | **Teacher, Student & Parent Portal Views** | Exposes strictly `PUBLISHED` schedules (plus active today's substitutions for teachers/students): Teachers see own teaching schedule; Students see own class-section schedule; Parents see linked children's schedules. | `FR-DASH-006`/`013`/`014` | Should Have |
| **MOD06-FR-010** | **Automatic Timetable Generation (Future)** | Algorithmic constraint solver auto-populating weekly slots from teacher availability & subject targets. **Explicitly Future Release (`Release 2.0+`)**. | `Section 10` constraint | Future Release |

### 2.2 Non-Functional Requirements (`MOD06-NFR-*`)

| Req ID | Requirement | Target / Constraint | SRS Ref |
| :--- | :--- | :--- | :--- |
| **MOD06-NFR-001** | Atomic Conflict Validation | Server re-runs all 8 conflict checks inside save/publish/substitution transactions—never trusting client-side grid validation alone. | `NFR-DB-001`, `NFR-SEC-008` |
| **MOD06-NFR-002** | Accessibility & Reduced Motion | Grid supports arrow-key navigation, screen-reader cell announcements (`"Monday Period 2: Mathematics, Mr. Verma, Room 104"`), and `prefers-reduced-motion` disables drag animations. | `NFR-ACC-001`, `NFR-UI-012` |

### 2.3 Conflict Detection Matrix (All 8 Mandatory Checks)

| Conflict Type | Detection Rule | Enforcement |
| :--- | :--- | :--- |
| 1. **Teacher Double-Booking** | Same `teacherStaffId` assigned to >=2 active slots on overlapping `(dayOfWeek, startTime..endTime)` in same branch/year (or across branches if cross-branch teacher). | **Hard Block** on publish/save (with clear conflicting section name). |
| 2. **Classroom Double-Booking** | Same `classroomId` assigned to >=2 sections on overlapping `(dayOfWeek, timeRange)`. | **Hard Block** (unless room flagged `SHARED_AUDITORIUM`). |
| 3. **Class / Section Double-Booking** | Same `(classId, sectionId)` assigned >=2 simultaneous lessons at overlapping times (except intentional elective/split-batch mode). | **Hard Block** unless slot flagged `ELECTIVE_PARALLEL_SPLIT`. |
| 4. **Teacher Unavailability** | Assigned teacher has approved HR leave (`MOD-20`), working-day off, or blocked availability window on that date/day. | **Warning** on master template; **Hard Flag** in Daily Substitutions queue. |
| 5. **Invalid Working Hours** | Period `startTime < school/branch.dayStartTime` or `endTime > school/branch.dayEndTime`, or scheduled on non-working day (`MOD-01`). | **Hard Block** on period template & slot save. |
| 6. **Overlapping Periods** | Two period/break/assembly rows inside the same Period Template have overlapping time intervals (`A.start < B.end && B.start < A.end`). | **Hard Block** on Period Template save. |
| 7. **Unassigned Subjects** | Class-mapped mandatory subjects (`MOD-05`) have `0` scheduled slots or fewer than `weeklyPeriods` target. | **Pre-Publish Warning** (admin may confirm or complete missing slots). |
| 8. **Branch Restrictions** | Teacher, Section, or Classroom belongs to a different `branchId` than the Timetable's branch. | **Hard Block** (`400 Cross-Branch Assignment Prohibited`). |

---

## 3. Authorized Roles & Permission Identifiers

- `timetable.view` — `SCH-001`..`010` (Teachers view own + published; `SCH-010` views covered slots only), `SCH-039`..`041` (published own/child schedule only)
- `timetable.manage` — `SCH-001`..`006` (Create/Edit/Duplicate drafts, Period templates, Daily substitutions)
- `timetable.publish` — `SCH-001`..`005` (Approve & Publish timetable; separates Academic Coordinator draft prep from Principal/VP publication if configured)
- `reports.export` / `FR-APP-018` — Print & PDF export for authorized staff (`SCH-001`..`006`, `SCH-008`..`009` own, `SCH-039`..`041` own PDF).

---

## 4. Sidebar Menu Structure & Proposed Routes

```text
Timetable (under Academics)
├── Timetable Overview       -> /app/timetable
├── Period & Bell Templates  -> /app/timetable/templates
├── Section Timetable Editor -> /app/timetable/sections/[sectionId]
├── Teacher & Room Views     -> /app/timetable/schedule-views
├── Daily Substitutions      -> /app/timetable/substitutions
└── My Timetable (Portal)    -> /app/timetable/my (or /parent/timetable, /student/timetable)
```

---

## 5. Page-Level Specifications (`MOD-06` — 5 Pages)

### Page 1: Timetable Dashboard & Section Directory
- **URL Route**: `/app/timetable` | **Purpose**: Central hub showing section timetable statuses (`NOT_STARTED`, `DRAFT`, `APPROVED`, `PUBLISHED`), active conflicts count, today's uncovered absent-teacher slots, and quick links.
- **Authorized Roles & Permissions**: `SCH-001`..`006` (`timetable.view` / `timetable.manage`).
- **Breadcrumbs**: `Dashboard / Academics / Timetable`
- **Primary / Secondary Actions**: Primary: `Create / Edit Timetable` (`timetable.manage`); Secondary: `Bell Templates`, `Daily Substitutions`, `Teacher/Room Views`.
- **Statistics Cards (4)**: `Published Section Timetables` | `Drafts Pending Publish` | `Unresolved Conflicts` | `Today's Pending Substitutions`.
- **Search & Filters**: Search class/section; filter by `Academic Stage`, `Timetable Status` (`DRAFT`, `PUBLISHED`, `NOT_CONFIGURED`).
- **Data Table Columns**: `Class & Section`, `Bell Template`, `Scheduled / Target Periods`, `Conflicts`, `Status Pill`, `Published At`, `Actions` (`Open Editor`, `Duplicate From...`, `Publish`, `Print/PDF`).
- **Acceptance Criteria**: Publishing blocked if hard conflicts (`Teacher`/`Room`/`Section` double-booking) > 0.

### Page 2: Period & Bell Templates
- **URL Route**: `/app/timetable/templates` | **Purpose**: Define reusable daily bell schedules including Instructional Periods, Short Breaks, Lunch Break, and School Assembly.
- **Authorized Roles & Permissions**: `SCH-001`..`006` (`timetable.manage`).
- **Breadcrumbs**: `Dashboard / Academics / Timetable / Period Templates`
- **Forms & Modals**: `Period Template Form` (`Form 6.1`) with live timeline validator checking `MOD-01` working hours & non-overlapping intervals.
- **Acceptance Criteria**: Overlapping periods (`09:00–09:45` and `09:30–10:15`) rejected inline and server-side.

### Page 3: Section Timetable Editor (Grid + Conflict Checker)
- **URL Route**: `/app/timetable/sections/[sectionId]` | **Purpose**: Interactive weekly/daily grid for a section supporting drag-and-drop subject cards AND full keyboard cell editing (`Enter` -> `Slot Editor Modal`), real-time conflict badges, duplication, approval, and publish.
- **Authorized Roles & Permissions**: `SCH-001`..`006` (`timetable.manage` to edit; `timetable.publish` to publish).
- **Breadcrumbs**: `Dashboard / Academics / Timetable / [Class - Section]`
- **Primary / Secondary Actions**: Primary: `Save Draft`, `Publish Timetable` (`timetable.publish`); Secondary: `Duplicate From Section/Year`, `Print / Export PDF`, `Switch Day/Week View`.
- **Modals**: `Slot Assignment Modal` (`Form 6.2`), `Duplicate Timetable Modal`, `Publish Confirmation Dialog` (lists any `Unassigned Subject` soft warnings).
- **Mobile Layout**: Day-by-day tabbed vertical timeline (`Mon`, `Tue`, ...) with touch-friendly `+ Assign Slot` cards (drag-and-drop replaced gracefully by modal picker on touch viewports).
- **Acceptance Criteria**: Dragging/assigning a teacher already booked in another section at `Tue Period 3` displays immediate red conflict badge with conflicting class name and blocks publish.

### Page 4: Teacher & Room Timetable Views
- **URL Route**: `/app/timetable/schedule-views` | **Purpose**: Consolidated Weekly/Daily lookup tabs for **Class**, **Teacher**, and **Classroom** schedules plus teacher weekly period-load bar chart (Recharts).
- **Authorized Roles & Permissions**: `SCH-001`..`006` (all branch teachers/rooms); `SCH-008`..`009` (own teacher schedule only).
- **Primary / Secondary Actions**: `Print Timetable`, `Export PDF`.
- **Acceptance Criteria**: Teacher `SCH-009` cannot inspect private HR leave reasons of other teachers on schedule view.

### Page 5: Daily Substitutions & Temporary Changes
- **URL Route**: `/app/timetable/substitutions` | **Purpose**: Manage date-specific teacher absences/substitutions and temporary room changes without modifying the master weekly timetable.
- **Authorized Roles & Permissions**: Manage: `SCH-001`..`006` (`timetable.manage`); View Own Substitutions: `SCH-008`..`010` (`timetable.view`).
- **Breadcrumbs**: `Dashboard / Academics / Timetable / Daily Substitutions`
- **Primary / Secondary Actions**: `+ Assign Substitute`, filter by `Date` (default Today), `Status` (`Uncovered`, `Covered`).
- **Forms & Modals**: `Substitution Allocation Modal` (`Form 6.3`) filtering eligible **free** branch teachers for that exact `(date, period)` (highlighting zero-conflict candidates).
- **Acceptance Criteria**: Assigning a substitute grants `SCH-010` time-boxed slot attendance access for that `(date, period, section)` only and triggers notification (`FR-NTF-001`).

---

## 6. Form-Level Specifications (`MOD-06` — 3 Major Forms)

### Form 6.1: Period & Bell Template Form (`TT_TEMPLATE_FORM`)

| Field Name | Internal Field ID | Input Type | Req/Opt | Default | Validation Rules | Allowed Values | Editable Roles | Sensitive Class | Error Message | Business Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Template Name | `templateName` | Text | Required | `""` | 3–80 chars; unique per `(branchId, academicYearId)` | Text (`Primary Bell`, `Senior Wing`) | `SCH-001`..`006` | Config | "Template name must be unique in this branch." | Assignable to classes/sections. |
| Applicable Days | `applicableDays` | Multi-toggle | Required | School working days | Subset of `MOD-01`/`MOD-02` working days | `MON`..`SUN` | `SCH-001`..`006` | Config | "Selected days must be configured school working days." | Enforces working-day rule. |
| Slot Type | `slotType` | Select | Required | `INSTRUCTIONAL` | Valid enum | `ASSEMBLY`, `INSTRUCTIONAL`, `SHORT_BREAK`, `LUNCH_BREAK` | `SCH-001`..`006` | Config | "Select valid slot type." | Only `INSTRUCTIONAL` accepts subjects/teachers. |
| Slot Label | `slotLabel` | Text | Required | `Period 1` | 2–40 chars | Text | `SCH-001`..`006` | Config | "Enter slot label." | Displayed as row/column header. |
| Start & End Time | `startTime`, `endTime` | Time Pickers | Required | Sequential | Inside branch working hours; `endTime > startTime`; zero overlap inside template | `HH:mm` | `SCH-001`..`006` | Config | "Period times overlap or fall outside school working hours." | Conflict rules #5 and #6. |

### Form 6.2: Timetable Slot Assignment Form (`TT_SLOT_FORM`)

| Field Name | Internal Field ID | Input Type | Req/Opt | Default | Validation Rules | Allowed Values | Editable Roles | Sensitive Class | Error Message | Business Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Day & Period Slot | `dayOfWeek`, `periodSlotId` | Read-only/Select | Required | Clicked cell | Must be `INSTRUCTIONAL` slot on working day | Template slots | `SCH-001`..`006` | Config | "Cannot assign subjects to Break/Lunch/Assembly slots." | Enforces slot type. |
| Subject | `subjectId` | Select | Required | `null` | Mapped to target class in `MOD-05` | Class subjects | `SCH-001`..`006` | Academic | "Select a subject mapped to this class." | Ensures curriculum integrity. |
| Teacher | `teacherStaffId` | Searchable Select | Required | Mapped subject teacher | Active staff in `branchId`; zero double-booking at `(day, time)` | Branch teachers | `SCH-001`..`006` | Access/Schedule | "Conflict: Teacher is already scheduled in [Section X] at this time." | Conflict rules #1 and #8. |
| Classroom | `classroomId` | Select | Optional | Section default room | Active room in `branchId`; zero double-booking | Branch rooms | `SCH-001`..`006` | Facility | "Conflict: Room is already occupied by [Section Y]." | Conflict rule #2. |
| Parallel Elective Split | `isParallelElectiveSlot` | Switch | Optional | `false` | Boolean | `true` / `false` | `SCH-001`..`006` | Academic | — | Allows parallel elective subjects in same section slot. |

### Form 6.3: Daily Substitution Form (`TT_SUBSTITUTION_FORM`)

| Field Name | Internal Field ID | Input Type | Req/Opt | Default | Validation Rules | Allowed Values | Editable Roles | Sensitive Class | Error Message | Business Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Substitution Date | `substitutionDate` | Date | Required | Today | Inside active academic year; not a holiday (`MOD-01`/`29`); `>= today` (unless retroactive admin log) | Valid working date | `SCH-001`..`006` | Schedule | "Cannot schedule substitution on a holiday." | Respects holiday rules. |
| Original Timetable Slot | `timetableSlotId` | Select | Required | Clicked slot | Published active slot for that `dayOfWeek` | Published slots | `SCH-001`..`006` | Schedule | "Select a published timetable slot." | Links absent teacher & section. |
| Substitute Teacher | `substituteStaffId` | Searchable Select | Required | `null` | Active branch teacher/substitute (`SCH-010`); free at that `(date, time)` & not on leave | Free branch teachers | `SCH-001`..`006` | Access/Schedule | "Selected teacher is busy or on leave during this period." | Grants temporary slot access (`MOD06-FR-007`). |
| Temporary Room Override | `overrideClassroomId` | Select | Optional | Slot room | Free branch room | Branch rooms | `SCH-001`..`006` | Facility | "Room occupied during this period." | Optional room swap. |
| Notes / Instructions | `notes` | Textarea | Optional | `""` | Max 300 chars | Text | `SCH-001`..`006` | Internal | "Notes max 300 chars." | Shown on teacher notification. |

---

## 7. Cross-Module Dependencies, Audit & Implementation Order

- **Cross-Module Dependencies**:
  - **Upstream**: `MOD-01` (working days/hours & holidays), `MOD-02` (branch scoping), `MOD-03` (academic year), `MOD-04` (classes/sections/rooms), `MOD-05` (subjects & teacher allocations), `MOD-10` (Teachers/Staff), `MOD-20` (HR teacher leaves for unavailability check).
  - **Downstream**: `MOD-11` Attendance (period-wise attendance & substitution slot permission), `MOD-30` Notifications (substitution alerts), `MOD-39`/`41` Parent & Student Portals (published timetable view), `MOD-31` Reports (teacher workload).
- **Audit & Notifications**: Every publish, unpublish, duplication, and substitution writes an audit entry (`BR-016`); publishing notifies affected teachers/students/parents asynchronously via BullMQ (`FR-NTF-001`); substitutions notify the substitute teacher immediately.
- **Recommended Implementation Order**: **6th module among Phase 1.5.1** (implemented after `MOD-01`..`05` AND `MOD-10` Teachers/Staff directory exist).

---

## 8. Edge Cases, Acceptance Criteria & MVP Classification

- **Edge Cases**: Changing `MOD-01` school working hours from `08:00–14:30` to `08:30–14:00` after a timetable is already published (triggers validation warning flagging affected slots); teacher on approved leave mid-week triggers automatic "Uncovered Slots" alert on Vice Principal dashboard; closed academic year timetable remains strictly read-only.
- **Acceptance Test Scenarios**:
  - `TC-MOD06-001` *(Positive)*: Vice Principal creates Bell Template, builds `Grade 8A` draft timetable using keyboard Slot Modal without conflicts, and Principal publishes -> Students & Parents of `8A` see schedule immediately.
  - `TC-MOD06-002` *(Negative)*: Coordinator attempts to assign Mr. Sharma to `Grade 7B` on `Mon Period 2` when he is already assigned to `Grade 8A` on `Mon Period 2` -> API rejects `409 Teacher Double-Booking`.
  - `TC-MOD06-003` *(Negative)*: Coordinator attempts to assign a Branch 2 room or Branch 2 teacher to a Branch 1 timetable -> rejected `400 Cross-Branch Restriction`.
  - `TC-MOD06-004` *(Negative)*: Parent accesses timetable API while `Grade 8A` timetable is still `DRAFT` -> unpublished draft slots remain hidden (`404`/`empty published schedule`).
  - `TC-MOD06-005` *(Positive)*: Vice Principal assigns `SCH-010` Substitute Teacher for `Tue Period 4` -> Substitute views only that slot's roster on Tuesday and loses access after date expires.
- **MVP Classification**:
  - **Should Have (Release 1.1 / MVP-Optional per SRS `FR-TT-001`)**: Manual Period Templates, Section/Teacher/Room Timetables, 8-Rule Conflict Detection, Draft/Publish, Daily Substitutions, Print/PDF, Portal Views.
  - **Future Release (`Release 2.0+`)**: Automatic constraint-based timetable generation (`MOD06-FR-010`).
