# Requirements Specification

This page contains the functional, non-functional, usability, and logical database requirements of the StudyBank project.

---

# 1. Functional Requirements

## 1.1 User Management

### RF-01 — User registration

The system SHALL PROVIDE visitors WITH THE ABILITY TO register an account using a unique institutional email address ending in `@eafit.edu.co`.

### RF-02 — User login

The system SHALL PROVIDE registered users WITH THE ABILITY TO log in using their institutional email and password.

### RF-03 — User profile editing

The system SHALL PROVIDE authenticated users WITH THE ABILITY TO edit their profile information.

---

## 1.2 Study Materials

### RF-04 — Upload study material

The system SHALL PROVIDE authenticated users WITH THE ABILITY TO upload study material and associate it with the corresponding academic information.

### RF-05 — Search study materials

The system SHALL PROVIDE authenticated users WITH THE ABILITY TO search for study materials by keyword.

### RF-06 — Filter materials by subject

The system SHALL PROVIDE authenticated users WITH THE ABILITY TO filter study materials by subject or course.

### RF-07 — View study material details

The system SHALL PROVIDE authenticated users WITH THE ABILITY TO view the details of a selected study material.

### RF-08 — Download study materials

The system SHALL PROVIDE authenticated users WITH THE ABILITY TO download available study materials.

### Additional planned material requirements

The broader StudyBank product scope also includes the following requirements:

- Edit study material.
- Delete study material.
- Filter materials by university.
- Rate downloaded study materials.
- Display the highest-rated study materials.

These requirements may be scheduled for later iterations depending on the sprint scope.

---

## 1.3 Tutoring

### RF-09 — Register as a tutor

The system SHALL PROVIDE authenticated users WITH THE ABILITY TO register as tutors and select one or more subjects they are able to teach.

A newly created tutor profile SHALL remain pending until it is approved by an administrator.

### RF-10 — Search tutors

The system SHALL PROVIDE authenticated users WITH THE ABILITY TO search for approved tutors by subject.

Only tutor profiles with the approval status enabled SHALL be displayed in tutor search results.

### Additional planned tutoring requirements

The broader StudyBank product scope includes the following requirements:

- Configure tutor availability.
- View a tutor profile.
- Request a tutoring session.
- Select whether a tutoring session is virtual or in person.
- Accept or reject tutoring requests.
- Notify users when a tutoring request changes status.
- Rate tutoring sessions.
- Display the highest-rated tutors.

The tutoring request entity and its associated workflow are planned requirements and should not be considered implemented until their corresponding issues have been completed.

---

# 2. Non-Functional Requirements

## RNF-01 — Intuitive user interface

The system SHALL provide an intuitive and easy-to-use interface so that university students can use the platform without specialized training.

## RNF-02 — Responsive design

The system SHALL provide a responsive design that adapts to desktop and mobile devices.

## RNF-03 — Fast page loading

The system SHALL load the main platform pages and tutor search results within an acceptable response time under normal operating conditions.

## RNF-04 — Secure password storage

The system SHALL store user passwords securely using Django's password hashing mechanism.

Passwords SHALL NOT be stored as plain text.

## RNF-05 — Restricted access

The system SHALL restrict protected functionality to authenticated users.

Protected functionality includes, among others:

- Uploading study materials.
- Registering as a tutor.
- Searching for tutors.
- Requesting tutoring sessions when that functionality is implemented.

## RNF-06 — Browser compatibility

The system SHALL be compatible with recent versions of:

- Google Chrome.
- Microsoft Edge.
- Mozilla Firefox.

---

# 3. Usability Requirements

Usability requirements define measurable effectiveness, efficiency, and satisfaction criteria for university students accessing StudyBank through a web browser without prior training or documentation.

## UR-01 — Consistent navigation

The system SHALL provide the same navigation bar and footer across all pages.

A user who has visited one page SHALL be able to locate the Home, Materials, and Tutors sections from any other page without additional guidance.

**Verification:** A first-time user can navigate from any page to each of the three main sections in a single click.

## UR-02 — Registration completion time

The system SHALL allow a new visitor with no prior instructions to complete the user registration process in under two minutes.

**Verification:** Three test users unfamiliar with the system complete the registration process, measured from the moment the form loads until successful account creation.

## UR-03 — Material upload completion time

The system SHALL allow an authenticated user to upload a study material in under three minutes, including selecting the file and submitting the form.

**Verification:** Three test users complete the upload flow and the average completion time is measured.

## UR-04 — Clear form error feedback

The system SHALL display a specific field-level error message whenever a form submission fails validation.

Examples include:

- Invalid institutional email.
- Password mismatch.
- Missing required fields.
- Unsupported file type.

**Verification:** All validation errors tested in the registration, login, and material upload forms display a message associated with the field that failed.

## UR-05 — Responsive layout across devices

The system SHALL render its pages without horizontal scrolling or overlapping interface elements on viewport widths between 375 pixels and 1920 pixels.

**Verification:** Each page is manually tested using browser developer tools on at least two viewport sizes.

## UR-06 — Learnability of the tutoring flow

The system SHALL allow an authenticated user to locate a tutor by subject without external instructions, using only the navigation and labels provided on the screen.

When the tutoring request functionality is implemented, the same principle SHALL apply to submitting a tutoring request.

**Verification:** At least 80% of three test users complete the supported tutoring flow without assistance.

---

# 4. Logical Database Requirements

## DBR-01 — Unique institutional email

The system SHALL enforce uniqueness on the `User.email` field at the database level.

No two user accounts SHALL be created with the same institutional email address.

**Type of information:** User identity data.

**Integrity constraint:** Unique index on `User.email`.

## DBR-02 — University-Program hierarchy

The system SHALL store each `Program` with a foreign key reference to one `University`.

Each university MAY offer multiple programs.

**Data relationship:** One-to-many relationship from `University` to `Program`.

**Integrity constraint:** Each program must be associated with an existing university.

## DBR-03 — Material classification domain

The system SHALL restrict the `Material.file_type` field to a predefined set of values:

- Exam.
- Summary.
- Notes.
- Lab Report.

**Type of information:** Categorical metadata.

**Integrity constraint:** The selected value must belong to the supported file type enumeration.

## DBR-04 — Material-Course-University association

The system SHALL require every `Material` record to reference one `Course` and one `University`.

This association SHALL allow materials to be searched and filtered by academic subject and institution.

**Data relationships:**

- Many materials may belong to one course.
- Many materials may belong to one university.

**Access capability:** Foreign key fields support efficient filtering and retrieval.

## DBR-05 — Tutor profile uniqueness

The system SHALL allow a maximum of one `TutorProfile` for each `User`.

A user SHALL NOT be able to register as a tutor more than once.

**Data relationship:** One-to-one relationship from `User` to `TutorProfile`.

**Integrity constraint:** Unique one-to-one constraint on `TutorProfile.user`.

## DBR-06 — Tutor-Subject relationship

The system SHALL allow each tutor profile to be associated with one or more subjects.

A subject MAY be offered by multiple tutors.

**Data relationship:** Many-to-many relationship between `TutorProfile` and `Subject`.

## DBR-07 — Tutor approval status

The system SHALL store an approval status for every tutor profile.

Tutor profiles SHALL be created with approval disabled by default.

Only approved tutor profiles SHALL appear in tutor search results.

**Integrity constraint:** Boolean field `TutorProfile.is_approved`.

## DBR-08 — Uploaded file retention

The system SHALL retain uploaded study material files until they are explicitly removed by the uploader or by an administrator.

No automatic expiration or deletion policy applies in the current scope.

**Development storage:** Local filesystem.

**Production storage:** Cloudflare R2-compatible object storage when configured.

**Data retention rule:** A file remains available while its corresponding database record exists.

---

# 5. Requirement Status Clarification

This page documents the functional and quality requirements of StudyBank.

A requirement appearing on this page does not necessarily mean that it is already implemented.

Implementation status is tracked through:

- GitHub Issues.
- GitHub Projects.
- Pull Requests.
- Sprint planning and prioritization pages.

At the current stage, tutor registration and tutor search by subject are implemented, while the complete tutoring request workflow remains planned for a later iteration.