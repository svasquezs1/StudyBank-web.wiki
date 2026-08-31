# Requirements Specification

This page contains the functional, non-functional, usability, and logical database requirements of the StudyBank project.

---

# 1. Functional Requirements

## 1.1 User Management (Accounts)

| ID | Name | Priority | Description |
|---|---|---|---|
| RF-01 | User registration | Must | THE system SHALL PROVIDE visitors WITH THE ABILITY TO register an account using a unique institutional email address ending in `@eafit.edu.co`. |
| RF-02 | User login | Must | THE system SHALL PROVIDE registered users WITH THE ABILITY TO log in using their institutional email and password. |
| RF-03 | User profile editing | Must | THE system SHALL PROVIDE authenticated users WITH THE ABILITY TO edit their profile data (university, program, and profile picture). |
| RF-21 | Session logout | Must | As a registered user, I want to log out so that I can end my session securely. |
| RF-22 | Password recovery | Could | As a registered user, I want to recover my password so that I can regain access if I forget it. |
| RF-23 | Public user profile view | Could | As a registered user, I want to view another user's public profile so that I can learn more about them. |

## 1.2 Study Materials

| ID | Name | Priority | Description |
|---|---|---|---|
| RF-04 | Upload study material | Must | THE system SHALL PROVIDE registered users WITH THE ABILITY TO upload study material, associating it with a subject, a university, and a file type. |
| RF-05 | Search study materials | Must | THE system SHALL PROVIDE registered users WITH THE ABILITY TO search for study materials using a keyword. |
| RF-06 | Filter materials by subject | Must | THE system SHALL PROVIDE registered users WITH THE ABILITY TO filter materials by subject. |
| RF-07 | View material details | Must | THE system SHALL PROVIDE registered users WITH THE ABILITY TO view the details of a selected material. |
| RF-08 | Download material | Must | THE system SHALL PROVIDE registered users WITH THE ABILITY TO download a material. |
| RF-13 | Rate material | Should | THE system SHOULD PROVIDE registered users WITH THE ABILITY TO rate a material on a 1 to 5-star scale after downloading it. |
| RF-14 | Rank materials by rating | Should | THE system SHOULD PROVIDE registered users WITH THE ABILITY TO view materials sorted from highest to lowest rating. |
| RF-24 | Edit uploaded material | Could | As a registered user, I want to edit a material I uploaded so that I can correct or update it. |
| RF-25 | Delete uploaded material | Could | As a registered user, I want to delete a material I uploaded so that I can remove outdated content. |
| RF-26 | Filter materials by university | Could | THE system SHOULD PROVIDE registered users WITH THE ABILITY TO filter study materials by university. |
| RF-29 | Most-downloaded materials panel | Could | As a registered user, I want to see a panel of the most-downloaded materials so that I discover popular content. |
| RF-31 | Report inappropriate material | Won't | As a registered user, I want to report inappropriate material so that the platform stays safe. |
| RF-33 | Top-rated materials report | Won't | As a registered user, I want to see a report of the best-rated material per subject so that I quickly find top resources. |

## 1.3 Tutoring

| ID | Name | Priority | Description |
|---|---|---|---|
| RF-09 | Register as a tutor | Must | THE system SHALL PROVIDE registered users WITH THE ABILITY TO register as a tutor, indicating the subjects offered. A newly created tutor profile SHALL remain pending until approved by an administrator. |
| RF-10 | Search tutors by subject | Must | THE system SHALL PROVIDE registered users WITH THE ABILITY TO search for tutors by subject. Only approved tutor profiles SHALL be displayed. |
| RF-11 | Request tutoring session | Must | THE system SHALL PROVIDE students WITH THE ABILITY TO request a tutoring session from a tutor, specifying date, time, and mode (in-person or virtual). |
| RF-12 | Accept/reject tutoring request | Must | THE system SHALL PROVIDE tutors WITH THE ABILITY TO accept or reject a received tutoring request. |
| RF-15 | Tutor availability | Should | THE system SHOULD PROVIDE tutors WITH THE ABILITY TO configure their available schedules. |
| RF-16 | Tutor public profile | Should | THE system SHOULD PROVIDE registered users WITH THE ABILITY TO view a tutor's profile along with their average rating. |
| RF-17 | Rate tutoring session | Should | AFTER completing a tutoring session, THE system SHOULD PROVIDE students WITH THE ABILITY TO rate that session on a 1 to 5-star scale. |
| RF-18 | Rank tutors by rating | Should | THE system SHOULD PROVIDE registered users WITH THE ABILITY TO view tutors sorted from highest to lowest rating. |
| RF-19 | Notify tutor of new request | Should | AS SOON AS a student submits a tutoring request, THE system SHOULD notify the corresponding tutor. |
| RF-20 | Notify student of decision | Should | AS SOON AS a tutor accepts or rejects a request, THE system SHOULD notify the requesting student. |
| RF-27 | View tutoring request status | Could | As a student, I want to view the status of my tutoring requests so that I know if they were accepted. |
| RF-28 | Cancel tutoring session | Could | As a student, I want to cancel a tutoring session so that I can free up the tutor's time if my plans change. |
| RF-30 | Tutor activity statistics | Could | As a tutor, I want to view my tutoring statistics so that I can track my activity. |
| RF-32 | Most-searched trends dashboard | Won't | As an administrator, I want to see a panel of the most-searched subjects/universities so that I understand platform trends. |

The complete MoSCoW prioritisation, including all 33 functional requirements, is documented in [Requirements Prioritisation](Requirements-Prioritisation).

---

# 2. Non-Functional Requirements

| ID | Name | Priority | Description |
|---|---|---|---|
| RNF-01 | Intuitive user interface | Must | THE system SHALL provide an intuitive and user-friendly user interface. |
| RNF-02 | Responsive design | Must | THE system SHALL feature a responsive design that adapts seamlessly to mobile devices. |
| RNF-03 | Fast page loading | Must | THE system SHALL ensure fast page loading times under normal operating conditions. |
| RNF-04 | Secure password storage | Must | THE system SHALL store all user passwords securely using strong encryption standard protocols (Django's PBKDF2 hashing). Passwords SHALL NOT be stored as plain text. |
| RNF-05 | Restricted access | Must | THE system SHALL restrict access to protected resources exclusively to authenticated users, including uploading materials, registering as a tutor, and searching for tutors. |
| RNF-06 | Browser compatibility | Must | THE system SHALL be compatible with major web browsers, including Google Chrome, Mozilla Firefox, Microsoft Edge, and Safari. |

---

# 3. Usability Requirements

Usability requirements define measurable effectiveness, efficiency, and satisfaction criteria for university students accessing StudyBank through a web browser without prior training or documentation.

| ID | Name | Description | Verification |
|---|---|---|---|
| UR-01 | Consistent navigation | THE system SHALL provide the same navigation bar and footer across all pages. A user who has visited one page SHALL be able to locate the Home, Materials, and Tutors sections from any other page without additional guidance. | A first-time user can navigate from any page to each of the three main sections in a single click. |
| UR-02 | Registration completion time | THE system SHALL allow a new visitor with no prior instructions to complete the registration process in under two minutes. | Three test users unfamiliar with the system complete registration, timed from form load to successful account creation. |
| UR-03 | Material upload completion time | THE system SHALL allow an authenticated user to upload a study material in under three minutes, including selecting the file and submitting the form. | Three test users complete the upload flow; average completion time is measured. |
| UR-04 | Clear form error feedback | THE system SHALL display a specific field-level error message whenever a form submission fails validation (invalid email, password mismatch, missing fields, unsupported file type). | All validation errors tested in registration, login, and upload forms display a message next to the field that failed. |
| UR-05 | Responsive layout across devices | THE system SHALL render its pages without horizontal scrolling or overlapping elements on viewport widths between 375px and 1920px. | Each page is manually tested on at least two viewport sizes using browser developer tools. |
| UR-06 | Learnability of the tutoring flow | THE system SHALL allow an authenticated user to locate a tutor by subject without external instructions. When tutoring requests are implemented, the same principle SHALL apply to submitting a request. | At least 80% of three test users complete the supported tutoring flow without assistance. |

---

# 4. Logical Database Requirements

| ID | Name | Description | Type / Constraint |
|---|---|---|---|
| DBR-01 | Unique institutional email | THE system SHALL enforce uniqueness on `User.email` at the database level. No two accounts SHALL share the same institutional email. | User identity data. Unique index on `User.email`. |
| DBR-02 | University-Program hierarchy | THE system SHALL store each `Program` with a foreign key reference to one `University`. A university MAY offer multiple programs. | One-to-many `University` → `Program`. Every program must reference an existing university. |
| DBR-03 | Material classification domain | THE system SHALL restrict `Material.file_type` to a fixed set of values: Exam, Summary, Notes, Lab Report. | Categorical metadata. Value must belong to the supported enumeration. |
| DBR-04 | Material-Course-University association | THE system SHALL require every `Material` to reference one `Course` and one `University`, enabling filtering by subject and institution. | Many-to-one `Material` → `Course` and `Material` → `University`. Foreign keys support efficient filtering. |
| DBR-05 | Tutor profile uniqueness | THE system SHALL allow a maximum of one `TutorProfile` per `User`. | One-to-one `User` → `TutorProfile`. Unique constraint on `TutorProfile.user`. |
| DBR-06 | Tutor-Subject relationship | THE system SHALL allow each tutor profile to be associated with one or more subjects. A subject MAY be offered by multiple tutors. | Many-to-many `TutorProfile` ↔ `Subject`. |
| DBR-07 | Tutor approval status | THE system SHALL store an approval status for every tutor profile, disabled by default. Only approved profiles SHALL appear in search results. | Boolean field `TutorProfile.is_approved`. |
| DBR-08 | Uploaded file retention | THE system SHALL retain uploaded material files until explicitly removed by the uploader or an administrator. No automatic expiration applies. | Local filesystem (development) / Cloudflare R2 (production). File remains available while its database record exists. |

---

# 5. Requirement Status Clarification

This page documents the functional and quality requirements of StudyBank. A requirement appearing on this page does not necessarily mean it is already implemented.

Implementation status is tracked through:

- GitHub Issues.
- GitHub Projects.
- Pull Requests.
- Sprint planning and the [Requirements Prioritisation](Requirements-Prioritisation) page.