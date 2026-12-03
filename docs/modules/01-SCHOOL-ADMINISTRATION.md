# Module Specification: MOD-01 — School Administration

**Module Identifier**: `MOD-01`  
**Module Name**: School Administration  
**SRS Traceability**: `FR-SCH-001`, `FR-ONB-003`..`005`, `FR-MT-001`, `FR-MT-006`, `FR-SA-003`, `FR-SA-004`, `NFR-SEC-*`, `NFR-UI-*`  
**RBAC Traceability**: `SCH-001` (`SCHOOL_OWNER`), `SCH-002` (`SCHOOL_ADMIN`), `SCH-003` (`BRANCH_ADMIN`), `SCH-004` (`PRINCIPAL`), `SCH-005` (`VICE_PRINCIPAL`), `SCH-037` (`IT_ADMIN`), `PLT-001`/`PLT-002` (Platform approval/suspension only)  
**Phase**: Phase 1.5.1 — School Administration and Academic Foundation  
**Last Updated**: 2026-12-03

---

## 1. Module Purpose & Business Objectives

- **Purpose**: Serves as the authoritative institutional control hub for each school organization (`schoolId`), managing legal registration, affiliation, board selection, leadership details, working days/hours, holiday templates, school departments, compliance documents, operational settings, platform approval/activation status visibility, and immutable configuration history.
- **Business Objectives**:
  1. Establish a single verified institutional source of truth for PDFs, certificates, invoices, and portals.
  2. Enforce strict boundary separation between school-editable profile fields and platform-protected fields (e.g., `schoolCode`, `tenantSlug`, `approvalStatus`, `operationalStatus`).
  3. Provide configurable Indian and international institutional defaults (boards, working weeks, timezone, currency, holidays) without hardcoding policies.

---

## 2. Functional & Non-Functional Requirements

### 2.1 Functional Requirements (`MOD01-FR-*`)

| Req ID | Requirement Name | Description & Expected Behaviour | SRS / RBAC Ref | Priority |
| :--- | :--- | :--- | :--- | :--- |
| **MOD01-FR-001** | **School Administration Dashboard** | Displays institutional summary KPIs (active branches, total departments, working days/week, compliance doc count, approval/subscription badge), quick edit actions, recent configuration history, and alerts. | `FR-SCH-001`, `FR-DASH-002`/`003` | Must Have |
| **MOD01-FR-002** | **School Profile & Registration Info** | Displays and updates editable institutional identity: display name, legal/trust name, logo, establishment year, school type, contact email/phone, website, and registered address. | `FR-SCH-001`, `FR-ONB-004` | Must Have |
| **MOD01-FR-003** | **Protected Platform Identifiers & Status** | Displays platform-assigned `schoolCode`, `tenantId`, `tenantSlug`, `approvalStatus` (`PENDING_APPROVAL`, `APPROVED`, `REJECTED`), and `operationalStatus` (`TRIAL`, `ACTIVE`, `GRACE`, `SUSPENDED`, `ARCHIVED`) as strictly **read-only** to school users. | `FR-SA-003`, `FR-SA-004`, `NFR-SEC-014` | Must Have |
| **MOD01-FR-004** | **Affiliation & Education Board Config** | Manages affiliated education board(s) (`CBSE`, `ICSE`, `STATE`, `IB`, `IGCSE`, `OTHER`), affiliation/UDISE/registration numbers, and validity dates. | `FR-ONB-005`, `FR-SCH-001` | Must Have |
| **MOD01-FR-005** | **Leadership Directory (Principal & Management)** | Records Principal and Trust/Management representative contact metadata displayed on official headers, certificates, and circulars. | `FR-SCH-001`, `FR-CRT-001` | Must Have |
| **MOD01-FR-006** | **Operational Settings, Working Days & Hours** | Configures default school timezone, currency, locale, working days (e.g., Mon–Sat / Mon–Fri, alternating Saturdays), bell start/end hours, and attendance/late-arrival cutoffs. | `FR-MT-006`, `FR-APP-030`/`031` | Must Have |
| **MOD01-FR-007** | **Institutional Holidays (Baseline & Templates)** | Defines recurring institutional holiday rules and links to dated calendar holidays (`MOD-29` Events & Calendar) affecting attendance and timetable. | `FR-EVT-001`, `FR-ATT-001` | Must Have |
| **MOD01-FR-008** | **School Departments** | Creates, edits, and archives academic/operational departments (e.g., Science, Mathematics, Humanities, Administration, Finance, Transport) with optional Department Head (`SCH-007`) mapping. | `FR-RBAC-001` (Dept scope) | Should Have |
| **MOD01-FR-009** | **School Compliance Documents** | Uploads and stores affiliation letters, trust registration, NOC, fire/safety certificates in private tenant storage (`tenants/{schoolId}/school-docs/...`) with expiry reminders. | `FR-DOC-001`, `FR-MT-011` | Should Have |
| **MOD01-FR-010** | **Configuration History & Audit Trail** | Tracks immutable before/after change history for every school profile, board, operational setting, department, and platform status mutation. | `FR-AUD-001`, `BR-016` | Must Have |

### 2.2 Non-Functional Requirements (`MOD01-NFR-*`)

| Req ID | Requirement | Target / Constraint | SRS Ref |
| :--- | :--- | :--- | :--- |
| **MOD01-NFR-001** | Tenant & Field Authorization | Server validates `schoolId` from verified session and strips/rejects any client-sent edits to protected platform fields (`approvalStatus`, `operationalStatus`, `schoolCode`). | `NFR-SEC-001`, `NFR-SEC-008` |
| **MOD01-NFR-002** | Cache Invalidation | Updating school name, logo, or working hours invalidates `tenant:{schoolId}:profile` Redis cache immediately so PDFs/headers reflect fresh config. | `FR-MT-012` |
| **MOD01-NFR-003** | Performance & Accessibility | Profile/settings loads <= `300 ms` API p95 (`[PROPOSED]`); WCAG 2.1 AA, keyboard navigable, light/dark parity, `prefers-reduced-motion` honored. | `NFR-PERF-001`, `NFR-ACC-001` |

---

## 3. Authorized Roles & Permission Identifiers

- **Canonical Permissions (`docs/03-USER-ROLES-AND-PERMISSIONS.md`)**:
  - `school.view` — `SCH-001`, `SCH-002`, `SCH-003`, `SCH-004`, `SCH-005`, `SCH-037`
  - `school.update` — `SCH-001`, `SCH-002`
  - `school.configure` — `SCH-001`, `SCH-002`
  - `documents.view`, `documents.upload`, `documents.archive` — `SCH-001`, `SCH-002` (school compliance docs)
  - `audit.view` — `SCH-001`, `SCH-002`, `SCH-037`
  - Platform-only protected actions: `platform.schools.approve`, `platform.schools.suspend` (`PLT-001`, `PLT-002` only).
- **Note**: Department & Holiday sub-operations map cleanly under `school.configure` (or `events.manage` for dated calendar holidays) without adding unapproved conflicting permissions.

---

## 4. Sidebar Menu Structure & Proposed Routes

```text
School Administration (Sidebar Group)
├── Overview               -> /app/school-admin
├── School Profile         -> /app/school-admin/profile
├── Operational Settings   -> /app/school-admin/settings
├── Departments            -> /app/school-admin/departments
├── Holidays & Calendar    -> /app/school-admin/holidays
├── School Documents       -> /app/school-admin/documents
└── Configuration History  -> /app/school-admin/history
```

---

## 5. Page-Level Specifications (`MOD-01` — 7 Pages)

### Page 1: School Administration Dashboard
- **URL Route**: `/app/school-admin` | **Purpose**: Institutional overview of profile completeness, approval/tenant status, departments, working schedule, and recent config changes.
- **Authorized Roles & Permissions**: `SCH-001`..`005`, `SCH-037` (`school.view`).
- **Breadcrumbs**: `Dashboard / School Administration`
- **Page Header**: Title `School Administration`, read-only Tenant Status Pill (`ACTIVE`/`TRIAL`/`PENDING_APPROVAL`) + School Code badge.
- **Primary / Secondary Actions**: Primary: `Edit School Profile` (`school.update`); Secondary: `Operational Settings` (`school.configure`), `View Audit History` (`audit.view`).
- **Statistics Cards (4)**: `Active Branches` | `Active Departments` | `Weekly Working Days` | `Compliance Docs (Expiring Soon)`.
- **Search/Filters/Tables**: Compact `Recent Configuration Changes` table (`Timestamp`, `Actor`, `Section`, `Field Changed`, `Summary`) with search & module filter; `Quick Links` glass cards.
- **Modals/Forms**: None directly (routes to sub-pages).
- **States**: Skeleton cards on load; soft-pastel "Complete School Profile" banner if optional affiliation/logo missing; `403` screen for unauthorized roles; error boundary with Retry + Correlation ID.
- **Mobile Layout**: Single-column stacked KPI cards, horizontal-scroll summary table, sticky bottom/top action menu.
- **Acceptance Criteria**: Protected fields render read-only; buttons hidden & API blocked (`403`) for read-only viewers (`SCH-004`, `SCH-005`).

### Page 2: School Profile & Registration Information
- **URL Route**: `/app/school-admin/profile` | **Purpose**: View/edit institutional identity, registration, affiliation, board, contact, address, and Principal/Management details.
- **Authorized Roles & Permissions**: View: `SCH-001`..`005`, `SCH-037` (`school.view`); Edit: `SCH-001`, `SCH-002` (`school.update`).
- **Breadcrumbs**: `Dashboard / School Administration / School Profile`
- **Page Header**: School logo thumbnail, School Name, School Code badge (`read-only`), Approval Status badge (`read-only`).
- **Primary / Secondary Actions**: Primary: `Save Profile Changes`; Secondary: `Cancel`, `Upload New Logo`.
- **Statistics Cards**: Profile Completeness % card + Affiliation Validity Alert card.
- **Search/Filters/Table**: N/A (Structured Multi-Section Form + Read-Only Platform Metadata Panel).
- **Forms & Modals**: `School Profile Form` (`Form 1.1`); Confirm modal when changing legal school name or primary board.
- **States**: Dirty-form unsaved-changes guard; inline validation; toast `"School profile updated"` on save; `403` on unauthorized edit attempt.
- **Mobile Layout**: Collapsible accordion sections (`Identity`, `Board & Affiliation`, `Address & Contact`, `Leadership`, `Platform Status`).
- **Acceptance Criteria**: Sending `approvalStatus` or `schoolCode` in PATCH payload is rejected (`400`/`403`) or ignored strictly server-side.

### Page 3: Operational Settings (Working Days, Hours & Policies)
- **URL Route**: `/app/school-admin/settings` | **Purpose**: Configure working days, daily bell start/end hours, timezone, currency, locale, and institutional operational defaults.
- **Authorized Roles & Permissions**: View: `SCH-001`..`005`, `SCH-037` (`school.view`); Edit: `SCH-001`, `SCH-002` (`school.configure`).
- **Breadcrumbs**: `Dashboard / School Administration / Operational Settings`
- **Primary / Secondary Actions**: Primary: `Save Settings`; Secondary: `Reset to Defaults` (with confirmation dialog).
- **Forms & Modals**: `Operational Settings Form` (`Form 1.2`); Confirmation dialog when changing working days/hours (warns impact on Timetable `MOD-06` and Attendance `MOD-11`).
- **Mobile Layout**: Stacked day-toggle chips (`Mon`–`Sun`) and native time pickers.
- **Acceptance Criteria**: Saving invalid `endTime <= startTime` blocked inline; valid save updates `MOD-06` valid period bounds.

### Page 4: School Departments
- **URL Route**: `/app/school-admin/departments` | **Purpose**: Manage academic and administrative departments with optional Department Head assignments.
- **Authorized Roles & Permissions**: View: `SCH-001`..`005`, `SCH-037` (`school.view`); Manage: `SCH-001`, `SCH-002` (`school.configure`).
- **Breadcrumbs**: `Dashboard / School Administration / Departments`
- **Primary / Secondary Actions**: Primary: `+ Add Department`; Secondary: `Export CSV` (`reports.export`).
- **Statistics Cards**: `Total Departments` | `Academic Depts` | `Administrative Depts` | `Depts Without HOD`.
- **Search & Filters**: Search by name/code; filter by `Type` (`Academic`, `Administrative`, `Operational`) and `Status` (`Active`, `Archived`).
- **Data Table Columns**: `Dept Code`, `Department Name`, `Category`, `Department Head`, `Staff Count`, `Status`, `Actions` (`Edit`, `Archive`/`Restore`).
- **Row / Bulk Actions**: Row: `Edit`, `Archive`; Bulk: `Archive Selected` (confirmation dialog).
- **Forms & Modals**: `Department Form Modal` (`Form 1.3`); Confirmation dialog on Archive (blocks if active staff/subjects still mapped unless reassigned).
- **Mobile Layout**: Department cards showing code badge, HOD name, and status pill.
- **Acceptance Criteria**: Duplicate department code within `schoolId` rejected (`409`).

### Page 5: School Holidays Baseline
- **URL Route**: `/app/school-admin/holidays` | **Purpose**: Configure recurring weekly offs, holiday categories, and view/manage institutional holiday list (synchronized with `MOD-29` Events & Calendar).
- **Authorized Roles & Permissions**: View: `SCH-001`..`005`, `SCH-037` (`school.view`); Edit: `SCH-001`, `SCH-002` (`school.configure` / `events.manage`).
- **Breadcrumbs**: `Dashboard / School Administration / Holidays`
- **Primary / Secondary Actions**: Primary: `+ Add Holiday`; Secondary: `Copy Public Holiday Template`, `Open Full Calendar` (`/app/events`).
- **Search & Filters**: Search by holiday name; filter by `Academic Year`, `Branch` (`All` or specific), `Type` (`National`, `Regional`, `School Declared`, `Vacation`).
- **Data Table Columns**: `Date / Range`, `Holiday Name`, `Type`, `Applicable Branches`, `Academic Year`, `Actions`.
- **Forms & Modals**: `Holiday Form Modal` (`Form 1.4`); Confirmation dialog before removing a holiday on dates with existing attendance exemptions.
- **Mobile Layout**: Chronological timeline list with pastel type tags.
- **Acceptance Criteria**: Holiday dates automatically mark days as non-instructional for `MOD-06` Timetable & `MOD-11` Attendance.

### Page 6: School Documents
- **URL Route**: `/app/school-admin/documents` | **Purpose**: Securely store and track institutional compliance documents (affiliation certificate, trust deed, NOC, safety certificates).
- **Authorized Roles & Permissions**: View: `SCH-001`, `SCH-002`, `SCH-004` (`documents.view`); Upload/Archive: `SCH-001`, `SCH-002` (`documents.upload`, `documents.archive`).
- **Breadcrumbs**: `Dashboard / School Administration / School Documents`
- **Primary / Secondary Actions**: Primary: `Upload Document`; Secondary: `Filter Expiring`.
- **Search & Filters**: Search title/reference no; filter by `Document Category`, `Expiry Status` (`Valid`, `Expiring in 30d`, `Expired`, `Archived`).
- **Data Table Columns**: `Title`, `Category`, `Issuing Authority`, `Reference No`, `Expiry Date`, `Uploaded By`, `Status`, `Actions` (`Download Signed URL`, `Archive`).
- **Forms & Modals**: `School Document Upload Modal` (`Form 1.5`); Confirmation dialog on Archive.
- **Acceptance Criteria**: Only PDF/PNG/JPG allowed (`NFR-SEC-013`); downloads via short-lived signed URL (`FR-MT-011`) and logged.

### Page 7: Configuration History
- **URL Route**: `/app/school-admin/history` | **Purpose**: Immutable tenant-scoped change log of school profile, settings, departments, and status updates.
- **Authorized Roles & Permissions**: `SCH-001`, `SCH-002`, `SCH-037` (`audit.view`).
- **Breadcrumbs**: `Dashboard / School Administration / Configuration History`
- **Search & Filters**: Search actor/field; filter by `Date Range`, `Section` (`Profile`, `Settings`, `Department`, `Holiday`, `Platform Status`).
- **Data Table Columns**: `Timestamp`, `Actor`, `Role`, `Section`, `Action`, `Changed Fields Summary`, `Details` (`View Diff Drawer`).
- **Row / Bulk Actions**: Row: `Inspect Before/After Diff`; Secondary: `Export Audit Log` (`audit.export`, `SCH-001` only).
- **Acceptance Criteria**: Zero edit/delete controls exist; diff modal masks any sensitive tokens.

---

## 6. Form-Level Specifications (`MOD-01` — 5 Forms)

> Note: `Internal Field ID` values represent conceptual API/UI form contract names—not final database column definitions.

### Form 1.1: School Profile & Registration Form (`SCH_PROFILE_FORM`)

| Field Name | Internal Field ID | Input Type | Req/Opt | Default | Validation Rules | Allowed Values | Editable Roles | Sensitive Class | Error Message | Business Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| School Display Name | `schoolName` | Text | Required | From onboarding | Min 3, max 150 chars; trimmed | Printable UTF-8 text | `SCH-001`, `SCH-002` | Public/Tenant | "Enter a valid school name (3–150 chars)." | Reflects on headers, receipts & report cards. |
| Legal / Trust Name | `legalEntityName` | Text | Optional | `""` | Max 200 chars | Text | `SCH-001`, `SCH-002` | Internal | "Legal entity name cannot exceed 200 characters." | Used on formal certificates/invoices. |
| School Logo | `logoFile` | Image Upload | Optional | `null` | PNG/JPG/WebP <= 2 MB; sanitized; no SVG scripts | `.png`, `.jpg`, `.jpeg`, `.webp` | `SCH-001`, `SCH-002` | Tenant Asset | "Upload a PNG, JPG, or WebP logo under 2 MB." | Stored in private/CDN tenant path (`NFR-SEC-013`). |
| School Code | `schoolCode` | Read-only Text | System | Auto-generated | Platform-immutable | Alphanumeric (`SCH-XXXX`) | **None (Platform Only)** | Protected ID | "School code is system-managed and cannot be edited." | Never editable by school users. |
| Approval Status | `approvalStatus` | Read-only Badge | System | `PENDING_APPROVAL`/`APPROVED` | Platform-managed | `PENDING_APPROVAL`, `APPROVED`, `REJECTED` | **None (`PLT-001`/`002` only)** | Protected Status | "Approval status is controlled by Platform Admin." | Guarded on backend (`FR-SA-003`). |
| Operational Status | `operationalStatus` | Read-only Badge | System | `TRIAL`/`ACTIVE` | Platform/Billing-managed | `TRIAL`, `ACTIVE`, `GRACE`, `SUSPENDED`, `ARCHIVED` | **None (`PLT-001`/`002` only)** | Protected Status | "Operational status cannot be modified here." | Guarded on backend (`FR-SA-004`). |
| Primary Education Board | `primaryBoard` | Select | Required | From onboarding | Valid enum | `CBSE`, `ICSE`, `STATE`, `IB`, `IGCSE`, `OTHER` | `SCH-001`, `SCH-002` | Internal | "Select an affiliated education board." | Drives recommended grading templates. |
| Additional Boards | `secondaryBoards` | Multi-select | Optional | `[]` | Array of board enums | Board list | `SCH-001`, `SCH-002` | Internal | "Invalid board selection." | Supports multi-board institutions. |
| Affiliation Number | `affiliationNumber` | Text | Optional | `""` | Max 60 chars; alphanumeric + `-`/`/` | Alphanumeric | `SCH-001`, `SCH-002` | Official Metadata | "Enter a valid affiliation number." | Printed on TCs/report cards if present. |
| UDISE / Gov Reg Code | `udiseCode` | Text | Optional | `""` | Max 40 chars | Alphanumeric | `SCH-001`, `SCH-002` | Official Metadata | "Enter a valid UDISE/registration code." | Indian compliance readiness. |
| School Type | `schoolType` | Select | Required | `K12` | Valid enum | `PRE_PRIMARY`, `PRIMARY`, `SECONDARY`, `SENIOR_SECONDARY`, `K12`, `DAY_BOARDING`, `RESIDENTIAL` | `SCH-001`, `SCH-002` | Internal | "Select a valid school type." | Informs default class presets. |
| Establishment Year | `establishedYear` | Number | Optional | `null` | Integer `1800` .. `currentYear` | 4-digit year | `SCH-001`, `SCH-002` | Internal | "Enter an establishment year between 1800 and current year." | Displayed on school profile & about block. |
| Official Email | `contactEmail` | Email | Required | Owner email | Valid RFC email | Email format | `SCH-001`, `SCH-002` | Internal Contact | "Enter a valid institutional email address." | Used as reply-to on circulars. |
| Official Phone | `contactPhone` | Phone (E.164) | Required | Owner mobile | Valid E.164 (`+91...` default) | Phone | `SCH-001`, `SCH-002` | Internal Contact | "Enter a valid phone number with country code." | Printed on receipts/IDs. |
| Website URL | `websiteUrl` | URL | Optional | `""` | Valid `https://` or `http://` URL | URL | `SCH-001`, `SCH-002` | Public/Tenant | "Enter a valid URL starting with https:// or http://." | Optional footer link on PDFs. |
| Address Line 1 | `addressLine1` | Text | Required | From onboarding | Min 5, max 200 chars | Text | `SCH-001`, `SCH-002` | Internal | "Enter street address." | Main campus/HQ address. |
| City / State / Country / PIN | `city`, `state`, `countryCode`, `postalCode` | Text / Select | Required | `IN` defaults | Valid country ISO, state, 6-digit Indian PIN or postal format | ISO country + text | `SCH-001`, `SCH-002` | Internal | "Complete valid city, state, country, and postal code." | `countryCode` + `state` drives GST tax split (`FR-SUB-016`). |
| Principal Name & Contact | `principalName`, `principalEmail`, `principalPhone` | Text / Email / Phone | Optional | `""` | Valid email/phone if provided | Text/Email/Phone | `SCH-001`, `SCH-002` | Internal Contact | "Provide valid Principal contact details." | Syncs optionally with assigned `PRINCIPAL` user. |
| Management / Trust Representative | `managementContactName`, `managementContactEmail` | Text / Email | Optional | `""` | Valid email if provided | Text/Email | `SCH-001` | Internal Contact | "Provide valid management contact details." | Escalation & legal contact. |

### Form 1.2: Operational Settings Form (`SCH_SETTINGS_FORM`)

| Field Name | Internal Field ID | Input Type | Req/Opt | Default | Validation Rules | Allowed Values | Editable Roles | Sensitive Class | Error Message | Business Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Timezone | `timezone` | Select | Required | `Asia/Kolkata` | Valid IANA timezone | IANA list | `SCH-001`, `SCH-002` | Config | "Select a valid IANA timezone." | Governs cutoffs & timestamps (`FR-APP-030`). |
| Currency Code | `currencyCode` | Select | Required | `INR` | Valid ISO-4217 code | `INR`, `USD`, `AED`, `GBP`, `EUR`, etc. | `SCH-001` | Financial Config | "Select a supported currency." | Cannot silently switch after settled receipts exist without warning. |
| Date Format | `dateFormat` | Select | Required | `DD/MM/YYYY` | Valid format enum | `DD/MM/YYYY`, `MM/DD/YYYY`, `YYYY-MM-DD` | `SCH-001`, `SCH-002` | Config | "Select a valid date format." | Applied across UI & PDFs. |
| Working Days | `workingDays` | Multi-toggle | Required | `["MON","TUE","WED","THU","FRI","SAT"]` | Min 1 day selected | `MON`..`SUN` | `SCH-001`, `SCH-002` | Config | "Select at least one working day." | Governs Timetable (`MOD-06`) & Attendance (`MOD-11`). |
| Alternate Saturday Off Rule | `saturdayPolicy` | Select | Optional | `ALL_WORKING` | Valid enum (if `SAT` enabled) | `ALL_WORKING`, `SECOND_FOURTH_OFF`, `FIRST_THIRD_OFF`, `ODD_WORKING` | `SCH-001`, `SCH-002` | Config | "Select a valid Saturday rule." | Common Indian school calendar norm. |
| School Start Time | `dayStartTime` | Time (`HH:mm`) | Required | `08:00` | `00:00`–`23:59` | 24h time | `SCH-001`, `SCH-002` | Config | "Enter a valid start time." | Bounds Timetable period checks. |
| School End Time | `dayEndTime` | Time (`HH:mm`) | Required | `14:30` | Strictly `> dayStartTime` | 24h time | `SCH-001`, `SCH-002` | Config | "School end time must be after start time." | Prevents invalid period definitions. |

### Form 1.3: Department Form (`SCH_DEPARTMENT_FORM`)

| Field Name | Internal Field ID | Input Type | Req/Opt | Default | Validation Rules | Allowed Values | Editable Roles | Sensitive Class | Error Message | Business Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Department Code | `departmentCode` | Text | Required | `""` | Uppercase alphanumeric/dash 2–20 chars; unique per `schoolId` | `[A-Z0-9-]+` | `SCH-001`, `SCH-002` | Internal | "Department code must be unique (2–20 chars)." | Cannot collide within same school. |
| Department Name | `departmentName` | Text | Required | `""` | Min 2, max 100 chars | Text | `SCH-001`, `SCH-002` | Internal | "Enter a department name (2–100 chars)." | Used in staff & HOD scoping. |
| Category | `category` | Select | Required | `ACADEMIC` | Valid enum | `ACADEMIC`, `ADMINISTRATIVE`, `OPERATIONAL` | `SCH-001`, `SCH-002` | Internal | "Select department category." | Groups departments in reports. |
| Department Head | `headStaffId` | Searchable Select | Optional | `null` | Active staff in `schoolId` | Staff list | `SCH-001`, `SCH-002` | Internal | "Selected staff member is invalid or inactive." | Links with `SCH-007` (`DEPARTMENT_HEAD`). |
| Status | `status` | Select | Required | `ACTIVE` | Valid enum | `ACTIVE`, `ARCHIVED` | `SCH-001`, `SCH-002` | Internal | "Select valid status." | Archiving checks active mappings. |

### Form 1.4: Holiday Form (`SCH_HOLIDAY_FORM`)

| Field Name | Internal Field ID | Input Type | Req/Opt | Default | Validation Rules | Allowed Values | Editable Roles | Sensitive Class | Error Message | Business Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Holiday Name | `holidayName` | Text | Required | `""` | 2–120 chars | Text | `SCH-001`, `SCH-002` | Internal | "Enter holiday title." | Displayed on school calendar. |
| Start Date & End Date | `startDate`, `endDate` | Date Pickers | Required | Selected date | `endDate >= startDate`; inside active/target academic year | Valid ISO dates | `SCH-001`, `SCH-002` | Internal | "End date must be on or after start date." | Blocks routine attendance on covered days. |
| Holiday Type | `holidayType` | Select | Required | `SCHOOL_DECLARED` | Valid enum | `NATIONAL`, `REGIONAL`, `SCHOOL_DECLARED`, `VACATION` | `SCH-001`, `SCH-002` | Internal | "Select holiday type." | Color-coded pastel badge. |
| Applicable Branches | `branchIds` | Multi-select | Required | `["ALL"]` | Valid school branches or `ALL` | School branches | `SCH-001`, `SCH-002` | Internal | "Select at least one branch." | Supports regional branch holidays. |

### Form 1.5: School Compliance Document Form (`SCH_DOC_FORM`)

| Field Name | Internal Field ID | Input Type | Req/Opt | Default | Validation Rules | Allowed Values | Editable Roles | Sensitive Class | Error Message | Business Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Document Title | `title` | Text | Required | `""` | 3–150 chars | Text | `SCH-001`, `SCH-002` | Compliance | "Enter document title." | Indexed in document list. |
| Category | `docCategory` | Select | Required | `AFFILIATION` | Valid enum | `AFFILIATION`, `TRUST_DEED`, `NOC`, `SAFETY_CERT`, `TAX_DOC`, `OTHER` | `SCH-001`, `SCH-002` | Compliance | "Select document category." | Organizes compliance vault. |
| Reference Number | `referenceNumber` | Text | Optional | `""` | Max 80 chars | Alphanumeric | `SCH-001`, `SCH-002` | Sensitive Compliance | "Reference number too long." | Auditable metadata. |
| Expiry Date | `expiryDate` | Date | Optional | `null` | Valid date | Future/past date | `SCH-001`, `SCH-002` | Compliance | "Enter valid expiry date." | Triggers 30-day renewal alert. |
| Document File | `file` | File Upload | Required | `null` | PDF/PNG/JPG <= 10 MB; magic-byte checked | `.pdf`, `.png`, `.jpg`, `.jpeg` | `SCH-001`, `SCH-002` | Private Tenant File | "Upload a valid PDF/PNG/JPG under 10 MB." | Stored under `tenants/{schoolId}/school-docs/`. |

---

## 7. Conceptual Data Entities, Cross-Module Dependencies & Implementation Order

- **Conceptual Entities** *(conceptual only — not DB schema)*:
  - `SchoolProfile` (1:1 with Tenant Organization `schoolId`; holds legal identity, boards, contact, address, read-only platform status)
  - `SchoolOperationalSettings` (1:1 per `schoolId`; timezone, currency, working days, hours, Saturday rule)
  - `SchoolDepartment` (1:N per `schoolId`; code, name, category, optional `headStaffId`)
  - `SchoolHolidayRule` (1:N per `schoolId`; linked to `MOD-29` Events)
  - `SchoolComplianceDocument` (1:N per `schoolId`; private storage key + expiry)
  - `SchoolConfigHistory` (append-only audit entries scoped to `schoolId`).
- **Cross-Module Dependencies**:
  - **Upstream**: Onboarding (`FR-ONB-*`), Platform Super Admin (`FR-SA-003`/`004`), Subscriptions (`FR-BIL-001`).
  - **Downstream Consuming `MOD-01`**: `MOD-02` Multi-Branch, `MOD-03` Academic Years, `MOD-07` Admissions, `MOD-08` Students, `MOD-10` Teachers/Staff, `MOD-11` Attendance (working days/holidays), `MOD-06` Timetable (working hours), `MOD-14`/`15` Exams & Report Cards (board & school logo/header), `MOD-17` Fees (currency & receipt header), `MOD-31` Reports, `MOD-39`/`41` Parent & Student Portals (school branding & calendar).
  - **Recommended Order**: **1st module implemented** right after Tenant/Auth/RBAC foundation.

---

## 8. Edge Cases, Test Scenarios & MVP Classification

- **Key Edge Cases**: Attempted tampering of `approvalStatus`/`schoolCode` via API; changing currency after paid fee receipts exist (blocked with warning); archiving a department still assigned to active teachers; holiday added on a date that already has marked attendance (prompts reconciliation notice).
- **Acceptance Test Scenarios**:
  - `TC-MOD01-001` *(Positive)*: `SCHOOL_OWNER` updates school address & working hours -> succeeds `200`, cache invalidated, audit diff recorded.
  - `TC-MOD01-002` *(Negative)*: `SCHOOL_ADMIN` sends `{"approvalStatus": "APPROVED", "schoolCode": "HACK"}` in profile PATCH -> rejected `403`/`400` and platform fields remain unchanged.
  - `TC-MOD01-003` *(Negative)*: `PRINCIPAL` (`school.view` only) sends `PATCH /school-admin/settings` -> returns `403 Forbidden`.
  - `TC-MOD01-004` *(Negative)*: School A Owner requests `/school-admin/documents/{schoolB_docId}/download` -> returns `403`/`404`.
- **MVP Classification**:
  - **Must Have (MVP 1.0)**: School Profile, Protected Status View, Board & Affiliation, Working Days/Hours, Holidays Baseline, Configuration Audit History.
  - **Should Have (Release 1.1)**: School Departments (`MOD01-FR-008`) and Compliance Document Vault with expiry reminders (`MOD01-FR-009`).
