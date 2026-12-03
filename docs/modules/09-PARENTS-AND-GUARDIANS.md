# Module Specification: MOD-09 — Parents and Guardians

**Module Identifier**: `MOD-09`  
**Module Name**: Parents and Guardians  
**SRS Traceability**: `FR-PAR-001`, `FR-AUTH-014`, `FR-AUTH-016`, `FR-AUTH-017`, `FR-DASH-013`, `NFR-SEC-017`, `NFR-SEC-020`, `NFR-SEC-023`  
**RBAC Traceability**: `SCH-001`..`SCH-004`, `SCH-008` (class parents read), `SCH-013` (create via enrollment), `SCH-016`..`018` (billing contact), `SCH-039` (`PARENT`), `SCH-040` (`GUARDIAN`)  
**Phase**: Phase 1.5.2 — Admissions and Student Management  
**Last Updated**: 2026-12-03

---

## 1. Module Purpose & Business Objectives

- **Purpose**: Manages parent and guardian profiles, verified multi-guardian and multi-child/sibling relationships, granular custody/pickup/fee-payer/portal permissions, controlled parent account invitation & activation (`FR-AUTH-014`), multi-child & multi-school switching, and the conceptual Parent Portal capability boundary.
- **Business Objectives**:
  1. Prevent unauthorized linking of students to parent/guardian accounts and respect legal custody/restricted-contact arrangements (**never assuming every biological parent automatically has unrestricted access**).
  2. Unify sibling families under a single verified parent identity without creating duplicate logins.
  3. Scope Parent Portal access strictly to verified linked children and explicitly authorized capabilities.

---

## 2. Functional & Non-Functional Requirements

### 2.1 Functional Requirements (`MOD09-FR-*`)

| Req ID | Requirement Name | Description & Expected Behaviour | SRS / RBAC Ref | Priority |
| :--- | :--- | :--- | :--- | :--- |
| **MOD09-FR-001** | **Parent & Guardian Directory** | Separate/filterable directory tabs for Parents and Guardians showing relationship types, masked contacts, account activation status, linked children count, and custody/restriction flags. | `FR-PAR-001` | Must Have |
| **MOD09-FR-002** | **Add & Edit Parent / Guardian Profiles** | Captures full name, relationship type, verified email/mobile, optional occupation (collected only where justified), address, emergency contact flag, and communication preferences (`SMS`, `Email`, `WhatsApp`, `Push`, `NFR-SEC-020`). | `FR-PAR-001`, `NFR-SEC-020` | Must Have |
| **MOD09-FR-003** | **Student Relationship & Custody Governance** | Supports N guardians per student and N children (siblings) per parent. Stores per-link flags: `isPrimaryContact`, `isLegalGuardian`, `isFeePayer`, `isPickupAuthorized`, `portalAccessLevel` (`FULL`, `READ_ONLY`, `CUSTODY_RESTRICTED`, `NONE`), and `relationshipVerifiedAt`. Explicitly enforces restricted custody/no-contact flags across Portal, Reception pickup (`MOD-26`/`27`), and notifications. | `FR-PAR-001`, `NFR-SEC-017` | Must Have |
| **MOD09-FR-004** | **Relationship Verification & Revocation** | Requires authorized admin verification (plus optional supporting custody/ID doc in `MOD-32`) before linking a new guardian to a student; supports immediate relationship removal/revocation (blocking portal & pickup access immediately while retaining historical fee receipts). | `FR-PAR-001`, `NFR-SEC-014` | Must Have |
| **MOD09-FR-005** | **Parent / Guardian Account Invitation & Lifecycle** | Sends time-limited activation invite (`FR-AUTH-014`, 72h configurable), verifies email + mobile OTP + student admission/DOB challenge, prevents duplicate accounts on normalized mobile/email, supports password recovery, account suspension/reactivation, and immediate session revocation. | `FR-AUTH-014`, `FR-AUTH-009` | Must Have |
| **MOD09-FR-006** | **Multi-Child & Multi-School Switching** | Allows activated parents with siblings in the same school to switch active child context (`Child Switcher`), and parents with children in multiple schools to switch active `schoolId` (`FR-AUTH-017`) without cross-school data bleed. | `FR-AUTH-016`/`017`, `FR-DASH-013` | Must Have |
| **MOD09-FR-007** | **Conceptual Parent Portal Access Boundary** | Defines authorized Parent Portal views (Child Dashboard, Attendance, Homework, Timetable, Exam Results `PUBLISHED` only, Report Cards, Fees, Online Payments, Receipts, Announcements, Calendar, Teacher Communication, Transport info, Leave Requests, Documents/Certificates, Notifications) gated strictly by `linkedStudentId` + `portalAccessLevel` + guardian flags. *(No portal UI built in Phase 1.5.2.)* | `FR-DASH-013`, `FR-PAR-001` | Must Have |

### 2.2 Non-Functional Requirements (`MOD09-NFR-*`)

| Req ID | Requirement | Target / Constraint | SRS Ref |
| :--- | :--- | :--- | :--- |
| **MOD09-NFR-001** | Custody & Link Enforcement | Every Parent Portal query and notification dispatch checks `link.status == ACTIVE && link.portalAccessLevel != CUSTODY_RESTRICTED && link.portalAccessLevel != NONE`. | `NFR-SEC-001`, `NFR-SEC-017` |
| **MOD09-NFR-002** | Duplicate Identity Prevention | Normalized email & E.164 phone lookup detects existing `User` / `ParentProfile` within `schoolId` (or cross-school membership) before creating duplicates. | `FR-AUTH-016` |

---

## 3. Authorized Roles & Permission Identifiers

- `parents.view` — `SCH-001`..`004`, `SCH-008` (assigned class parents only), `SCH-013`, `SCH-016`..`018` (billing contact)
- `parents.create`, `parents.update` — `SCH-001`..`003` (`SCH-013` create via enrollment)
- `parents.invite` — `SCH-001`..`003` (send/resend activation invites, suspend/revoke portal sessions)
- `portal.child.view`, `portal.fees.pay`, `portal.leave.request` — `SCH-039` (`PARENT`), `SCH-040` (`GUARDIAN` per link flags).

---

## 4. Sidebar Menu Structure & Proposed Routes

```text
Parents & Guardians (Sidebar Group)
├── Parents Directory        -> /app/parents
├── Guardians Directory      -> /app/parents/guardians
├── Add Parent / Guardian    -> /app/parents/new
├── Parent / Guardian Profile-> /app/parents/[parentId]
└── Parent Portal (Concept)  -> /parent/* (Dashboard, Attendance, Homework, Timetable, Results, Fees, Leaves, Notices, Transport, Docs)
```

---

## 5. Page-Level Specifications (`MOD-09` — 4 Admin Pages + Conceptual Portal Spec)

### Page 1: Parent & Guardian Directory
- **URL Route**: `/app/parents` (and `/app/parents/guardians` filtered view) | **Purpose**: Search, filter, and manage parents/guardians, account activation status, linked students, and custody flags.
- **Authorized Roles & Permissions**: `SCH-001`..`004`, `SCH-008` (own class), `SCH-016`..`018` (`parents.view`).
- **Breadcrumbs**: `Dashboard / Parents & Guardians`
- **Primary / Secondary Actions**: Primary: `+ Add Parent / Guardian` (`parents.create`); Secondary: `Bulk Send Activation Invites` (`parents.invite`), `Export Directory` (restricted to `SCH-001`, `SCH-002` only).
- **Statistics Cards (4)**: `Total Parents & Guardians` | `Activated Portal Accounts` | `Pending Invitations` | `Restricted Custody Alerts`.
- **Search & Filters**: Search name, masked phone, email, student admission no; filter by `Category` (`Parent`, `Legal Guardian`, `Emergency Contact`), `Portal Status` (`NOT_INVITED`, `INVITED`, `ACTIVE`, `SUSPENDED`), `Custody Restriction` (`Normal`, `Restricted`), `Branch` / `Class`.
- **Data Table Columns**: `Name`, `Type / Relation`, `Masked Phone & Email`, `Linked Students (Badges)`, `Primary / Fee Payer / Pickup Flags`, `Account Status Pill`, `Actions` (`View Profile`, `Edit`, `Send/Resend Invite`, `Suspend/Revoke Sessions`).
- **States**: Skeleton rows; soft-pastel empty state `"No parents linked yet"`; `403` for unauthorized roles.
- **Mobile Layout**: Parent summary cards with linked-child chips and 1-tap `View Profile` / `Send Invite`.
- **Acceptance Criteria**: Teacher (`SCH-008`) sees only parents of assigned class-section and cannot bulk export (`403`).

### Page 2: Add / Edit Parent or Guardian
- **URL Route**: `/app/parents/new` (and `/app/parents/[parentId]/edit`) | **Purpose**: Create/update parent or guardian profile, detect duplicate phone/email, and configure student relationships & custody permissions.
- **Authorized Roles & Permissions**: `SCH-001`..`003` (`parents.create` / `parents.update`).
- **Forms**: `Parent/Guardian Profile Form` (`Form 9.1`) + `Student Link & Custody Permissions Form` (`Form 9.2`).
- **Acceptance Criteria**: Entering an existing verified phone/email offers linking existing parent profile instead of failing or duplicating.

### Page 3: Parent / Guardian Profile & Student Relationships
- **URL Route**: `/app/parents/[parentId]` | **Purpose**: Unified profile showing contact/occupation, communication consent preferences, account activation & active sessions, linked students with granular flags (`Primary`, `Legal Guardian`, `Fee Payer`, `Pickup`, `Custody Restricted`), and link revocation controls.
- **Authorized Roles & Permissions**: `parents.view`; edits/revocations require `parents.update`/`parents.invite`.
- **Modals & Confirmation Dialogs**: `Link Student Modal` (`Form 9.2`), `Revoke Relationship Confirmation` (prevents removing the sole remaining primary guardian of an active student unless another is designated), `Suspend & Revoke Sessions Confirmation`.
- **Acceptance Criteria**: Marking a parent link `CUSTODY_RESTRICTED` immediately blocks portal access, notifications, and pickup authorization for that student.

### Page 4: Parent Account Activation Flow (Self-Service)
- **URL Route**: `/activate-parent` | **Purpose**: Secure activation via signed invite token -> OTP verification on registered mobile/email -> student admission number + DOB verification -> set strong password -> accept privacy/consent -> redirect to `/parent`.
- **Acceptance Criteria**: Expired/used invite returns `410 Invite Expired`; wrong student DOB mismatch locks activation token after 5 failed tries and alerts `SCHOOL_ADMIN`.

### Conceptual Parent Portal Access Surface (`/parent/*` — Spec Only, Not Implemented)
- **Routes**: `/parent` (Child Dashboard + Child Switcher + School Switcher), `/parent/attendance`, `/parent/homework`, `/parent/timetable`, `/parent/results`, `/parent/fees` & `/parent/receipts`, `/parent/communication`, `/parent/calendar`, `/parent/transport`, `/parent/leaves`, `/parent/documents`, `/parent/notifications`.
- **Gating Rules**: Every route verifies `linkedStudentId ∈ activeUser.verifiedActiveLinks`, enforces `CUSTODY_RESTRICTED`/`NONE` exclusion, hides `fees`/`pay` if `isFeePayer == false` & guardian flag disabled, and hides unpublished exam marks (`BR-007`).

---

## 6. Form-Level Specifications (`MOD-09` — 2 Major Forms)

### Form 9.1: Parent / Guardian Profile Form (`PAR_PROFILE_FORM`)

| Field Name | Internal Field ID | Input Type | Req/Opt | Default | Validation Rules | Allowed Values | Editable Roles | Sensitive Class | Error Message | Business Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Profile Type | `profileType` | Radio | Required | `PARENT` | Valid enum | `PARENT`, `GUARDIAN` | `001`..`003`, `013` | Classification | "Select Parent or Guardian." | Maps `SCH-039` vs `SCH-040`. |
| Full Name | `fullName` | Text | Required | `""` | 2–120 chars | UTF-8 text | `001`..`003`, `013` | Parent PII | "Enter full name." | — |
| Mobile Number | `mobilePhone` | Phone (E.164) | Required | `+91` | Valid E.164 phone; duplicate detection within `schoolId` | Phone | `001`..`003`, `013` | Parent PII | "Enter a valid mobile number." | Triggers OTP & duplicate match check. |
| Email Address | `email` | Email | Optional (Req for Email Invite) | `""` | Valid RFC email | Email | `001`..`003`, `013` | Parent PII | "Enter a valid email address." | Supports multi-school user linking. |
| Occupation | `occupation` | Text | **Optional** | `""` | Max 100 chars; collected only if school enables | Text | `001`..`003` | Optional PII | "Occupation max 100 characters." | Never mandatory (`FR-PAR-001` minimization). |
| Address | `addressLine1`, `city`, `state`, `postalCode` | Text / Select | Optional (Syncs with student) | Student addr | Valid postal if provided | Text | `001`..`003` | Parent PII | "Enter valid address details." | — |
| Emergency Contact Flag | `isEmergencyContact` | Switch | Required | `true` | Boolean | `true` / `false` | `001`..`003` | Safety | — | Exposed to authorized safety/transport roles. |
| Communication Preferences | `notifySms`, `notifyEmail`, `notifyWhatsapp`, `notifyPush` | Checkboxes | Required | `true` (mandatory safety/fee alerts note) | Boolean per channel (`NFR-SEC-020`) | Booleans | `001`..`003`, Self (`039`/`040`) | Consent | — | Respects opt-out for non-mandatory circulars. |

### Form 9.2: Student-Guardian Relationship & Custody Form (`PAR_STUDENT_LINK_FORM`)

| Field Name | Internal Field ID | Input Type | Req/Opt | Default | Validation Rules | Allowed Values | Editable Roles | Sensitive Class | Error Message | Business Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Target Student | `studentId` | Searchable Select | Required | Selected student | Active student in `schoolId`; not already linked to this `parentId` | School students | `001`..`003`, `013` | Child Link | "Student is already linked to this profile." | Prevents unauthorized self-linking. |
| Relationship Type | `relationshipType` | Select | Required | `FATHER` / `MOTHER` | Valid enum | `FATHER`, `MOTHER`, `LEGAL_GUARDIAN`, `GRANDPARENT`, `SIBLING_ADULT`, `LOCAL_GUARDIAN`, `OTHER` | `001`..`003`, `013` | Family Metadata | "Select relationship type." | — |
| Primary Contact? | `isPrimaryContact` | Switch | Required | `false` | At least 1 primary contact required per active student | Boolean | `001`..`003` | Safety | "Student must retain at least one primary contact." | Blocks removing sole primary contact. |
| Legal Guardian? | `isLegalGuardian` | Switch | Required | `true` for Parent | Boolean | Boolean | `001`..`003` | Legal/Custody | — | Governs consent & TC authority. |
| Fee Payer Authorized? | `isFeePayer` | Switch | Required | `true` for Parent | Boolean | Boolean | `001`..`003` | Financial Scope | — | Controls `portal.fees.pay` & fee visibility. |
| Pickup Authorized? | `isPickupAuthorized` | Switch | Required | `true` | Boolean (`false` if `CUSTODY_RESTRICTED`) | Boolean | `001`..`003` | Child Safety | "Pickup must be disabled when custody is restricted." | Checked by `MOD-26`/`MOD-27` gate/front office. |
| Portal Access Level | `portalAccessLevel` | Select | Required | `FULL` | Valid enum | `FULL`, `READ_ONLY`, `CUSTODY_RESTRICTED`, `NONE` | `001`..`003` | **Custody Security** | "Select valid access level." | `CUSTODY_RESTRICTED` blocks portal, pickup & notices immediately. |
| Verification Status & Notes | `isVerified`, `custodyNote` | Checkbox + Textarea | Req on Custody Override | `false` / `""` | Max 500 chars; hidden from restricted party | Boolean / Text | `001`..`003` | **Confidential** | "Provide verification details." | Custody notes visible strictly to `001`..`004`. |

---

## 7. Cross-Module Dependencies, Edge Cases & MVP Classification

- **Dependencies**: `MOD-07` Admissions (initial parent creation), `MOD-08` Students (linked records), `MOD-11` Attendance (absence notices & leave submission), `MOD-17`/`18` Fees/Payments (`isFeePayer`), `MOD-26`/`27` Front Office/Visitors (`isPickupAuthorized`), `MOD-30` Notifications (`communication preferences`), `MOD-32` Docs (custody/ID proof).
- **Key Edge Cases**: Divorced/custody-restricted biological parent (`portalAccessLevel = CUSTODY_RESTRICTED` -> blocked at login/portal/pickup/notifications immediately); removing sole remaining primary guardian blocked cleanly; parent with children in School A (active) and School B (suspended) can access School A normally while School B shows suspended notice.
- **Test Scenarios**:
  - `TC-MOD09-001` *(Positive)*: Parent with 2 siblings in Branch 1 activates account via OTP + Admission No/DOB -> switches between Child 1 and Child 2 cleanly.
  - `TC-MOD09-002` *(Negative)*: Parent A manipulates URL to `/parent/students/{otherFamilyChildId}` -> returns `403 Forbidden`.
  - `TC-MOD09-003` *(Negative)*: Biological parent flagged `CUSTODY_RESTRICTED` attempts login/portal access or pickup check -> portal blocked `403`, pickup flagged `RESTRICTED`, zero absence SMS sent to restricted number.
  - `TC-MOD09-004` *(Negative)*: Guardian with `isFeePayer = false` calls `/parent/fees/{childId}` -> returns `403 Forbidden`.
- **MVP Classification**: **Must Have (MVP 1.0)** for Directory, Multi-guardian/Sibling links, Custody restriction enforcement, Activation & Session revocation, and Multi-child/school switching; **Should Have (Release 1.1)** for fine-grained communication preference matrix & pickup QR pass hooks.
