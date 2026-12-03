# Module Specification: MOD-08 — Students

**Module Identifier**: `MOD-08`  
**Module Name**: Students  
**SRS Traceability**: `FR-STU-001`, `FR-SUB-005`, `FR-DOC-001`, `BR-001`..`BR-005`, `BR-015`, `BR-017`, `NFR-SEC-017`..`023`  
**RBAC Traceability**: `SCH-001`..`SCH-010`, `SCH-013`, `SCH-015`..`019`, `SCH-025`..`031`, `SCH-034`, `SCH-039`..`041` (scoped per `docs/03-USER-ROLES-AND-PERMISSIONS.md`)  
**Phase**: Phase 1.5.2 — Admissions and Student Management  
**Last Updated**: 2026-12-03

---

## 1. Module Purpose & Business Objectives

- **Purpose**: Serves as the authoritative Student Information System (SIS) across the school tenant, managing the student directory, 20-section permission-gated Student 360° profile, academic/branch/section lifecycle transitions (create, edit, activate, suspend, promote, repeat, branch/section transfer, withdraw, TC request, graduate/alumni, archive, restore), bulk CSV/Excel import, and private student document vault.
- **Business Objectives**:
  1. Guarantee unique Admission Numbers within configured school/branch scope (`BR-001`) and zero duplicate enrollments during promotion/rollover (`BR-003`).
  2. Enforce strict section-level & field-level access restrictions across all 20 Student Profile tabs (`NFR-SEC-017`).
  3. Preserve all historical academic, attendance, and financial records intact across transfers, withdrawals, graduations, and archives (`BR-015`).

---

## 2. Functional & Non-Functional Requirements

### 2.1 Functional Requirements (`MOD08-FR-*`)

| Req ID | Requirement Name | Description & Expected Behaviour | SRS / RBAC Ref | Priority |
| :--- | :--- | :--- | :--- | :--- |
| **MOD08-FR-001** | **Student Dashboard & Analytics** | Displays 10 executive/operational KPIs & widgets: Total Students, Active Students, New Admissions, Inactive/Archived Students, Class-wise Distribution, Section-wise Distribution, Branch-wise Distribution (Recharts charts), Recent Admissions, Student Transfers, and Attendance Overview. | `FR-STU-001`, `FR-RPT-001` | Must Have |
| **MOD08-FR-002** | **Student Directory, Search & Bulk Operations** | Paginated, sortable directory searchable by Admission No, Roll No, Student Name, Parent Name, or Masked Phone; filtered by Branch, Academic Year, Class, Section, Status (`ACTIVE`, `INACTIVE`, `SUSPENDED`, `TRANSFERRED`, `WITHDRAWN`, `GRADUATED`, `ARCHIVED`). Supports dry-run CSV/Excel import (`BR-017`), audited exports, ID Card print trigger (`MOD-16`), and Archive/Restore. | `FR-STU-001`, `FR-APP-016`/`017` | Must Have |
| **MOD08-FR-003** | **20-Section Permission-Gated Student Profile** | Modular 360° Student Profile organizing 20 distinct sections (`Section 5.3`), where **each section enforces independent RBAC & field masking** so Teachers never see Fees, Accountants never see Medical/Confidential Marks, and Parents/Students see only authorized sections. | `FR-STU-001`, `Section 12` (`RBAC`) | Must Have |
| **MOD08-FR-004** | **Student Lifecycle & Transitions** | Supports Create (within `maxStudents` subscription cap), Edit, Activate, Suspend Portal Access, Class Allocation, Section Transfer, Branch Transfer (`APPR-002`), Academic Year Promotion & Repeat (`APPR-004`, `BR-003`), Withdrawal & TC Request (`APPR-003`, `BR-004`), Graduation & Alumni Transition (`BR-005`), Soft Archive, and Authorized Restoration. | `BR-002`..`005`, `BR-015` | Must Have |
| **MOD08-FR-005** | **Duplicate Prevention on Promotion & Rollover** | Enforces composite uniqueness `(studentId, academicYearId)` on active academic enrollments so bulk/individual promotion can never enroll the same student twice in the target academic year. | `BR-003`, `NFR-DB-001` | Must Have |
| **MOD08-FR-006** | **Private Student Document Vault** | Manages document categories (Birth Cert, TC, Previous Marksheet, Medical Cert, Passport/Optional ID, Consent Forms), upload validation, verification status, replacement, expiry alerts, short-lived signed URL downloads (never public URLs), retention tracking, and authorized archival/deletion. | `FR-DOC-001`, `FR-MT-011`, `NFR-SEC-013` | Must Have |

### 2.2 Non-Functional Requirements (`MOD08-NFR-*`)

| Req ID | Requirement | Target / Constraint | SRS Ref |
| :--- | :--- | :--- | :--- |
| **MOD08-NFR-001** | Tenant & Scope Enforcement | Every student query enforces `schoolId`, `branchId`, `academicYearId`, plus Class/Section/Parent/Self ownership rules server-side. | `NFR-SEC-001`, `NFR-SEC-014` |
| **MOD08-NFR-002** | Private Media & Zero Real PII | Student photos and documents served strictly via authorized signed/proxy routes (`tenants/{schoolId}/students/{studentId}/...`); dev/test fixtures use strictly synthetic data (`AGENTS.md` Rule 9). | `FR-MT-011`, `NFR-SEC-017` |

---

## 3. Authorized Roles & Permission Identifiers

- `students.view` — `SCH-001`..`008` (class-scoped for `008`), `SCH-013`, `SCH-015`..`018` (billing view)
- `students.list` — `SCH-009`, `SCH-010`, `SCH-025`..`031`, `SCH-034` (minimal roster lookup only—profile tabs restricted)
- `students.view_sensitive` — `SCH-001`..`004` (full medical & masked ID), `SCH-030` (boarder medical allergy flags)
- `students.create`, `students.update` — `SCH-001`..`003` (`SCH-013` create via enrollment conversion)
- `students.promote`, `students.transfer.request`, `students.transfer.approve`, `students.archive` — per `APPR-002`..`004` (`SCH-001`..`004` approval; `SCH-008` request only)
- `students.import`, `students.export` — `SCH-001`..`004` (logged in audit trail)
- `portal.child.view` (`SCH-039`, `SCH-040`), `portal.self.view` (`SCH-041`).

---

## 4. Sidebar Menu Structure & Proposed Routes

```text
Students (Sidebar Group)
├── Students Dashboard     -> /app/students
├── Student Directory      -> /app/students/list
├── Add Student            -> /app/students/new
├── Bulk Import            -> /app/students/import
├── Student Profile (360)  -> /app/students/[studentId]
├── Promotions & Rollover  -> /app/students/promotions
├── Transfers & Withdrawals-> /app/students/transfers
└── Alumni / Archived      -> /app/students/archived
```

---

## 5. Page-Level Specifications & 20-Section Profile Security Matrix

### Page 1: Students Dashboard
- **URL Route**: `/app/students` | **Purpose**: Student population overview across branches, classes, sections, recent admissions, transfers, and attendance snapshot.
- **Authorized Roles & Permissions**: `SCH-001`..`005`, `SCH-008` (class-scoped), `SCH-015` (`students.view`).
- **Statistics Cards & Charts**: `Total Students`, `Active`, `New Admissions (This Year)`, `Inactive / Graduated`; Recharts `Class-wise`, `Section-wise`, `Branch-wise` distribution charts; `Recent Admissions`, `Pending Transfers`, `Today Attendance %` summary cards.
- **Mobile Layout**: 2x2 KPI grid, swipeable Recharts tabs (`By Class` / `By Branch`), compact recent list.

### Page 2: Student Directory
- **URL Route**: `/app/students/list` | **Purpose**: Master searchable, filterable student table with import/export, ID card actions, and archive/restore controls.
- **Authorized Roles & Permissions**: `students.view` or `students.list` (scoped by branch/class); actions gated individually (`create`, `import`, `export`, `archive`).
- **Search & Filters**: Search `Admission No`, `Roll No`, `Name`, `Parent Mobile`; filter by `Branch`, `Academic Year`, `Class`, `Section`, `Status`, `Gender`, `Transport/Hostel Flag`.
- **Table Columns**: `Photo`, `Admission No`, `Roll No`, `Student Name`, `Class & Section`, `Primary Guardian`, `Masked Mobile`, `Status Pill`, `Actions` (`View Profile`, `Edit`, `Transfer`, `ID Card`, `Archive`/`Restore`).
- **Bulk Actions**: `Assign Roll Numbers`, `Print ID Cards` (`MOD-16`), `Export Selected` (`students.export`), `Bulk Archive` (requires typed confirmation).
- **Acceptance Criteria**: Searching `"987654"` returns only students in active `schoolId`/`branchId` matching authorized scope; `SCH-009` sees minimal roster without export button.

### Page 3: Student 360° Profile & 20 Independent Profile Sections
- **URL Route**: `/app/students/[studentId]` | **Purpose**: Tabbed student profile enforcing independent section-level permissions and sensitive field masking.

#### Independent Permission & Masking Rules Across All 20 Profile Sections

| # | Profile Section | Required Permission(s) | Authorized Roles (Within Scope) | Sensitive Field Masking & Restrictions |
| :-: | :--- | :--- | :--- | :--- |
| **1** | Personal Information | `students.view` / `portal.*` | `001`..`008`, `013`, `016`..`018` (basic), `039`..`041` | Gov ID/Aadhaar masked (`XXXX-XXXX-1234`), visible only with `students.view_sensitive`. |
| **2** | Student Photograph | `students.view` / `students.list` / `portal.*` | All scoped roles needing roster/ID verification | Private signed URL; never public bucket link. |
| **3** | Admission Information | `students.view` | `001`..`004`, `008`, `013`, `039` | Links back to `MOD-07` Application No & Admission Date. |
| **4** | Academic Information | `students.view` / `portal.*` | `001`..`008`, `011`, `039`..`041` | Enrollment history across academic years (read-only for closed years). |
| **5** | Class & Section | `students.view` / `students.list` | All scoped school/portal roles | Displays current & historical `(year, branch, class, section, rollNo)`. |
| **6** | Parent & Guardian Details | `parents.view` + `students.view` | `001`..`004`, `008` (class), `016`..`018`, `039`..`040` | Custody/restricted flags respected; hidden from `009`, `025`..`029`, `034`. |
| **7** | Address Information | `students.view` | `001`..`004`, `008`, `027` (transport stop only), `039`..`040` | Hidden from Library, Cashier, Exam Staff. |
| **8** | Emergency Contacts | `students.view` / `transport` / `hostel` | `001`..`005`, `008`, `027`..`031`, `034`, `039`..`040` | Operational roles see emergency contact name/phone only for assigned riders/boarders. |
| **9** | Medical Information | `students.view_sensitive` | `001`..`004`, `030` (boarder allergies), `039` (own child) | **Strictly blocked** for Accountants, Librarians, Receptionists, Drivers, and peers; access logged. |
| **10** | Attendance History | `attendance.view` / `portal.attendance.view` | `001`..`008`, `015`, `039`..`041` | Blocked for Finance/Library/Transport/Inventory. |
| **11** | Examination History | `exams.view` / `grades.view` | `001`..`008`, `011`, `039`..`041` (`PUBLISHED` only) | Blocked for Accountants (`SCH-017`..`019`), Ops staff; `039`..`041` see published only. |
| **12** | Homework History | `homework.view` | `001`..`009`, `039`..`041` | Scoped to teacher's subjects where applicable. |
| **13** | Fee Summary | `fees.view` / `portal.fees.view` | `001`..`003`, `016`..`019`, `021`, `039`, `040` (if flag enabled) | **Strictly hidden** from Teachers (`008`, `009`), Librarian, Hostel, Transport, Receptionist. |
| **14** | Transport Information | `transport.view` / `portal.*` | `001`..`003`, `027`..`029`, `034`, `039`..`041` | Shows route, stop, vehicle & pickup status. |
| **15** | Hostel Information | `hostel.view` / `portal.*` | `001`..`004`, `030`, `031`, `039`..`041` | Shown only if boarding enabled/allocated. |
| **16** | Library Information | `library.view` / `portal.library.view_own` | `001`..`004`, `025`, `026`, `041` | Shows active/past issued books & overdue status. |
| **17** | Documents | `documents.view` + `students.view` | `001`..`004`, `013` (admission docs), `039` (authorized child docs) | Private signed URLs (`tenants/{schoolId}/students/...`); download audited. |
| **18** | Certificates | `certificates.view` | `001`..`004`, `011`, `035` (handover), `039`..`041` (issued PDFs) | Serialized TC/Bonafide history. |
| **19** | Communication History | `communication.view` | `001`..`004`, `008` (own threads), `038`, `039`..`040` | Private parent-principal/disciplinary notes masked from unauthorized staff. |
| **20** | Activity & Audit History | `audit.view` | `SCH-001`, `SCH-002`, `SCH-037` | Immutable lifecycle/transfer/edit audit log; hidden from teachers, parents, students. |

### Page 4: Add / Edit Student & Lifecycle Workflows
- **URL Routes**: `/app/students/new`, `/app/students/import`, `/app/students/promotions`, `/app/students/transfers`, `/app/students/archived`
- **Capabilities**:
  - **Direct Create / Edit**: Enforces `BR-001` unique admission number & `maxStudents` quota.
  - **Promotions (`APPR-004`, `BR-003`)**: Bulk promotion matrix mapping Year `N` students -> `PROMOTE` / `REPEAT` / `GRADUATE` into Year `N+1`, checking duplicate enrollment prevention.
  - **Transfers & Withdrawals (`APPR-002`, `APPR-003`, `BR-004`, `BR-005`)**: Section transfer (immediate), Inter-Branch transfer (approval + seat check), External Withdrawal/TC (clearance check for Fees & Library + approval), Graduation/Alumni (`ARCHIVED`/`GRADUATED` preserving all historical records read-only).
  - **Student Documents Tab (`MOD08-FR-006`)**: Upload (`PDF/PNG/JPG <= 10 MB`, magic-byte check, conceptual AV scan hook, private S3 storage), Verify, Replace (retaining prior version history or marking superseded), Expiry date tracking, Signed URL download, and Authorized Deletion/Archive (logged; blocked if statutory retention lock active).

---

## 6. Form-Level Specifications (`MOD-08` — 3 Major Forms)

### Form 8.1: Student Create / Edit Form (`STU_PROFILE_FORM`)

| Field Name | Internal Field ID | Input Type | Req/Opt | Default | Validation Rules | Allowed Values | Editable Roles | Sensitive Class | Error Message | Business Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Admission Number | `admissionNumber` | Text | Required | Auto-generated | Unique within `schoolId` (or `branchId` per school setting `BR-001`); 2–30 chars | Alphanumeric/dash/slash | `001`..`003` (locked/audited once active) | Protected ID | "Admission number already exists in scope." | Never duplicates (`BR-001`). |
| Branch, Academic Year, Class & Section | `branchId`, `academicYearId`, `classId`, `sectionId` | Dependent Selects | Required | Active context | Active branch -> open year -> class -> section with seat availability | Branch/Year/Class/Section | `001`..`003` (use Transfer workflow post-enrollment) | Scope | "Select valid branch, year, class, and section." | Checks section capacity. |
| Roll Number | `rollNumber` | Text / Number | Optional | Auto / `null` | Unique within `(academicYearId, classId, sectionId)` if provided | Alphanumeric/integer | `001`..`003`, `008` (if permitted) | Academic | "Roll number already assigned in this section." | Auto-assign alpha option supported. |
| Full Name (`First/Middle/Last`) | `firstName`, `middleName`, `lastName` | Text | First Req | `""` | 1–60 chars each | UTF-8 text | `001`..`003` | Child PII | "Enter student first name." | Printed on TCs/report cards. |
| Date of Birth & Gender | `dateOfBirth`, `gender` | Date / Select | Required | `null` | Past date | `MALE`, `FEMALE`, `OTHER`, `PREFER_NOT_TO_SAY` | `001`..`003` | Child PII | "Enter valid DOB and gender." | Used in parent activation verification. |
| Admission Date | `admissionDate` | Date | Required | Today | `<= academicYear.endDate` | ISO Date | `001`..`003` | Academic | "Enter valid admission date." | Attendance blocked prior to `admissionDate`. |
| Student Photo | `photoFile` | Image Upload | Optional | `null` | PNG/JPG <= 2 MB; magic-byte check | `.png`, `.jpg`, `.jpeg` | `001`..`003` | Private Child Media | "Upload PNG or JPG photo under 2 MB." | Stored privately (`tenants/{schoolId}/students/`). |
| Blood Group & Medical Notes | `bloodGroup`, `allergies`, `medicalConditions` | Select / Textarea | Optional | `null` | Max 1000 chars | `A+`..`O-`, `UNKNOWN`, Text | `001`..`003` | **Medical Sensitive** | "Medical notes max 1000 characters." | Visible only to `students.view_sensitive` + Parent. |
| Optional Gov ID | `governmentIdNumber` | Masked Text | Optional | `""` | Never mandatory; encrypted at rest | String | `001`..`002` | **Restricted PII** | "Invalid ID format." | Masked `XXXX-XXXX-1234` in UI. |
| Status | `status` | Read-only / Lifecycle | System | `ACTIVE` | Changed via Lifecycle workflows only | `ACTIVE`, `INACTIVE`, `SUSPENDED`, `TRANSFERRED`, `WITHDRAWN`, `GRADUATED`, `ARCHIVED` | Lifecycle Workflows | Protected | "Use Transfer/Withdraw/Archive workflow." | Preserves historical records (`BR-015`). |

### Form 8.2: Student Lifecycle Transition Form (`STU_LIFECYCLE_FORM`)

| Field Name | Internal Field ID | Input Type | Req/Opt | Default | Validation Rules | Allowed Values | Editable Roles | Sensitive Class | Error Message | Business Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Transition Type | `transitionType` | Select | Required | `null` | Valid lifecycle action | `SECTION_TRANSFER`, `BRANCH_TRANSFER`, `PROMOTE`, `REPEAT`, `WITHDRAW`, `TC_TRANSFER`, `GRADUATE`, `ARCHIVE`, `RESTORE` | `001`..`004` (`008` request only) | Workflow | "Select transition type." | Routes to `APPR-002`..`004`. |
| Target Branch / Year / Class / Section | `targetBranchId`, `targetYearId`, `targetClassId`, `targetSectionId` | Conditional Dependent Selects | Req for Transfer/Promote | `null` | Target section must have capacity; `targetYearId` open/upcoming; no duplicate `(studentId, targetYearId)` | Valid active targets | `001`..`004` | Scope | "Target student already enrolled in destination year." | Prevents duplicate promotion (`BR-003`). |
| Effective Date | `effectiveDate` | Date | Required | Today | Within active year bounds | ISO Date | `001`..`004` | Audit | "Enter valid effective date." | Gates attendance & billing cutoffs. |
| Clearance Override Flag & Reason | `overrideClearance`, `reason` | Checkbox + Textarea | Req on Withdraw/Transfer/Override | `false` / `""` | Reason min 5, max 500 chars | Text | `001`, `002`, `004` | Financial/Audit | "Fee/Library dues require clearance or authorized override reason." | Enforces `BR-004`. |

### Form 8.3: Student Document Upload Form (`STU_DOCUMENT_FORM`)

| Field Name | Internal Field ID | Input Type | Req/Opt | Default | Validation Rules | Allowed Values | Editable Roles | Sensitive Class | Error Message | Business Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Document Category | `docCategory` | Select | Required | `BIRTH_CERTIFICATE` | Valid enum | `BIRTH_CERTIFICATE`, `PREVIOUS_TC`, `MARKSHEET`, `MEDICAL_CERT`, `CONSENT_FORM`, `GUARDIAN_AUTH`, `OTHER_ID` | `001`..`003`, `013` | Private Child Doc | "Select document category." | — |
| Document File | `file` | File Upload | Required | `null` | PDF/PNG/JPG <= 10 MB; magic-byte check; conceptual AV scan clean | `.pdf`, `.png`, `.jpg`, `.jpeg` | `001`..`003`, `013` | Private Tenant File | "Upload valid PDF/PNG/JPG under 10 MB." | Stored privately; never public URL. |
| Verification Status | `verificationStatus` | Select | Required | `PENDING` | Valid enum | `PENDING`, `VERIFIED`, `REJECTED` | `001`..`003`, `013` | Compliance | "Select verification status." | Audited. |
| Expiry Date & Retention Tag | `expiryDate`, `retentionClass` | Date / Select | Optional | `null` / `STATUTORY_SCHOOL` | Valid date | `STATUTORY_SCHOOL`, `TEMPORARY_CONSENT`, `TRANSFERABLE` | `001`, `002` | Retention | "Enter valid expiry date." | Supports `NFR-SEC-018`. |

---

## 7. Cross-Module Dependencies, Edge Cases & MVP Classification

- **Cross-Module Dependencies**:
  - **Upstream**: `MOD-01`..`04` (School, Branch, Year, Class/Section), `MOD-07` (Admissions conversion), `MOD-32` (Private Doc Vault), `MOD-33` (Subscription `maxStudents` limit).
  - **Downstream**: `MOD-09` Parents/Guardians, `MOD-11` Attendance, `MOD-13` Homework, `MOD-14`/`15` Exams & Report Cards, `MOD-16` Certificates/ID Cards, `MOD-17`/`18` Fees & Payments, `MOD-22`/`23`/`24` Library/Transport/Hostel, `MOD-31` Reports, `MOD-39`/`41` Portals.
- **Key Edge Cases**: Mid-year section/branch transfer preserves past attendance in old section while enabling future attendance in new section; bulk CSV import with invalid class/duplicate admission number halts commit cleanly in dry-run (`BR-017`); restoring an archived student re-checks `maxStudents` subscription cap (`FR-SUB-005`).
- **Acceptance Test Scenarios**:
  - `TC-MOD08-001` *(Positive)*: Bulk promotion advances 120 Grade 5 students into `2027-2028` Grade 6 atomically while keeping `2026-2027` Grade 5 history intact.
  - `TC-MOD08-002` *(Negative)*: Attempting to promote an already-promoted student again into `2027-2028` -> rejected `409 Already Enrolled In Target Year`.
  - `TC-MOD08-003` *(Negative)*: `CLASS_TEACHER` (`SCH-008`) views Student 360° profile -> `Fee Summary` & `Audit History` tabs hidden and API calls return `403`.
  - `TC-MOD08-004` *(Negative)*: Unauthenticated/cross-tenant request to student document URL -> `403`/`404` (private storage only).
- **MVP Classification**: **Must Have (MVP 1.0)** for Dashboard, Directory, Bulk CSV Import, Core Profile Sections (Personal, Academic, Parent, Attendance, Exams, Fees, Documents), Lifecycle (Create/Edit/Promote/Transfer/Withdraw/Archive); **Should Have (Release 1.1–1.2)** for Homework/Transport/Hostel/Library profile tabs & Alumni portal views.
