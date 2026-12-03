# Module Specification: MOD-07 — Admissions

**Module Identifier**: `MOD-07`  
**Module Name**: Admissions  
**SRS Traceability**: `FR-ADM-001`, `FR-STU-001`, `FR-PAR-001`, `FR-SUB-005`, `BR-001`, `BR-017`, `NFR-SEC-017`, `NFR-SEC-020`, `NFR-SEC-023`  
**RBAC Traceability**: `SCH-001` (`SCHOOL_OWNER`), `SCH-002` (`SCHOOL_ADMIN`), `SCH-003` (`BRANCH_ADMIN`), `SCH-004` (`PRINCIPAL`), `SCH-013` (`ADMISSION_MANAGER`), `SCH-014` (`ADMISSION_EXECUTIVE`), `SCH-034` (`RECEPTIONIST` enquiry capture), `SCH-017` (Application fee view if enabled)  
**Phase**: Phase 1.5.2 — Admissions and Student Management  
**Last Updated**: 2026-12-03

---

## 1. Module Purpose & Business Objectives

- **Purpose**: Manages the complete prospective student admission pipeline—from initial enquiry and follow-ups through online/offline application intake, lawful document & eligibility verification, optional compliant screening/appointments, waitlist/seat reservation, approval, and atomic conversion into an enrolled `MOD-08` Student record with `MOD-09` Parent/Guardian links and `MOD-17` initial fee obligations.
- **Business Objectives**:
  1. Provide a transparent, conversion-tracked admissions funnel across branches, classes, and academic years.
  2. Enforce seat-capacity limits (`MOD-04`), subscription `maxStudents` quota (`FR-SUB-005`), and duplicate application/enrollment prevention.
  3. Uphold child-data minimization: **Aadhaar or other government IDs must never be mandatory** unless a verified lawful requirement applies, and all applicant documents live in private tenant storage (`tenants/{schoolId}/admissions/...`).

---

## 2. Functional & Non-Functional Requirements

### 2.1 Functional Requirements (`MOD07-FR-*`)

| Req ID | Requirement Name | Description & Expected Behaviour | SRS / RBAC Ref | Priority |
| :--- | :--- | :--- | :--- | :--- |
| **MOD07-FR-001** | **Admission Dashboard & Analytics** | Displays 12 real-time KPIs & widgets: Total Enquiries, New Applications, Pending Applications, Under Review, Approved, Rejected, Confirmed Admissions, Available Seats, Class-wise Admission Statistics (Recharts bar/stacked chart), Conversion Rate %, Recent Enquiries, and Upcoming Appointments. | `FR-ADM-001`, `FR-RPT-001` | Must Have |
| **MOD07-FR-002** | **Admission Enquiries & Follow-Up Tracking** | Captures walk-in/phone/web enquiries (`enquirySource`, student/parent names, phone/email, requested class, academic year, preferred branch, follow-up date, executive assignment, notes), maintains immutable follow-up history log, and converts enquiry into an Application without re-typing data. | `FR-ADM-001`, `FR-FRO-001` | Must Have |
| **MOD07-FR-003** | **Online & Offline Admission Applications** | Supports staff-entered offline applications and public/parent-submitted online applications (where school enables online portal), issuing sequential school/branch-scoped `applicationNumber`, capturing personal/DOB/previous-school/guardian/address/emergency/sibling details, optional application fee via `MOD-17`/`18`, and public-safe application status tracking. | `FR-ADM-001`, `NFR-SEC-017` | Must Have |
| **MOD07-FR-004** | **Lawful Data Minimization & Consent** | Marks Aadhaar/Government ID strictly **optional** by default; collects only necessary applicant details and records explicit versioned parental/guardian consent (`NFR-SEC-020`, `NFR-SEC-023`) for processing minor applicant data. | `NFR-SEC-017`, `NFR-SEC-020`, `NFR-SEC-023` | Must Have |
| **MOD07-FR-005** | **Admission Review, Verification & Appointments** | Supports document verification checklist, age/class eligibility validation, optional compliant appointment/interaction scheduling (configurable per Indian RTE/board norms—disabled for restricted primary-grade screening by school policy), status workflow (`APPLIED -> UNDER_REVIEW -> VERIFIED -> APPROVED / WAITLISTED / REJECTED`), and seat reservation holds. | `FR-ADM-001`, `APPR-001` | Must Have |
| **MOD07-FR-006** | **Waiting List & Seat Capacity Control** | Compares confirmed + reserved seats against `MOD-04` class/section capacity; prevents confirming enrollment over hard capacity (unless authorized capacity override) and supports ordered Waiting List promotion when seats free up. | `FR-CLS-001`, `FR-ADM-001` | Should Have |
| **MOD07-FR-007** | **Atomic Student Enrollment Conversion & Rollback** | Converts an `APPROVED` application into: (1) `MOD-08` Student with unique Admission Number (`BR-001`), (2) `MOD-04` Class/Section/Academic Year allocation, (3) `MOD-09` Parent/Guardian links & invite triggers, (4) `MOD-17` initial admission/tuition fee obligation (if configured), and (5) `MOD-30` confirmation notice. Wrapped in an idempotent transaction with full rollback/compensation on failure—never creating duplicate students or duplicate fee invoices. | `FR-ADM-001`, `BR-001`, `NFR-REL-001` | Must Have |
| **MOD07-FR-008** | **Admission Cancellation & Mid-Year Intake** | Allows authorized cancellation of a confirmed/reserved admission prior to attendance start (releasing seat & triggering `MOD-17` refund request `APPR-008` if fees paid) and supports mid-year admission with effective enrollment date (`startDate` gating prior attendance). | `BR-009`, `BR-011` | Must Have |
| **MOD07-FR-009** | **Enquiry & Application Bulk Import / Export** | Supports dry-run validated CSV/Excel enquiry/applicant import (`BR-017`) and audited funnel/application exports (`admissions.export`). | `FR-APP-016`/`017`, `BR-017` | Should Have |

### 2.2 Non-Functional Requirements (`MOD07-NFR-*`)

| Req ID | Requirement | Target / Constraint | SRS Ref |
| :--- | :--- | :--- | :--- |
| **MOD07-NFR-001** | Enrollment Idempotency & Concurrency | Row-level seat capacity lock + unique `applicationId` constraint on `Student` conversion prevents double-enrollment on concurrent clicks or retries. | `NFR-REL-001`, `NFR-DB-001` |
| **MOD07-NFR-002** | Applicant Document & Public Form Security | Online admission endpoints enforce rate-limiting, CAPTCHA/honeypot, private storage (`tenants/{schoolId}/admissions/`), and non-enumerating status tracking (application no + DOB/OTP). | `NFR-SEC-012`/`013` |

---

## 3. Authorized Roles & Permission Identifiers

- `admissions.view` — `SCH-001`..`004`, `SCH-013`, `SCH-014`, `SCH-034` (enquiries only)
- `admissions.create` — `SCH-001`..`003`, `SCH-013`, `SCH-014`, `SCH-034` (enquiry creation)
- `admissions.update` — `SCH-001`..`003`, `SCH-013`, `SCH-014`
- `admissions.approve` — `SCH-001`..`004`, `SCH-013` (if delegated; `SCH-014` and `SCH-034` strictly denied)
- `admissions.import`, `admissions.export` — `SCH-001`..`004`, `SCH-013`
- `students.create`, `parents.create` — Invoked atomically during enrollment conversion (`MOD07-FR-007`) by `SCH-001`..`003`, `SCH-013` (if authorized).

---

## 4. Sidebar Menu Structure & Proposed Routes

```text
Admissions (Sidebar Group)
├── Admissions Dashboard   -> /app/admissions
├── Enquiries              -> /app/admissions/enquiries
├── Applications           -> /app/admissions/applications
├── New Application        -> /app/admissions/applications/new
├── Review & Screening     -> /app/admissions/applications/[applicationId]
├── Waiting List           -> /app/admissions/waitlist
└── Public Application     -> /apply/[schoolSlug] (optional public online form + /apply/[schoolSlug]/track)
```

---

## 5. Page-Level Specifications (`MOD-07` — 6 Pages)

### Page 1: Admissions Dashboard
- **URL Route**: `/app/admissions` | **Purpose**: Executive and operational command view of enquiries, applications, seat availability, conversion rate, and scheduled appointments.
- **Authorized Roles & Permissions**: `SCH-001`..`004`, `SCH-013`, `SCH-014` (`admissions.view`).
- **Breadcrumbs**: `Dashboard / Admissions`
- **Page Header**: Title `Admissions Overview`, Active Cycle/Year + Branch selector badges.
- **Primary / Secondary Actions**: Primary: `+ New Application` (`admissions.create`), `+ Add Enquiry`; Secondary: `Import Enquiries` (`admissions.import`), `Export Report` (`admissions.export`).
- **Dashboard Statistics Cards (8 + 2 Lists + 1 Chart)**:
  - Cards: `Total Enquiries`, `New Applications`, `Pending Applications`, `Under Review`, `Approved`, `Rejected`, `Confirmed Admissions`, `Available Seats`, `Conversion Rate (%)`.
  - Chart: Recharts grouped bar chart (`Class-wise Enquiries vs. Applications vs. Confirmed vs. Seat Capacity`).
  - Lists: `Recent Enquiries` (last 5 with quick follow-up) & `Upcoming Admission Appointments` (today/next 7 days).
- **States**: Skeleton cards/chart; soft-pastel empty state `"Start your admission cycle"` with `+ Add Enquiry`; `403` screen for unauthorized roles; error boundary with Retry + Correlation ID.
- **Mobile Layout**: 2-column compact KPI grid, swipeable chart card, stacked enquiry/appointment cards.
- **Acceptance Criteria**: Branch-scoped user sees strictly assigned branch metrics; conversion rate excludes cancelled/spam enquiries accurately.

### Page 2: Admission Enquiries
- **URL Route**: `/app/admissions/enquiries` | **Purpose**: Manage walk-in/phone/online enquiries, follow-up reminders, notes, and 1-click conversion into an Application.
- **Authorized Roles & Permissions**: `SCH-001`..`004`, `SCH-013`, `SCH-014`, `SCH-034` (`admissions.view` / `admissions.create`).
- **Breadcrumbs**: `Dashboard / Admissions / Enquiries`
- **Primary / Secondary Actions**: Primary: `+ Add Enquiry`; Secondary: `Import Enquiries CSV`, `Export Enquiries` (`admissions.export`).
- **Search & Filters**: Search student name/parent name/phone/enquiry ID; filter by `Source`, `Requested Class`, `Academic Year`, `Preferred Branch`, `Enquiry Status` (`NEW`, `FOLLOW_UP`, `CONVERTED`, `CLOSED_LOST`), `Assigned Executive`, `Follow-up Due Date`.
- **Data Table Columns**: `Enquiry ID`, `Student Name`, `Parent & Masked Phone`, `Requested Class`, `Branch`, `Source`, `Follow-Up Date`, `Assigned To`, `Status Pill`, `Actions` (`View / Log Follow-up`, `Edit`, `Convert to Application`, `Close`).
- **Bulk Actions**: `Assign Executive`, `Export Selected` (`admissions.export`).
- **Forms & Modals**: `Enquiry Form Modal` (`Form 7.1`), `Follow-Up Timeline Drawer`, `Confirm Convert to Application`.
- **Acceptance Criteria**: Converting an enquiry once marks status `CONVERTED` and prevents duplicate conversion into two applications.

### Page 3: Admission Applications Directory
- **URL Route**: `/app/admissions/applications` | **Purpose**: Filterable master table of online & offline applications across statuses with quick review and waitlist actions.
- **Authorized Roles & Permissions**: `SCH-001`..`004`, `SCH-013`, `SCH-014` (`admissions.view`).
- **Breadcrumbs**: `Dashboard / Admissions / Applications`
- **Primary / Secondary Actions**: Primary: `+ New Application`; Secondary: `Waiting List`, `Export Applications` (`admissions.export`).
- **Search & Filters**: Search `Application No`, student/parent name, phone; filter by `Mode` (`ONLINE`, `OFFLINE`), `Status` (`DRAFT`, `APPLIED`, `UNDER_REVIEW`, `VERIFIED`, `WAITLISTED`, `APPROVED`, `CONFIRMED`, `REJECTED`, `CANCELLED`), `Class`, `Branch`, `Academic Year`, `Fee Status`.
- **Data Table Columns**: `App No`, `Mode`, `Applicant Name`, `DOB / Age`, `Requested Class`, `Branch`, `Parent Contact`, `Docs Status`, `App Fee`, `Status Pill`, `Actions` (`Review`, `Edit`, `Approve/Waitlist/Reject`, `Convert & Enroll`, `Cancel`).
- **Pagination & Sorting**: Server-paginated (`10`/`25`/`50`/`100`); sortable by `App No`, `Submitted Date`, `Applicant Name`, `Status`.
- **Acceptance Criteria**: `SCH-014` sees `Approve`/`Reject` actions disabled & API blocked `403`.

### Page 4: Multi-Step Admission Application Form (Offline & Online)
- **URL Route**: `/app/admissions/applications/new` (and `/apply/[schoolSlug]`) | **Purpose**: Guided 5-step wizard (`1. Academic & Branch -> 2. Student Personal & Previous School -> 3. Parents, Guardians, Address & Emergency -> 4. Sibling & Documents -> 5. Consent, Fee & Submit`) with draft save.
- **Authorized Roles & Permissions**: Internal: `admissions.create`/`update`; Public: enabled school online application form (`FR-ADM-001`).
- **Breadcrumbs**: `Dashboard / Admissions / Applications / New Application`
- **Forms & Modals**: `Admission Application Multi-Step Form` (`Form 7.2`) with dependent dropdowns (`Branch -> Academic Year -> Class -> Optional Section`).
- **Mobile Layout**: Vertical step indicator, collapsible step summary, auto-saved draft notice.
- **Acceptance Criteria**: Aadhaar/Gov ID field explicitly optional; consent checkbox mandatory before submission; duplicate `(schoolId, academicYearId, studentName, DOB, parentPhone)` warns/prevents duplicate active application.

### Page 5: Admission Review, Verification & Enrollment Conversion
- **URL Route**: `/app/admissions/applications/[applicationId]` | **Purpose**: Complete review workspace for document verification, age/eligibility check, interview/appointment scheduling, approval/rejection/waitlist decision, seat reservation, and atomic **Convert & Enroll** action.
- **Authorized Roles & Permissions**: View/Verify Docs: `SCH-001`..`004`, `SCH-013`, `SCH-014`; Approve/Reject/Enroll: `SCH-001`..`004`, `SCH-013` (`admissions.approve` + `students.create`).
- **Breadcrumbs**: `Dashboard / Admissions / Applications / [Application No]`
- **Widgets & Actions**: Document verification checklist (private signed preview), Seat Availability badge (`Class V-A: 4 seats left`), Interview scheduler modal (`Form 7.3`), Action Bar (`Mark Verified`, `Hold Seat / Reserve`, `Move to Waitlist`, `Approve`, `Reject`, `Convert & Enroll Student`, `Cancel Admission`).
- **Confirmation Dialogs**: `Confirm Enrollment Conversion` (shows target Class/Section, auto-generated Admission Number preview, Parent link/new-parent indicator, and initial Fee Obligation summary); `Confirm Cancellation` (prompts reason + refund flag).
- **Acceptance Criteria**: Failed fee/student step rolls back cleanly with zero partial student or orphan invoice; double-click enrollment returns idempotent single student record.

### Page 6: Waiting List & Public Application Tracker
- **URL Route**: `/app/admissions/waitlist` & `/apply/[schoolSlug]/track` | **Purpose**: Manage prioritized waitlisted applications per class/branch, promote to seat offer when vacancy opens; allow parents to track application status safely using `applicationNumber` + DOB/OTP verification.
- **Acceptance Criteria**: Public tracker returns only non-sensitive status stage (never exposes internal review notes or other applicants).

---

## 6. Form-Level Specifications (`MOD-07` — 3 Major Forms)

### Form 7.1: Admission Enquiry Form (`ADM_ENQUIRY_FORM`)

| Field Name | Internal Field ID | Input Type | Req/Opt | Default | Validation Rules | Allowed Values | Editable Roles | Sensitive Class | Error Message | Business Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Preferred Branch | `preferredBranchId` | Select | Required | Active branch | Active school branch | User's branches | `001`..`003`, `013`, `014`, `034` | Scope | "Select preferred branch." | Filters requested classes. |
| Academic Year | `targetAcademicYearId` | Select | Required | Active/Upcoming year | `ACTIVE` or `UPCOMING` year | Open/upcoming years | `001`..`003`, `013`, `014`, `034` | Scope | "Select target academic year." | Dependent on branch. |
| Requested Class | `requestedClassId` | Select | Required | `null` | Active class in selected `(branch, year)` | Classes in year | `001`..`003`, `013`, `014`, `034` | Academic | "Select requested class." | Dependent on year & branch. |
| Student Name | `studentName` | Text | Required | `""` | 2–120 chars | UTF-8 text | `001`..`003`, `013`, `014`, `034` | Child PII | "Enter student full name." | Masked in public logs. |
| Parent / Guardian Name | `parentName` | Text | Required | `""` | 2–120 chars | UTF-8 text | `001`..`003`, `013`, `014`, `034` | Parent PII | "Enter parent/guardian name." | — |
| Contact Mobile | `contactPhone` | Phone (E.164) | Required | `+91` | Valid E.164 phone | Phone | `001`..`003`, `013`, `014`, `034` | Parent PII | "Enter a valid mobile number." | Used for duplicate warning. |
| Email Address | `contactEmail` | Email | Optional | `""` | Valid RFC email if present | Email | `001`..`003`, `013`, `014`, `034` | Parent PII | "Enter a valid email address." | Used for application link. |
| Enquiry Source | `enquirySource` | Select | Required | `WALK_IN` | Valid enum | `WALK_IN`, `PHONE`, `WEBSITE`, `REFERRAL`, `SOCIAL_MEDIA`, `CAMPAIGN`, `OTHER` | `001`..`003`, `013`, `014`, `034` | Marketing | "Select enquiry source." | Feeds funnel analytics. |
| Enquiry Date & Follow-Up Date | `enquiryDate`, `nextFollowUpDate` | Dates | Req / Opt | Today / `+3d` | `nextFollowUpDate >= enquiryDate` | ISO dates | `001`..`003`, `013`, `014`, `034` | Workflow | "Follow-up date cannot precede enquiry date." | Triggers executive reminder. |
| Assigned Executive | `assignedStaffId` | Select | Optional | Creator (if exec) | Active branch admission staff | Admission staff | `001`..`003`, `013` | Workflow | "Invalid executive selection." | — |
| Notes | `notes` | Textarea | Optional | `""` | Max 1000 chars | Text | `001`..`003`, `013`, `014`, `034` | Internal | "Notes max 1000 characters." | Appended to follow-up log. |

### Form 7.2: Admission Application Form (`ADM_APPLICATION_FORM`)

| Field Name | Internal Field ID | Input Type | Req/Opt | Default | Validation Rules | Allowed Values | Editable Roles | Sensitive Class | Error Message | Business Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Application Mode & No | `submissionMode`, `applicationNumber` | System / Read-only | System | `OFFLINE` / Auto | Unique per `schoolId` | `ONLINE`, `OFFLINE` | System | Protected ID | — | Auto-generated prefix (`APP-2026-0001`). |
| Branch, Year & Class | `branchId`, `academicYearId`, `requestedClassId`, `preferredSectionId` | Dependent Selects | Req (Section Opt) | Active context | Valid branch -> year -> class -> optional section | Branch/Year/Class | Applicant (online) / `001`..`003`, `013`, `014` | Scope | "Select valid branch, year, and class." | Checks class age/seat availability. |
| Student Full Name | `firstName`, `middleName`, `lastName` | Text | First Req | `""` | First 1–60 chars; Last 0–60 chars | UTF-8 text | Same as above | Child PII | "Enter student first name." | Transferred to `MOD-08`. |
| Date of Birth & Gender | `dateOfBirth`, `gender` | Date / Select | Required | `null` | Past date; age 2–22 checked against configurable class age rule (warn/block) | `MALE`, `FEMALE`, `OTHER`, `PREFER_NOT_TO_SAY` | Same as above | Child PII | "Enter valid date of birth within eligible range." | Eligibility check configurable per board. |
| Nationality / Category / Mother Tongue | `nationality`, `socialCategory`, `motherTongue` | Select / Text | Optional | `Indian` / `null` | Configurable optional fields (never mandatory unless school policy legally requires) | Enum / Text | Same as above | Sensitive PII | "Invalid selection." | Data minimization rule (`MOD07-FR-004`). |
| Gov ID / Aadhaar Number | `governmentIdNumber` | Masked Text | **Strictly Optional** | `""` | Never mandatory by default; masked & encrypted if entered (`XXXX-XXXX-1234`) | Optional ID string | `001`..`003`, `013` | Restricted PII | "Government ID format invalid." | Prohibited from mandatory enforcement without verified lawful basis. |
| Previous School & Last Grade | `previousSchoolName`, `previousClass`, `tcNumber` | Text | Optional (Req if Class >1 per config) | `""` | Max 150 chars | Text | Applicant / `001`..`003`, `013`, `014` | Academic History | "Enter previous school details." | TC verified during review. |
| Primary Parent & Guardian Info | `guardians[]` (`relation`, `fullName`, `phone`, `email`, `isPrimary`, `isFeePayer`) | Repeater | Min 1 Required | 1 row | Valid E.164 phone; valid email if portal invite wanted | `FATHER`, `MOTHER`, `LEGAL_GUARDIAN`, `OTHER` | Applicant / `001`..`003`, `013`, `014` | Parent PII | "Provide at least one parent/guardian with valid phone." | Links/creates `MOD-09` records. |
| Residential Address | `addressLine1`, `city`, `state`, `countryCode`, `postalCode` | Text / Select | Required | School state/IN | Min 5 chars street; valid postal | Text / ISO | Applicant / `001`..`003`, `013`, `014` | PII | "Complete residential address." | Used for transport & billing. |
| Emergency Contact | `emergencyContactName`, `emergencyContactPhone`, `emergencyRelation` | Text / Phone | Required | Primary parent | Valid E.164 phone | Text / Phone | Applicant / `001`..`003`, `013`, `014` | Sensitive Contact | "Provide emergency contact name and phone." | Shown to authorized staff only. |
| Sibling Currently in School? | `hasSiblingInSchool`, `siblingAdmissionNo` | Switch + Conditional Lookup | Optional | `false` | Conditional: if `true`, verify admission no in `schoolId` (or manual review flag) | Valid student ref | Applicant / `001`..`003`, `013`, `014` | Family Link | "Sibling admission number not found in school." | Auto-links sibling family (`MOD-09`). |
| Applicant Documents | `documents[]` (`docType`, `file`) | Multi-upload | Configurable Opt/Req | `[]` | PDF/PNG/JPG <= 5 MB; magic-byte validated; private S3 | Birth Cert, Prev Marksheet, TC, Photo | Applicant / `001`..`003`, `013`, `014` | Private Child Docs | "Upload valid PDF/image under 5 MB." | Stored under `tenants/{schoolId}/admissions/`. |
| Application Fee Payment | `applicationFeeMode`, `paymentRef` | Conditional | Optional (if school charges app fee) | `NONE` | Online via `MOD-18` or offline ref | `ONLINE`, `CASH`, `UPI`, `WAIVED` | `001`..`003`, `013`, `017` | Financial | "Complete or waive application fee before submission." | Idempotent payment tracking (`BR-013`). |
| Parental Privacy Consent | `privacyConsentAccepted` | Checkbox | Required | `false` | Must be `true` to submit | Boolean | Applicant / Parent | Legal Consent | "Parental/guardian consent is required to submit." | Timestamped & versioned (`NFR-SEC-020`). |

### Form 7.3: Admission Review & Enrollment Decision Form (`ADM_REVIEW_ENROLL_FORM`)

| Field Name | Internal Field ID | Input Type | Req/Opt | Default | Validation Rules | Allowed Values | Editable Roles | Sensitive Class | Error Message | Business Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Document Verification Status | `docVerificationStatus` | Checklist | Required for Approval | `PENDING` | All mandatory school-configured docs verified or waived with note | `PENDING`, `PARTIAL`, `VERIFIED`, `WAIVED` | `001`..`004`, `013`, `014` | Compliance | "Complete document verification before confirming admission." | Audit logged. |
| Appointment / Interaction Slot | `appointmentAt`, `interviewerStaffId` | DateTime + Select | Optional | `null` | Future working slot; compliant with board policy | Valid datetime | `001`..`004`, `013`, `014` | Schedule | "Select valid working-hour slot." | Optional per Indian RTE norms. |
| Decision Action | `decision` | Radio / Action | Required | `null` | Valid state transition (`APPR-001`) | `VERIFY`, `RESERVE_SEAT`, `WAITLIST`, `APPROVE`, `REJECT`, `CANCEL` | `001`..`004`, `013` | Workflow | "Select a valid review decision." | `SCH-014` blocked from `APPROVE`/`REJECT`. |
| Allocated Section (on Enroll) | `allocatedSectionId` | Select | Required on Enroll | Requested section | Active section in `requestedClassId` with `availableSeats > 0` (or authorized override) | Class sections | `001`..`003`, `013` | Academic Scope | "Selected section is full." | Locks seat transactionally. |
| Admission Number | `admissionNumber` | Auto/Editable Text | Required on Enroll | Auto-generated | Unique within school/branch scope (`BR-001`) | Alphanumeric | `001`..`003`, `013` | Protected ID | "Admission number already exists." | Cannot duplicate existing student. |
| Initial Fee Plan | `feePlanId` | Select | Optional (Req if Fees active) | Class default fee plan | Active fee structure for `(branch, year, class)` | Fee structures | `001`..`003`, `013`, `017` | Financial | "Select valid fee plan." | Triggers `MOD-17` ledger creation once. |
| Decision / Rejection Reason | `decisionReason` | Textarea | Req on Reject/Cancel/Override | `""` | Min 5, max 500 chars when required | Text | `001`..`004`, `013` | Audit | "Provide a reason for rejection/cancellation." | Audited (`BR-016`). |

---

## 7. Cross-Module Dependencies, Business Rules & Failure Recovery

- **Dependencies**:
  - **Upstream**: `MOD-01` (Board/Settings), `MOD-02` (Branches), `MOD-03` (Academic Years), `MOD-04` (Classes/Sections/Seat Capacity), `MOD-32` (Private Doc Storage), `MOD-36` (RBAC), `MOD-33` (Subscription `maxStudents` limit `FR-SUB-005`).
  - **Downstream**: `MOD-08` Students (atomic creation), `MOD-09` Parents/Guardians (linking/invites), `MOD-17`/`MOD-18` Fees/Online Payments (application fee & initial admission fee obligation), `MOD-26` Front Office (walk-in enquiries), `MOD-30` Notifications, `MOD-31` Reports.
- **Duplicate, Seat & Partial-Failure Recovery Rules**:
  1. **Duplicate Applications**: Warns/blocks creating a second active application matching `(schoolId, academicYearId, lower(studentName), dateOfBirth, normalizedParentPhone)`.
  2. **Seat Capacity & Waitlist**: Seat reservation holds a seat for configurable TTL (e.g., 7 days pending fee payment), expiring automatically back to pool if unpaid.
  3. **Partial Enrollment Failure Recovery**: Enrollment executes inside a single PostgreSQL transaction for `(Application -> CONFIRMED, Student create, Parent link, Enrollment create)`. If downstream Fee Obligation (`MOD-17`) or Notification (`MOD-30`) fails:
     - If Fee Obligation creation is configured as **strict atomic**, the entire DB transaction rolls back cleanly (`Application` stays `APPROVED`, zero partial Student created, clear Retry button shown).
     - Notification dispatch always runs asynchronously via BullMQ after transaction commit so email/SMS provider hiccups never break enrollment.

---

## 8. Edge Cases, Acceptance Criteria & MVP Classification

- **Edge Cases**: Mid-year admission (enrollment `effectiveDate` prevents marking student absent before admission date); subscription reaching `maxStudents` blocks `Convert & Enroll` cleanly with upgrade CTA without losing application data; duplicate sibling parent phone matches existing `MOD-09` Parent cleanly instead of creating duplicate parent login.
- **Test Scenarios**:
  - `TC-MOD07-001` *(Positive)*: `ADMISSION_MANAGER` verifies docs, approves, and clicks `Convert & Enroll` -> creates `MOD-08` Student, links `MOD-09` Parent, creates 1 `MOD-17` fee invoice, sends confirmation notification.
  - `TC-MOD07-002` *(Negative)*: Retrying `Convert & Enroll` twice concurrently on same `applicationId` -> second call rejected/idempotent `409 Already Enrolled`; zero duplicate student or fee invoice created.
  - `TC-MOD07-003` *(Negative)*: `ADMISSION_EXECUTIVE` (`SCH-014`) calls `POST /admissions/{id}/approve` -> returns `403 Forbidden`.
  - `TC-MOD07-004` *(Negative)*: Enrolling when `Class 1-A` is at `40/40` capacity or school is at `maxStudents` subscription cap -> blocked cleanly with actionable capacity/upgrade message.
  - `TC-MOD07-005` *(Negative)*: Submitting online application without Aadhaar works (`201 Created`); submitting without Parental Consent checkbox blocked (`400 Consent Required`).
- **MVP Classification**: **Must Have (MVP 1.0)** for Dashboard, Enquiries, Offline/Online Applications, Document Verification, Approval/Rejection, and Atomic Enrollment Conversion; **Should Have (Release 1.1)** for Waitlist auto-offers, Appointment Scheduler, and CSV Enquiry Import.
