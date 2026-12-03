# Module Specification: MOD-02 — Multi-Branch Management

**Module Identifier**: `MOD-02`  
**Module Name**: Multi-Branch Management  
**SRS Traceability**: `FR-BRN-001`, `FR-MT-002`, `FR-MT-005`, `FR-AUTH-017`, `FR-SUB-006`, `FR-SUB-010`, `NFR-SEC-001`  
**RBAC Traceability**: `SCH-001` (`SCHOOL_OWNER`), `SCH-002` (`SCHOOL_ADMIN`), `SCH-003` (`BRANCH_ADMIN`), `SCH-004` (`PRINCIPAL`), `SCH-005` (`VICE_PRINCIPAL`), `SCH-016` (`FINANCE_MANAGER`), `SCH-022` (`HR_MANAGER`), `SCH-037` (`IT_ADMIN`)  
**Phase**: Phase 1.5.1 — School Administration and Academic Foundation  
**Last Updated**: 2026-12-03

---

## 1. Module Purpose & Business Objectives

- **Purpose**: Enables a school organization (`schoolId`) to operate a single main campus or multiple geographically/academically distinct branches (`branchId`) under unified ownership while enforcing strict branch-level permissions, subscription branch quotas, independent/inherited operational settings, and safe branch lifecycle transitions.
- **Business Objectives**:
  1. Support multi-campus Indian school groups/trusts with consolidated executive oversight and branch-autonomous daily operations.
  2. Prevent cross-branch data leakage (`Branch A` staff cannot access `Branch B` students/fees).
  3. Enforce plan `maxBranches` quotas cleanly and safeguard existing student/staff records during branch deactivation or archiving.

---

## 2. Functional & Non-Functional Requirements

### 2.1 Functional Requirements (`MOD02-FR-*`)

| Req ID | Requirement Name | Description & Expected Behaviour | SRS / RBAC Ref | Priority |
| :--- | :--- | :--- | :--- | :--- |
| **MOD02-FR-001** | **Branch Listing & Dashboard** | Displays all school branches (filtered to user's assigned `branchIds[]`) with KPI cards (active branches vs. plan quota, total capacity, branch student/staff counts) and branch comparison summary. | `FR-BRN-001`, `FR-MT-002` | Must Have |
| **MOD02-FR-002** | **Add & Edit Branch** | Creates or updates branch profiles (name, unique branch code per `schoolId`, campus type, address, contacts, student capacity, main-branch flag). | `FR-BRN-001`, `FR-ONB-006` | Must Have |
| **MOD02-FR-003** | **Branch Quota Enforcement** | Checks active active-branch count against subscription `maxBranches` before creating or reactivating a branch; blocks over-quota creation with upgrade prompt (`FR-SUB-006`). | `FR-SUB-006`, `FR-SUB-010` | Must Have |
| **MOD02-FR-004** | **Branch Administrator & Principal Assignment** | Assigns/updates Branch Administrator(s) (`SCH-003`) and Branch Principal (`SCH-004`) scoped to that `branchId`, updating `TenantMembership.branchIds[]` atomically. | `FR-MT-005`, `FR-RBAC-001` | Must Have |
| **MOD02-FR-005** | **Branch Operational & Academic Overrides** | Allows a branch to inherit school-wide defaults (`MOD-01`) or configure branch-specific working hours, receipt prefixes, admission number prefixes, and academic year overrides. | `FR-MT-006`, `BR-001` | Should Have |
| **MOD02-FR-006** | **Branch Activation, Deactivation & Archiving** | Supports transitioning branch status (`ACTIVE` <-> `INACTIVE` -> `ARCHIVED`), blocking deactivation of the sole active branch and safeguarding active students/staff first. | `FR-BRN-001`, `BR-015` | Must Have |
| **MOD02-FR-007** | **Safe Handling on Deactivation** | Before deactivating a branch with active students or staff, forces explicit pre-check: blocks deactivation until active enrollments are transferred (`BR-004`), graduated/withdrawn (`BR-005`), or explicitly scheduled for read-only freeze; preserves all historical receipts, attendance, and marks intact. | `BR-004`, `BR-005`, `BR-015` | Must Have |
| **MOD02-FR-008** | **Secure Branch Switching** | Header switcher validates user membership on target `branchId`, updates server session `activeBranchId`, purges client query cache, and refreshes dashboard/modules cleanly. | `FR-AUTH-017`, `FR-APP-007` | Must Have |
| **MOD02-FR-009** | **Branch-Level Reports & Cross-Branch Isolation** | Generates per-branch and consolidated (Owner/All-Branch roles only) operational reports while rejecting unauthorized cross-branch API queries (`403`). | `FR-MT-005`, `FR-RPT-001` | Must Have |

### 2.2 Non-Functional Requirements (`MOD02-NFR-*`)

| Req ID | Requirement | Target / Constraint | SRS Ref |
| :--- | :--- | :--- | :--- |
| **MOD02-NFR-001** | Transactional Quota Check | Branch creation executes inside a transaction checking `count(activeBranches) < maxBranches` to prevent concurrent over-provisioning. | `FR-SUB-006`, `NFR-DB-001` |
| **MOD02-NFR-002** | Cross-Branch Isolation | Every branch-scoped API query applies `branchId IN user.assignedBranchIds` alongside `schoolId == user.schoolId`. | `NFR-SEC-001`, `FR-MT-005` |

---

## 3. Authorized Roles & Permission Identifiers

- `branches.view` — `SCH-001`..`005`, `SCH-016`, `SCH-022`, `SCH-037` (scoped to assigned branches; Owner/All-branch Admin sees all)
- `branches.create` — `SCH-001`, `SCH-002`
- `branches.update` — `SCH-001`, `SCH-002`, `SCH-003` (own assigned branch profile only; cannot change quota/main-branch flag)
- `branches.archive` — `SCH-001` (deactivation/archiving requires Owner approval)
- `roles.assign` — `SCH-001`, `SCH-002` (for assigning Branch Admin/Principal to branch)
- `reports.view`, `reports.export` — Consolidated (`SCH-001`, `SCH-002`), Branch-scoped (`SCH-003`, `SCH-004`, `SCH-016`, `SCH-022`).

---

## 4. Sidebar Menu Structure & Proposed Routes

```text
Branches (Sidebar Group — visible if multi-branch or Owner/Admin)
├── All Branches (Dashboard & List) -> /app/branches
├── Add Branch                      -> /app/branches/new
└── Branch Detail / Settings        -> /app/branches/[branchId]
    ├── Overview & Stats            -> /app/branches/[branchId]
    ├── Profile & Leadership        -> /app/branches/[branchId]/edit
    ├── Branch Settings             -> /app/branches/[branchId]/settings
    └── Branch Reports              -> /app/branches/[branchId]/reports
```

---

## 5. Page-Level Specifications (`MOD-02` — 4 Primary Views)

### Page 1: Branches Dashboard & Directory
- **URL Route**: `/app/branches` | **Purpose**: Consolidated view of all authorized branches, subscription quota meter, and quick branch management.
- **Authorized Roles & Permissions**: `SCH-001`..`005`, `SCH-016`, `SCH-022`, `SCH-037` (`branches.view`).
- **Breadcrumbs**: `Dashboard / Branches`
- **Page Header**: Title `Branch Management`, Quota Pill (`2 / 3 Branches Used`), `Switch Active Branch` helper.
- **Primary / Secondary Actions**: Primary: `+ Add Branch` (`branches.create`, disabled with upgrade tooltip if at quota); Secondary: `Export Branch Summary` (`reports.export`).
- **Statistics Cards (4)**: `Active Branches` | `Plan Branch Limit` | `Total Student Capacity` | `Branch Utilization %` (plus Recharts bar chart comparing branch enrollment vs. capacity for Owner/All-branch roles).
- **Search & Filters**: Search by branch name/code/city; filter by `Status` (`ACTIVE`, `INACTIVE`, `ARCHIVED`) and `Type` (`Main`, `Campus`, `Wing`).
- **Data Table Columns**: `Branch Code`, `Branch Name (Main badge)`, `City/State`, `Branch Principal`, `Branch Admin`, `Students / Capacity`, `Status`, `Actions` (`View`, `Edit`, `Switch To`, `Deactivate/Archive`).
- **Row / Bulk Actions**: Confirmation dialog for Deactivate/Archive; no bulk hard delete.
- **States**: Skeleton table/cards; single-branch starter empty prompt ("Expand to more campuses when ready"); `403` if branch-scoped user attempts to access unassigned `[branchId]`.
- **Mobile Layout**: Branch summary cards with utilization progress bar and quick `Switch` / `View` buttons.
- **Acceptance Criteria**: Branch-scoped `SCH-003` sees only assigned branches; quota block enforces `maxBranches`.

### Page 2: Add Branch
- **URL Route**: `/app/branches/new` | **Purpose**: Guided creation of a new branch with initial leadership & optional school-settings inheritance.
- **Authorized Roles & Permissions**: `SCH-001`, `SCH-002` (`branches.create`).
- **Breadcrumbs**: `Dashboard / Branches / Add Branch`
- **Forms & Modals**: `Branch Profile Form` (`Form 2.1`) + option `Copy operational settings & holidays from Main Branch`.
- **States**: Pre-flight quota check banner; inline duplicate `branchCode` error; toast `"Branch created successfully"` + option to switch immediately.
- **Acceptance Criteria**: Cannot submit when `activeBranches >= maxBranches`.

### Page 3: Branch Detail, Leadership & Settings
- **URL Route**: `/app/branches/[branchId]` & `/edit` & `/settings` | **Purpose**: Inspect branch KPIs, assign Branch Admin/Principal, edit branch profile, configure branch overrides, or execute safe deactivation/archiving.
- **Authorized Roles & Permissions**: View: `branches.view` (must include `[branchId]`); Edit Profile/Settings: `branches.update`; Deactivate/Archive: `SCH-001` (`branches.archive`).
- **Breadcrumbs**: `Dashboard / Branches / [Branch Name]`
- **Primary / Secondary Actions**: `Edit Profile`, `Assign Leadership`, `Branch Settings`, `Deactivate Branch` (Owner only, typed confirmation dialog showing active student/staff check).
- **Forms & Modals**: `Branch Profile Form` (`Form 2.1`), `Branch Leadership & Settings Form` (`Form 2.2`), `Safe Deactivation Pre-Check Modal`.
- **Acceptance Criteria**: Deactivating last active branch blocked; deactivating branch with active students requires transfer/closure verification.

### Page 4: Branch-Level Reports
- **URL Route**: `/app/branches/[branchId]/reports` | **Purpose**: Branch-scoped enrollment, capacity, staff ratio, attendance, and fee collection summary (respecting user's module permissions—no financial totals shown to non-finance roles).
- **Authorized Roles & Permissions**: `branches.view` + `reports.view` (widgets filtered by module RBAC).
- **Acceptance Criteria**: Non-finance `BRANCH_ADMIN` without `fees.view` sees enrollment/attendance widgets only—finance widgets hidden & API blocked.

---

## 6. Form-Level Specifications (`MOD-02` — 2 Forms)

### Form 2.1: Add / Edit Branch Form (`BRANCH_PROFILE_FORM`)

| Field Name | Internal Field ID | Input Type | Req/Opt | Default | Validation Rules | Allowed Values | Editable Roles | Sensitive Class | Error Message | Business Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Branch Code | `branchCode` | Text | Required | `""` | Uppercase alphanumeric/dash 2–16 chars; unique per `schoolId` | `[A-Z0-9-]+` | `SCH-001`, `SCH-002` | Internal ID | "Branch code must be unique within your school." | Locked or audited warning if changed after admissions. |
| Branch Name | `branchName` | Text | Required | `""` | 3–120 chars; unique per `schoolId` | Text | `SCH-001`, `SCH-002`, `SCH-003` (own) | Internal | "Enter a valid branch name." | Displayed in header Branch Switcher. |
| Is Main Branch | `isMainBranch` | Switch | System/Opt | `false` | Exactly 1 main branch per school | Boolean | `SCH-001` | Protected Config | "At least one main branch must remain active." | Main branch cannot be deactivated directly without transferring main flag. |
| Student Capacity | `studentCapacity` | Number | Optional | `null` | Integer `1`..`50000` | Positive integer | `SCH-001`, `SCH-002`, `SCH-003` | Operational | "Capacity must be a positive number." | Used for branch utilization warnings. |
| Branch Email & Phone | `branchEmail`, `branchPhone` | Email / Phone | Required | School defaults | Valid RFC email & E.164 phone | Email / Phone | `SCH-001`, `SCH-002`, `SCH-003` | Contact | "Provide valid branch email and phone." | Printed on branch receipts/notices. |
| Branch Address | `addressLine1`, `city`, `state`, `postalCode` | Text / Select | Required | `""` | Non-empty street, city, state, valid postal | Text | `SCH-001`, `SCH-002`, `SCH-003` | Internal | "Complete valid branch address." | `state` used if branch-level tax billing differs. |
| Inherit School Settings | `inheritSchoolSettings` | Checkbox | Required | `true` | Boolean | `true` / `false` | `SCH-001`, `SCH-002` | Config | — | Copies `MOD-01` working hours/board defaults on create. |
| Branch Status | `status` | Read-only / Action | System | `ACTIVE` | Lifecycle controlled | `ACTIVE`, `INACTIVE`, `ARCHIVED` | `SCH-001` (via workflow) | Protected | "Use the Deactivate workflow to change branch status." | Enforces safe pre-checks (`MOD02-FR-007`). |

### Form 2.2: Branch Leadership & Override Settings Form (`BRANCH_CONFIG_FORM`)

| Field Name | Internal Field ID | Input Type | Req/Opt | Default | Validation Rules | Allowed Values | Editable Roles | Sensitive Class | Error Message | Business Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Branch Administrator(s) | `branchAdminUserIds` | Multi-select | Optional | `[]` | Active school staff users; excludes `PARENT`/`STUDENT` | Staff users | `SCH-001`, `SCH-002` | Access Control | "Select valid staff members." | Grants `SCH-003` scoped to this `branchId`; audited. |
| Branch Principal | `branchPrincipalUserId` | Select | Optional | `null` | Active staff user | Staff users | `SCH-001`, `SCH-002` | Access Control | "Select a valid Principal." | Maps `SCH-004` to branch. |
| Admission No Prefix Override | `admissionPrefixOverride` | Text | Optional | `""` (inherit) | Max 12 chars alphanumeric/dash | `[A-Z0-9-/]*` | `SCH-001`, `SCH-002` | Config | "Invalid admission prefix format." | Supports per-branch admission numbering (`BR-001`). |
| Receipt Prefix Override | `receiptPrefixOverride` | Text | Optional | `""` (inherit) | Max 12 chars alphanumeric/dash | `[A-Z0-9-/]*` | `SCH-001`, `SCH-016` | Financial Config | "Invalid receipt prefix format." | Applied to new receipts only (`MOD-17`). |
| Custom Working Hours | `overrideHoursEnabled`, `startTime`, `endTime` | Toggle + Time | Optional | `false` | If `true`, `endTime > startTime` | 24h time | `SCH-001`, `SCH-002`, `SCH-003` | Config | "Branch end time must be after start time." | Overrides `MOD-01` hours for this branch's Timetable. |

---

## 7. Conceptual Data Entities, Cross-Module Dependencies & Safe Deactivation Rules

- **Conceptual Entities**: `Branch` (`schoolId`, `branchCode`, `isMainBranch`, `status`, `capacity`, `address`, `contacts`), `BranchSettingsOverride` (1:1 nullable overrides), `BranchStaffScope` (`membershipId`, `branchId`).
- **Safe Handling on Deactivation/Archiving (`MOD02-FR-007`)**:
  1. Deactivation (`INACTIVE`) blocks *new* admissions, enrollments, and fee structure creation in that branch while allowing read-only historical access and pending fee collection/refunds if configured.
  2. Archiving (`ARCHIVED`) requires `0` active enrolled students in current academic year (students must first be transferred to another branch via `BR-004` or withdrawn/graduated via `BR-005`) and re-assigning or revoking branch-only staff assignments cleanly.
  3. **Zero hard deletion**: Historical attendance, report cards, receipts, and audit logs remain preserved under `schoolId` + `branchId` (`BR-015`).
- **Cross-Module Dependencies**: Required by `MOD-03` Academic Years, `MOD-04` Classes/Sections, `MOD-06` Timetable, `MOD-07` Admissions, `MOD-08` Students, `MOD-10` Staff, `MOD-11` Attendance, `MOD-17` Fees, `MOD-31` Reports, `MOD-39`/`41` Portals. **Implementation Order**: **2nd module** (immediately after `MOD-01`).

---

## 8. Edge Cases, Acceptance Criteria & Test Scenarios

- **Edge Cases**: Subscription downgrade from 3 branches to 1 branch (`FR-SUB-010`: existing branches preserved read-only or blocked until excess branches deactivated cleanly without deleting student data); user assigned to 2 of 3 branches switching via URL manipulation to the 3rd branch; concurrent branch creation at `maxBranches - 1`.
- **Acceptance Test Scenarios**:
  - `TC-MOD02-001` *(Positive)*: `SCHOOL_OWNER` creates Branch 2 within `maxBranches = 3` -> succeeds `201`, Branch 2 appears in header Branch Switcher.
  - `TC-MOD02-002` *(Negative)*: `SCHOOL_OWNER` attempts to create Branch 4 when `maxBranches = 3` -> blocked `403 Plan Limit Reached` with upgrade CTA.
  - `TC-MOD02-003` *(Negative)*: `BRANCH_ADMIN` (assigned Branch 1 only) sends `GET /branches/branch-2/reports` or switches header `activeBranchId = branch-2` -> returns `403 Forbidden` & logs attempt.
  - `TC-MOD02-004` *(Negative)*: `SCHOOL_OWNER` attempts to deactivate the sole active Main Branch -> blocked `400 Cannot Deactivate Sole Active Branch`.
- **MVP Classification**: **Must Have (MVP 1.0)** for core branch CRUD, quota limits, leadership assignment, branch switching, and safe deactivation; **Should Have (Release 1.1)** for granular per-branch prefix/working-hour overrides.
