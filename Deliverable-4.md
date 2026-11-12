# Deliverable 4: PMV + Documentation

**Sprint 4** · 15/10/2026 – 12/11/2026

## Index

- [1. Validation of Product Vision and Course Requirements](#1-validation-of-product-vision-and-course-requirements)
  - [1.1 Product Vision Board Validation](#11-product-vision-board-validation)
  - [1.2 Data Analytics Requirement Validation](#12-data-analytics-requirement-validation)
  - [1.3 Project Requirements](#13-project-requirements)
  - [1.4 Deployment Validation](#14-deployment-validation)
- [2. System Design](#2-system-design)
  - [2.1 Deployment View](#21-deployment-view)
  - [2.2 Implementation View](#22-implementation-view)
  - [2.3 Data Model](#23-data-model)
- [3. Usability Analysis](#3-usability-analysis)
- [4. Repository](#4-repository)
- [5. Executive Project Infographic](#5-executive-project-infographic)
- [6. Limitations and Future Work](#6-limitations-and-future-work)
- [7. Project Management](#7-project-management)
  - [7.1 Backlog](#71-backlog)
  - [7.2 Weekly Meetings](#72-weekly-meetings)
  - [7.3 Retrospective](#73-retrospective)
- [8. Sprint Review](#8-sprint-review)
- [9. Corrections](#9-corrections)
  - [9.1 Corrections to Deliverable 3](#91-corrections-to-deliverable-3)
  - [9.2 Pending corrections from Deliverable 2](#92-pending-corrections-from-deliverable-2)

---

## 1. Validation of Product Vision and Course Requirements

### 1.1 Product Vision Board Validation

Evaluation of the final product against the Product Vision Board corrected in [Deliverable 2 — 6.6](Deliverable-2#66-product-vision-board).

| Element | Initial Definition | Achievement Level | Evidence |
|---|---|---|---|
| Vision | An accessible platform for all EAFIT students that promotes learning, diversity in teaching and collaborative work, helping students get better grades, improve study habits and reduce academic stress. | Partially achieved | The platform is available to EAFIT students and covers study materials and tutoring ([1.3](#13-project-requirements)). Its effect on grades and academic stress was not measured during the course. |
| Target group | University students who need academic material or tutors, or who want to share their notes and knowledge. | Achieved | Registration with a unique `@eafit.edu.co` email (RF-01); any student can upload materials (RF-04) or register as a tutor (RF-09). |
| Needs | Insufficient study materials; inefficient explanations of topics; stress due to academic workload; lack of university support with tutoring. | Achieved | Materials can be uploaded, searched, filtered by course or university, downloaded and rated (RF-04 to RF-08, RF-13, RF-14, RF-26). Students find approved tutors by subject and request sessions (RF-10, RF-11, RF-12). |
| Product | Study bank with course-specific notes and tutoring; rating system for notes and tutors ranked from highest to lowest; scheduling of in-person or virtual sessions with tutor availability; tutor registration. | Achieved | Material ratings and ranking (RF-13, RF-14); tutor ratings and ranking (RF-17, RF-18); tutor availability (RF-15); in-person or virtual tutoring requests that students can cancel (RF-11, RF-28); tutor registration with approval (RF-09); owners can edit or delete their materials (RF-24, RF-25). |
| Business Goals | EAFIT-wide coverage and scale; democratization of knowledge for every EAFIT student; finding notes or confirming a tutoring session in under 2 minutes. | Partially achieved | Every registered student can access every material regardless of program (RF-05 to RF-08). The application is deployed on AWS EC2 ([1.4](#14-deployment-validation)). Adoption across faculties was not measured. In the [usability analysis](#3-usability-analysis), three students explored every section in 3 to 4 minutes; the time of each individual task was not measured. |

### 1.2 Data Analytics Requirement Validation

StudyBank turns the activity of its users (downloads, ratings and tutoring sessions) into indicators that help students choose materials and tutors, and help tutors follow their activity.

| Analytics Feature | Data Used | Insight Generated | Decision Supported |
|---|---|---|---|
| Material ranking by rating (RF-13, RF-14) | 1–5 star ratings given by students after downloading a material (`materials_materialrating`) | Average rating of each material and which materials students find most useful | Which material to study first; the catalog is sorted by highest rating |
| Most downloaded materials (RF-14, RF-29) | Download counter per user and material (`materials_materialdownload.times_downloaded`) | Which materials are in highest demand | Which material to open first; which courses need more content |
| Tutor ranking by rating (RF-16, RF-17, RF-18) | 1–5 star ratings of completed tutoring sessions (`tutoring_tutoringrating`) | Average rating and number of ratings of each tutor | Which tutor to request; tutors with better ratings appear first in search |
| Tutor activity statistics (RF-30) | Tutoring requests received by the tutor and their status (`tutoring_tutoringrequest`) | Total requests received and how many are accepted, rejected and cancelled by students | How the tutor manages their workload and availability |
| Materials by university (RF-26) | University of each material (`materials_material.university_id`) | Which universities have shared materials | Where to look for material of a given university |

### 1.3 Project Requirements

All functional requirements from [Deliverable 1](Deliverable-1), written with the EARS structure. No new functional requirements were added during development. **29 of 33** requirements were developed: every *Must* and *Should* requirement and 8 of the 9 *Could* requirements; RF-22 stays in the backlog and RF-31 to RF-33 were classified as *Won't have this time*. Full specification, validation criteria and non-functional requirements: [Requirements](Requirements).

| Requirement Identifier | Requirement Description | Developed (Yes / No) | Sprint | Responsible Team Member |
|---|---|---|---|---|
| RF-01 | **User registration.** THE system SHALL PROVIDE visitors WITH THE ABILITY TO register an account using a unique institutional email ending in `@eafit.edu.co`. | Yes | 1 | Sebastián |
| RF-02 | **User login.** THE system SHALL PROVIDE registered users WITH THE ABILITY TO log in using institutional email and password. | Yes | 1 | Sebastián |
| RF-03 | **User profile editing.** THE system SHALL PROVIDE authenticated users WITH THE ABILITY TO update their profile data, including university, program, and profile picture. | Yes | 2 | Sebastián |
| RF-04 | **Upload study material.** THE system SHALL PROVIDE authenticated users WITH THE ABILITY TO upload study material associated with a course, university, file type, title, and file. | Yes | 1 | Sebastián |
| RF-05 | **Search study materials.** THE system SHALL PROVIDE authenticated users WITH THE ABILITY TO search study materials by keyword. | Yes | 2 | Gisel |
| RF-06 | **Filter materials by subject.** THE system SHALL PROVIDE authenticated users WITH THE ABILITY TO filter study materials by course/subject. | Yes | 2 | Gisel |
| RF-07 | **View material details.** THE system SHALL PROVIDE authenticated users WITH THE ABILITY TO view the details of a selected material. | Yes | 1 | Gisel |
| RF-08 | **Download material.** THE system SHALL PROVIDE authenticated users WITH THE ABILITY TO download an available study material file. | Yes | 1 | Gisel |
| RF-09 | **Register as a tutor.** THE system SHALL PROVIDE authenticated users WITH THE ABILITY TO register as tutors and select one or more subjects they can teach. New tutor profiles SHALL require approval before appearing in tutor search. | Yes | 1 | Samuel |
| RF-10 | **Search tutors by subject.** THE system SHALL PROVIDE authenticated users WITH THE ABILITY TO search approved tutors by subject. | Yes | 1 | Samuel |
| RF-11 | **Request tutoring session.** THE system SHALL PROVIDE students WITH THE ABILITY TO request tutoring from an approved tutor by selecting subject, future date/time, mode, and an optional message. | Yes | 2 | Samuel |
| RF-12 | **Accept/reject tutoring request.** THE system SHALL PROVIDE approved tutors WITH THE ABILITY TO accept or reject their pending tutoring requests. | Yes | 2 | Samuel |
| RF-13 | **Rate material.** AFTER downloading a material, THE system SHOULD PROVIDE authenticated users WITH THE ABILITY TO assign a rating from 1 to 5 stars. | Yes | 3 | Gisel |
| RF-14 | **Rank materials by rating.** THE system SHOULD PROVIDE authenticated users WITH THE ABILITY TO sort materials from highest to lowest average rating. | Yes | 3 | Gisel |
| RF-15 | **Tutor availability.** THE system SHOULD PROVIDE approved tutors WITH THE ABILITY TO create, edit, and delete recurring availability slots. | Yes | 3 | Samuel |
| RF-16 | **Tutor public profile.** THE system SHOULD PROVIDE authenticated users WITH THE ABILITY TO view a tutor profile that includes tutor information, offered subjects, and average rating. | Yes | 3 | Sebastián |
| RF-17 | **Rate tutoring session.** AFTER a tutoring request is marked completed, THE system SHOULD PROVIDE its student WITH THE ABILITY TO rate the session from 1 to 5 stars and optionally submit feedback. | Yes | 3 | Samuel |
| RF-18 | **Rank tutors by rating.** THE system SHOULD PROVIDE authenticated users WITH THE ABILITY TO sort approved tutors by average rating. | Yes | 3 | Samuel |
| RF-19 | **Notify tutor of new request.** AS SOON AS a tutoring request is created, THE system SHOULD notify the corresponding tutor. | Yes | 3 | Sebastián |
| RF-20 | **Notify student of decision.** AS SOON AS a tutor accepts or rejects a tutoring request, THE system SHOULD notify the requesting student. | Yes | 3 | Sebastián |
| RF-21 | **Session logout.** THE system SHALL PROVIDE authenticated users WITH THE ABILITY TO end their current session. | Yes | 2 | Sebastián |
| RF-22 | **Password recovery.** THE system COULD PROVIDE registered users WITH THE ABILITY TO recover access when they forget their password. | No (backlog) | — | — |
| RF-23 | **Public user profile view.** THE system COULD PROVIDE registered users WITH THE ABILITY TO view another user's public profile information. | Yes | 4 | Sebastián |
| RF-24 | **Edit uploaded material.** THE system COULD PROVIDE the uploader WITH THE ABILITY TO edit metadata for a material they uploaded. | Yes | 4 | Gisel |
| RF-25 | **Delete uploaded material.** THE system COULD PROVIDE the uploader WITH THE ABILITY TO delete a material they uploaded. | Yes | 4 | Gisel |
| RF-26 | **Filter materials by university.** THE system COULD PROVIDE authenticated users WITH THE ABILITY TO filter study materials by university. | Yes | 4 | Gisel |
| RF-27 | **View tutoring request status.** THE system COULD PROVIDE students WITH THE ABILITY TO view the current status of their tutoring requests. | Yes | 2 | Samuel |
| RF-28 | **Cancel tutoring session.** THE system COULD PROVIDE students WITH THE ABILITY TO cancel an eligible tutoring session. | Yes | 4 | Samuel |
| RF-29 | **Most-downloaded materials panel.** THE system COULD PROVIDE authenticated users WITH THE ABILITY TO view materials ordered by total number of downloads. | Yes | 3 | Gisel |
| RF-30 | **Tutor activity statistics.** THE system COULD PROVIDE tutors WITH THE ABILITY TO view summary statistics about their tutoring activity. | Yes | 4 | Samuel |
| RF-31 | **Report inappropriate material.** THE system WON'T PROVIDE a material-reporting workflow in the current release. | No (Won't have this time) | — | — |
| RF-32 | **Most-searched trends dashboard.** THE system WON'T PROVIDE an administrator trends dashboard in the current release. | No (Won't have this time) | — | — |
| RF-33 | **Top-rated materials report.** THE system WON'T PROVIDE a per-subject top-rated-material report in the current release. | No (Won't have this time) | — | — |

Sprint 4 also included two improvement tasks that are not new functional requirements: **UX-01** (feedback messages on login, registration and logout, PR #83) and **DATA-01** (shared seed data and administrator accounts, PR #85). See [4. Repository](#4-repository).

### 1.4 Deployment Validation

StudyBank is deployed on an **AWS EC2** instance (`t3.micro`, Amazon Linux 2023) of the **AWS Academy Learner Lab**, following the course tutorial *Taller 4 — Despliegue: AWS + Django*.

- **Deployment URL:** http://100.59.197.39 (address of 11/11/2026). The public IP changes every time the Learner Lab starts; `deploy/start_studybank.sh` updates the configuration and prints the current address.
- **Deployed version:** commit `bc5ed16` of `main` (every Sprint 4 pull request, up to #88), updated on 11/11/2026 with `deploy/update.sh`, which also applied the pending migration `tutoring.0005`.
- **Data:** `python manage.py seed_studybank` loaded the shared catalogs (Universidad EAFIT, 6 programs, 12 courses, 12 tutoring subjects) and the team administrator accounts; the team then uploaded 13 study materials from the application.
- **Screenshots of the deployed application:**

![Home page of StudyBank on the AWS EC2 instance](https://raw.githubusercontent.com/wiki/svasquezs1/StudyBank-web/images/aws-home.png)

![Materials list on the AWS EC2 instance](https://raw.githubusercontent.com/wiki/svasquezs1/StudyBank-web/images/aws-materials.png)

![Django administration on the AWS EC2 instance](https://raw.githubusercontent.com/wiki/svasquezs1/StudyBank-web/images/aws-admin.png)

- **Deployment guide:** [`deploy/README.md`](https://github.com/svasquezs1/StudyBank-web/blob/main/deploy/README.md)

**Deployment limitations:**

- The application runs on the **Django development server** (`manage.py runserver 0.0.0.0:80`), as taught in the course tutorial. It works for the course demo, but it is not designed for production traffic.
- The application is served over **HTTP** on the instance public IP, without a domain or TLS certificate.
- The public IP changes every time the Learner Lab starts, and the instance only runs while the lab session is active. After each start, `start_studybank.sh` must be run to update `ALLOWED_HOSTS` and `CSRF_TRUSTED_ORIGINS` and to start the server.
- **SQLite** and the uploaded files live on the disk of a single instance, so there is no horizontal scaling or automatic backup.
- Only users with an `@eafit.edu.co` email can register.

---

## 2. System Design

### 2.1 Deployment View

![Deployment diagram](https://raw.githubusercontent.com/wiki/svasquezs1/StudyBank-web/images/deployment-diagram.png)

The browser of the client device sends HTTP requests to port 80 of the **AWS EC2** instance (`t3.micro`, **Amazon Linux 2023**). There, the **Django server** (`manage.py runserver 0.0.0.0:80` with `DEBUG=False`) runs the StudyBank project inside the **Python 3.12** virtual environment. WhiteNoise serves the collected static files, Django serves the uploaded files (`SERVE_MEDIA=True`), the data is stored in **SQLite 3**, and the dependencies of `requirements.txt` are installed in the virtual environment with `pip install -r requirements.txt`. The `start_studybank.sh` script writes the current public IP into `.env` and starts the server; `update.sh` deploys a new version of `main` (pull, dependencies, migrations, static files and restart).

| Node / element | Stereotype | Content |
|---|---|---|
| Client device | `«device»` | PC (Windows, macOS) and mobile (Android, iOS) with a web browser |
| AWS EC2 instance | `«device»` | `t3.micro` virtual server in `us-east-1`, AWS Academy Learner Lab |
| Amazon Linux 2023 | `«executionEnvironment»` | Operating system of the instance |
| Python 3.12 | `«executionEnvironment»` | Runtime with a virtual environment (`venv`) |
| Django server | `«executionEnvironment»` | `manage.py runserver 0.0.0.0:80` with `DEBUG=False` |
| StudyBank Project — Django 6.0.7 | `«component»` | Apps `config`, `accounts`, `materials`, `tutoring`, `notifications`; WhiteNoise 6.12.0 for static files |
| `start_studybank.sh` | `«artifact»` | Writes the public IP into `.env` and starts the server on port 80 |
| `requirements.txt` | `«artifact»` | Django 6.0.7, Pillow 12.3.0, WhiteNoise 6.12.0, python-dotenv 1.2.2, django-storages 1.14.6, boto3 1.43.56, sqlparse 0.5.5 |
| SQLite 3 | `«database»` | `db.sqlite3` |
| File system | `«artifact»` | `staticfiles/` (served by WhiteNoise) and `media/` (uploaded materials and profile pictures) |

**Connections:** browser → Django server (`«HTTP»` port 80); `start_studybank.sh` → Django server (`«execute»`); `requirements.txt` → Python 3.12 (`«install» pip install -r requirements.txt`); StudyBank Project → SQLite 3 (Django ORM); StudyBank Project → file system (Django storage API).

### 2.2 Component diagram

> Click the image to view it at full size.

<a href="https://github.com/user-attachments/assets/0506e253-1011-4e51-8f95-6b62e497a5b2" target="_blank"> <img width="2301" height="440" alt="StudyBank component diagram" src="https://github.com/user-attachments/assets/0506e253-1011-4e51-8f95-6b62e497a5b2" /> </a>

**How to read the diagram:** each dark box is a component (a Django app or the project configuration package). Blue circles are the interfaces a component provides. Dashed arrows are dependencies: the arrow starts at the component that depends on another one and points to the component it depends on.

**Module descriptions:**

- **config:** the Django project configuration package. `settings.py` registers the apps in `INSTALLED_APPS` and defines the database and static/media settings, and `urls.py` routes requests to each app. It has no functional interfaces of its own.
- **accounts:** manages registration, authentication integration and profile editing. Its interfaces are `Register`, `login`, `logout` and `edit_profile`, and its user model is referenced by the other applications.
- **materials:** manages material upload, detail, search/filter, download tracking, material rating, catalog sorting, and editing and deletion of the user's own materials. Its interfaces are `upload`, `material_list`, `material_detail`, `search_materials`, `download_material`, `rate_material`, `material_edit` and `material_delete`. Sprint 3 added `MaterialDownload` and `MaterialRating`, plus the `rate_material` flow and rating/download-based sorting.
- **tutoring:** manages tutor registration and search, tutor profiles, tutoring requests, tutor decisions, recurring tutor availability, request cancellation, session completion, tutoring ratings, tutor statistics and tutor sorting. Its interfaces are `register_tutor`, `tutor_search`, `tutor_profile`, `tutor_availability`, `edit_availability`, `delete_availability`, `tutor_statistics`, `request_tutoring`, `my_tutoring_requests`, `incoming_tutoring_requests`, `accept_tutoring_request`, `reject_tutoring_request`, `cancel_tutoring_request`, `complete_tutoring_request` and `rate_tutoring_request`. Sprint 3 added `TutorAvailability`, `TutoringRating`, completed-session handling and rating/popularity ordering.
- **notifications:** manages the user's notification list and unread count through the `notification_list` interface. Django signals observe `TutoringRequest` creation and status changes to create notifications for tutors and students for RF-19 and RF-20.

**Dependencies shown in the diagram:**

| From | To | Reason |
|---|---|---|
| `config` | `accounts`, `materials`, `tutoring`, `notifications` | The project configuration registers each app in `INSTALLED_APPS` and routes its URLs. |
| `materials` | `accounts` | Each material belongs to the user who uploaded it, and its views require an authenticated session. |
| `tutoring` | `accounts` | Tutors and students are users, and every tutoring view requires an authenticated session. |
| `notifications` | `accounts` | Each notification belongs to the user who receives it, and the notification list requires an authenticated session. |
| `notifications` | `tutoring` | Notifications reference the tutoring request that originated them and are created by Django signals when a `TutoringRequest` is created or changes status. |

*Note on dependencies: the arrows are drawn between whole components, not between individual interfaces. The `accounts` interfaces (`login`, `logout`, `Register`, `edit_profile`) are provided to the rest of the system through the user model and the authentication session.*

**Changes from Deliverable 3:**

- **`config` component added:** the Django project configuration package (`settings.py` and `urls.py`) is now part of the diagram, since it registers and routes every app.
- **Missing dependencies added:** the Deliverable 3 diagram did not draw the dependencies between components. It now shows them as dashed arrows from the dependent component to the one it depends on:
  - `config` → `accounts`, `materials`, `tutoring` and `notifications`
  - `materials` → `accounts`
  - `tutoring` → `accounts`
  - `notifications` → `accounts`
  - `notifications` → `tutoring`


### 2.3 Data Model

<a href="https://github.com/user-attachments/assets/e9b2e21f-fe49-4c21-af74-41c543ce3075" target="_blank">
  <img style="max-width: 100%; height: auto;" alt="Diagrama detallado" src="https://github.com/user-attachments/assets/e9b2e21f-fe49-4c21-af74-41c543ce3075" />
</a>
<br>

*Click the diagram to open it in full size.*

Relational model with the **14 project tables**, generated from the Django models so that names, data types, primary keys (PK), foreign keys (FK) and unique constraints (UK, `UNIQUE`) match the database. Crow's foot marks the *many* side and a bar the *one* side; a circle marks an optional relationship.

| App | Tables |
|---|---|
| `accounts` | `accounts_university`, `accounts_program`, `accounts_user` |
| `materials` | `materials_course`, `materials_material`, `materials_materialdownload`, `materials_materialrating` |
| `tutoring` | `tutoring_subject`, `tutoring_tutorprofile`, `tutoring_tutorprofile_subjects` (intermediate table), `tutoring_tutoravailability`, `tutoring_tutoringrequest`, `tutoring_tutoringrating` |
| `notifications` | `notifications_notification` |

Changes from Deliverable 3: `materials_materialdownload.times_downloaded` is `INT`, and `tutoring_tutoringrating` is part of `main` since Sprint 3 (PR #69). The Sprint 4 requirements reuse the existing tables: RF-28 stores the cancellation as a new value of `tutoring_tutoringrequest.status` (migration `0005`), and RF-23, RF-24, RF-25, RF-26 and RF-30 read or update existing columns.

---

## 3. Usability Analysis

Usability test with three EAFIT students who had not used StudyBank, based on the usability requirements of [Deliverable 1 — 2.2](Deliverable-1#22-usability-requirements). Each participant explored the application freely on a team member's computer (local environment), while a team member noted the time and their comments.

| Date | Participant | Program | Environment | Total time | Result and comments |
|---|---|---|---|---|---|
| 06/11/2026 | Sara Cardona | Law | Local | About 3 minutes | Entered every section without help. She found the application practical and intuitive and did not notice any problem. |
| 08/11/2026 | Jeremías | Systems Engineering | Local | About 3 minutes | Found the application practical. Suggested that users could delete the documents they upload. |
| 08/11/2026 | Emilton | Systems Engineering | Local | About 4 minutes | Suggested that the Home page should show that the user has logged in. |

**Results against the usability requirements:**

- **UR-01 (consistent navigation):** Sara Cardona entered every section from the navigation bar without help, and no participant reported navigation problems.
- **Business goal (find a note or a tutor in under 2 minutes):** the three participants explored the whole application in 3 to 4 minutes; the time of each individual task was not measured, so this goal is only partially validated.
- The test was run locally, not on the deployed application, and with three participants, so the results are indicative.

| Usability Issue | Source | Severity (High / Medium / Low) | Improvement implemented |
|---|---|---|---|
| After logging in, the Home page did not show that the session had started. | Emilton (08/11) | Medium | UX-01 (PR #83, 11/11): after login the Home page shows "Welcome back, *name*!", and registration and logout also show a confirmation. |
| Users could not delete the documents they had uploaded. | Jeremías (08/11) | Medium | RF-25 (PR #87, 11/11): the uploader can delete a material after confirming in a dialog; other users cannot. |
| Failed login and registration attempts showed field errors that revealed whether an email was already registered. | Team review | High | UX-01 (PR #83): every failed login or registration shows the same generic message, and the registration form lists its requirements (institutional email, password rules). |
| The **Sign up** button in the navigation bar had low text contrast. | Team review | Medium | Text color of the button fixed in PR #83. |
| After some redirects (uploading or deleting a material, logging in from a link to another page) the confirmation message appears on a later page instead of the next one. | Team review | Low | Not implemented — recorded in [6. Limitations and Future Work](#6-limitations-and-future-work). |

**Trade-off with UR-04 (clear form error feedback):** the login and registration forms no longer show field-level errors, so that the page never reveals which value failed or whether an email has an account. The material upload and profile forms keep their field-level errors.

---

## 4. Repository

- **Repository:** [svasquezs1/StudyBank-web](https://github.com/svasquezs1/StudyBank-web)
- **README:** [installation and execution](https://github.com/svasquezs1/StudyBank-web/blob/main/README.md#-getting-started) — Python 3.12 or higher, virtual environment, `pip install -r requirements.txt`, `.env` file, `python manage.py migrate`, `python manage.py seed_studybank`, `python manage.py runserver` and `python manage.py test`.
- **Libraries:** [requirements.txt](https://github.com/svasquezs1/StudyBank-web/blob/main/requirements.txt).
- **Commits:** every commit states the requirement it develops, using the format `type(scope): description (RF-XX)`, and every requirement enters `main` through a reviewed pull request. `main` is protected (pull request with one approval). `git shortlog -sn` on `main` shows one identity per member thanks to the `.mailmap` file: Sebastián 56, Gisel 26 and Samuel 23 commits.
- **Automated tests:** `python manage.py test` runs **185 tests** without failures (`accounts` 65, `materials` 33, `tutoring` 70, `notifications` 17).

**Pull requests merged in Sprint 4:**

| PR | Branch | Content | Responsible |
|---|---|---|---|
| #74 | `chore/aws-deployment` | Settings prepared for AWS EC2 | Sebastián |
| #75 | `docs/readme-aws-mailmap` | README for AWS EC2 and `.mailmap` | Sebastián |
| #78 | `chore/aws-ec2-deployment` | AWS EC2 deployment documented and automated (start and update scripts, guide) — issue #77 | Sebastián |
| #79 | `feat/rf23-public-user-profile` | RF-23 — Public user profile (16 tests) | Sebastián |
| #83 | `feat/auth-feedback-messages` | UX-01 — Feedback messages on login, registration and logout (11 tests) | Sebastián |
| #85 | `chore/seed-database` | DATA-01 — `seed_studybank` command: shared catalogs and administrator accounts (9 tests) | Sebastián |
| #86 | `test/accounts-coverage` | Automated tests for `accounts`: RNF-04 and RNF-05 (29 tests) — closes #25 and #26 | Sebastián |
| #76 | `feature/RF-24-edit-material` | RF-24 — Edit uploaded material | Gisel |
| #87 | `feature/RF-25-delete-material` | RF-25 — Delete uploaded material | Gisel |
| #88 | `feature/RF-26-filter-by-university` | RF-26 — Filter materials by university | Gisel |
| #80 | `RF28` | RF-28 — Cancel tutoring session | Samuel |
| #81 | `RF30` | RF-30 — Tutor activity statistics | Samuel |

---

## 5. Executive Project Infographic

![StudyBank executive infographic](https://raw.githubusercontent.com/wiki/svasquezs1/StudyBank-web/images/infographic.png)

One-page summary of the project: overview and team, problem statement (39 words), proposed solution (85 words), screenshots of the main functionality (materials filtered by university, tutor statistics and public profile), implemented features, technology stack and project links.

---

## 6. Limitations and Future Work

**Technical limitations**

- **Development server in production:** the instance runs `manage.py runserver`, as in the course tutorial; it handles one demo session well, but not real production traffic.
- **SQLite on a single instance:** it is simple and enough for the course, but it does not support many simultaneous writes or several servers.
- **HTTP without a domain:** traffic is not encrypted and the public IP can change between lab sessions.
- **Files on the instance disk:** uploaded materials are lost if the instance is deleted; Cloudflare R2 is configurable but not enabled.

**Functional limitations**

- **EAFIT only:** registration requires an `@eafit.edu.co` email, so students from other universities cannot join, although materials can be associated with other universities.
- **No in-app communication:** after a tutoring request is accepted, student and tutor coordinate outside the platform.
- **Manual tutor approval:** an administrator approves tutors from the Django admin panel.
- **Delayed confirmation messages:** some pages do not display messages, so after a few redirects the confirmation appears on a later page.
- **Registration and account privacy:** the generic error message hides which value failed, but without email verification a registration attempt can still indicate that an email is already in use.

**Features planned but not completed**

- **RF-22 — Password recovery:** it requires sending emails, which needs an email service not configured in the project.
- **RF-31 to RF-33 — Report inappropriate material, most-searched trends and top-rated report:** classified as *Won't have this time*.

**Future enhancements**

- **Moderation and reports (RF-31):** let students flag wrong or inappropriate materials.
- **Analytics dashboards (RF-32, RF-33):** show the most searched topics and best-rated materials to guide content creation.
- **Email service:** enable password recovery (RF-22), email verification and notifications by email.
- **Messages on every page:** render the feedback messages in `base.html` so they always appear on the next page.
- **Other universities:** support institutional domains beyond EAFIT, in line with the original nationwide vision.
- **Production server:** Gunicorn behind Nginx, managed by `systemd`, so the application starts with the instance and handles concurrent users.
- **Managed infrastructure:** an Elastic IP or a domain with HTTPS, PostgreSQL and object storage for the uploaded files.

---

## 7. Project Management

### 7.1 Backlog

- [Project Board](https://github.com/users/svasquezs1/projects/2) — issues with tasks, responsible person and status.
- [Requirements](Requirements) — every requirement with its structure, priority, validation criterion, sprint, responsible person and status.

Sprint 4 plan (two to three items per member, without dependencies between members):

| Issue | Requirement / task | Acceptance criterion | Responsible | PR | Status |
|---|---|---|---|---|---|
| #77 | AWS EC2 deployment | The application answers at the instance public IP with `DEBUG=False`; static and uploaded files load; the main flows work; `deploy/README.md` documents how to start and update it. | Sebastián | #78 | ✅ Done |
| #43 | RF-23 — Public user profile | Opening an existing user's public profile displays only fields defined as public; the email is never shown. | Sebastián | #79 | ✅ Done |
| #25, #26 | Automated tests for `accounts` (RNF-04, RNF-05) | `python manage.py test accounts` covers RF-01, RF-02, RF-03, RF-21, RNF-04 and RNF-05 without failures. | Sebastián | #86 | ✅ Done |
| #82 | UX-01 — Feedback messages on login, registration and logout | Success shows a confirmation; every failed attempt shows the same generic message without revealing which value failed. | Sebastián | #83 | ✅ Done |
| #84 | DATA-01 — Shared seed data and administrator accounts | `seed_studybank` creates the shared catalogs and the three administrators; the password is read from `.env`; running it again duplicates nothing. | Sebastián | #85 | ✅ Done |
| #44 | RF-24 — Edit uploaded material | The owner can save valid changes; another user cannot modify the material. | Gisel | #76 | ✅ Done |
| #45 | RF-25 — Delete uploaded material | The owner can remove the material; another user cannot delete it. | Gisel | #87 | ✅ Done |
| #46 | RF-26 — Filter materials by university | Selecting a university returns only materials associated with that university. | Gisel | #88 | ✅ Done |
| #48 | RF-28 — Cancel tutoring session | The owning student can cancel an eligible request and the updated state is persisted. | Samuel | #80 | ✅ Done |
| #50 | RF-30 — Tutor activity statistics | The tutor statistics view reports values derived from that tutor's sessions only. | Samuel | #81 | ✅ Done |

RF-27 (#47) is covered by the "My requests" view of RF-11 and RF-29 (#49) by the "Most Downloaded" sort of RF-14; both issues were closed as completed. RF-22 (#42, password recovery) stays in the backlog.

### 7.2 Weekly Meetings

See [Weekly Meetings — Sprint 4](Weekly-Meetings#sprint-4): weeks 13 (22/10), 14 (29/10), 15 (05/11) and 16 (12/11, Sprint Review).

### 7.3 Retrospective

See [Retrospectives — Retrospective 4](Retrospectives#retrospective-4--sprint-4), recorded after the Sprint 4 review on 12/11/2026.

---

## 8. Sprint Review

1. **Pitch** by a single team member: **Gisel Jaramillo**.
2. **Demo on the deployed application**, by member:
   - **Sebastián:** application running on AWS EC2 with the shared data, feedback messages on login and registration (UX-01) and the public user profile (RF-23).
   - **Gisel:** editing, deleting and filtering materials by university (RF-24, RF-25, RF-26).
   - **Samuel:** cancelling a tutoring session and tutor statistics (RF-28, RF-30).

---

## 9. Corrections

### 9.1 Corrections to Deliverable 3

Corrections requested by the instructor on [Deliverable 3](Deliverable-3), applied during Sprint 4.

| # | Correction | Where it is applied | Responsible | Status |
|---|---|---|---|---|
| 1 | Weekly meetings: individual answers, project managers' meetings, Week 13 (22/10) | [Weekly Meetings](Weekly-Meetings#sprint-4) | Sebastián, Gisel, Samuel | 🔄 Weeks 13 to 16 recorded with Sebastián's answers; Sprint 4 follow-ups with the project managers recorded (26/10, 28/10, 02/11 and 03/11/2026, mainly through WhatsApp); Gisel's and Samuel's answers are pending |
| 2 | Deployment diagram: AWS EC2 with Amazon Linux 2023, Python version, labelled `requirements.txt` arrow, "Proyect" typo | [2.1 Deployment View](#21-deployment-view) | Sebastián | ✅ Done — new UML diagram in 2.1 |
| 3 | Component diagram: draw the dependencies and add `config` | [2.2 Implementation View](#22-implementation-view) | Samuel | ✅ Done — dependencies drawn, `config` added and every developed requirement included |
| 4 | Data model: `times_downloaded` as `INT`; remove "not in `main`" for `tutoring_tutoringrating` | [2.3 Data Model](#23-data-model) | Gisel | ✅ Done — model generated from the Django models; `times_downloaded` is `INT` |
| 5 | Synchronize the Wiki requirements table with the board and update the Deliverable 2 corrections table | [Requirements](Requirements), [9.2](#92-pending-corrections-from-deliverable-2) | Sebastián | ✅ Done — sprint, responsible, status and pull request of every requirement updated; pending Deliverable 2 corrections followed up in 9.2 |
| 6 | README pull request from 15/10 not merged; `.mailmap`; protection of `main` | Repository | Sebastián | ✅ Done — the README update of 15/10 had reached `main` as a direct commit (`d209eb2`); the README and the new `.mailmap` were then updated through the reviewed pull request #75, and `main` is protected with the ruleset *Protect main* (pull request with one approval, no force pushes, no deletion) |
| 7 | Publish the documentation during the sprint, not on the delivery day | Wiki | Sebastián, Gisel, Samuel | ✅ Done — Deliverable 4 page published during Sprint 4 and updated as each requirement was merged |

### 9.2 Pending corrections from Deliverable 2

Corrections from [Deliverable 2](Deliverable-2) still open at the end of Sprint 3 (see [Deliverable 3 — 7.1](Deliverable-3#71-corrections-to-deliverable-2)).

| Correction | Where it is applied | Responsible | Status |
|---|---|---|---|
| Weekly meetings answered individually, including 03/09/2026 | [Weekly Meetings](Weekly-Meetings) | Sebastián, Gisel, Samuel | ✅ Done for Sprints 2 and 3 — the real date of the project managers' meeting is pending |
| Traceability: RF-06 merged without a pull request; unified Git identities | Repository (`.mailmap`, branch protection, comment on issue #7) | Sebastián, Gisel | ✅ Done — traceability note on issue #7 (RF-06 entered `main` through `9397baa` and `dd4c7c1` without a pull request), `.mailmap` added in pull request #75 and `main` protected with a ruleset |
