# Deliverable 3: MVP
 
**Sprint 3** · 05/09/2026 – 14/10/2026
 
## Index
 
- [1. Architecture & Data](#1-architecture--data)
  - [1.1 Deployment Diagram](#11-deployment-diagram)
  - [1.2 Component Diagram](#12-component-diagram)
  - [1.3 Data Model](#13-data-model)
- [2. Corporate Image](#2-corporate-image)
- [3. Repository](#3-repository)
- [4. Video](#4-video)
- [5. Project Management](#5-project-management)
  - [5.1 Backlog](#51-backlog)
  - [5.2 Weekly Meetings](#52-weekly-meetings)
  - [5.3 Retrospective](#53-retrospective)
- [6. Sprint Review](#6-sprint-review)
- [7. Corrections to Previous Deliverables](#7-corrections-to-previous-deliverables)
  - [7.1 Corrections to Deliverable 2](#71-corrections-to-deliverable-2)
  - [7.2 Mockups](#72-mockups)
  - [7.3 Pending Corrections to Deliverable 1](#73-pending-corrections-to-deliverable-1)
---
 
## 1. Architecture & Data
 
### 1.1 Deployment Diagram
 
> ⚠️ **FALTANTE (SEB-5 — Sebastián):** diagrama mejorado con los requisitos de este sprint.
> - Agregar la **versión** de cada tecnología en cada nodo (corrección del docente al Deliverable 2), tomándolas de `requirements.txt`.
> - Agregar las apps y tablas nuevas que resulten del Sprint 3 (por ejemplo, si se crea la app `notifications`).
> - Escribir debajo, de forma explícita, **qué cambió** frente al Deliverable 2.
 
**Changes from Deliverable 2:**
 
> ⚠️ **FALTANTE:** lista de cambios.
 
---
 
### 1.2 Component Diagram

The component diagram was updated to reflect the current Sprint 3 architecture in `main`, including the new **notifications** application and the material/tutoring rating and availability flows.

<a href="https://github.com/user-attachments/assets/7c412f16-1afa-48ac-b2c0-b62c1f0fa200" target="_blank">
  <img style="max-width: 100%; height: auto;" width="1055" height="372" alt="Updated component diagram (Sprint 3)" src="https://github.com/user-attachments/assets/7c412f16-1afa-48ac-b2c0-b62c1f0fa200" />
</a>
<br>

*Click the diagram to open it in full size.*

**What changed from the previous version**

- **New `notifications` component.** Added a dedicated notifications application that exposes `notification_list` (RF-19) and `mark_as_read` (RF-20). It is populated through Django signals triggered by tutoring request state changes.
- **`materials` — new interfaces.**
  - `search_materials` is now shown explicitly as the real interface behind the catalog (`material_list` only redirects to it). It covers keyword search (RF-05), course filtering (RF-06) and the new sort options "Highest Rating" and "Most Downloaded" (RF-14).
  - `rate_material` (RF-13) was added, allowing users to rate a material from 1 to 5 stars once they have downloaded it.
- **`tutoring` — new interface.** Added `my_tutoring_requests`, the student-facing inbox that lists the tutoring requests they have sent.
- **Signals layer.** Introduced Django Signals as an explicit element: tutoring request creation and status updates emit signals that create the corresponding notifications.
- **Rating and availability flows.** The data model now backs the material rating/download flow (`materials_materialrating`, `materials_materialdownload`), the tutoring availability flow (`tutoring_tutoravailability`, RF-15) and the tutoring rating flow (`tutoring_tutoringrating`, RF-17/RF-18). The tutoring rating interfaces are implemented in a feature branch and will appear in the component diagram once merged into `main`.
- **Unchanged.** The `accounts` component keeps its existing interfaces (`Register`, `login`, `logout`, `edit_profile`).

**General architecture overview**

StudyBank follows Django's Model-View-Template architecture. HTTP requests are routed through the project URL configuration to one of the application modules. Each app contains views that coordinate forms and domain models, and templates render the resulting HTML. Django's ORM provides persistence and relationships between accounts, study materials, tutoring data and notifications. Authentication is shared across the protected workflows through the custom `accounts.User` model. Tutoring request state changes emit **Django Signals** that create notifications for the affected users.

```mermaid
flowchart LR
    U[University Student] --> B[Web Browser]

    B -->|HTTP / HTTPS| D[Django Application]

    subgraph Django Application
        URL[URL Router]
        V[Views]
        T[Templates]
        M[Models]
        A[Authentication and Authorization]
        S[Static and Media Configuration]
        Sig[Django Signals]
    end

    D --> URL
    URL --> V
    V --> M
    V --> T
    V --> A
    V --> Sig
    Sig -->|Create Notifications| M
    T --> B

    subgraph Application Modules
        ACC[accounts]
        MAT[materials]
        TUT[tutoring]
        NOT[notifications]
    end

    V --> ACC
    V --> MAT
    V --> TUT
    V --> NOT

    ACC -->|Register / login / logout / edit_profile| M
    MAT -->|upload / material_detail / search_materials / download_material / rate_material| M
    TUT -->|register_tutoring / tutor_search / request_tutoring / my_tutoring_requests / incoming_tutoring_requests / accept_tutoring_request / reject_tutoring_request| M
    NOT -->|notification_list / mark_as_read| M

    M --> DB[(SQLite Database)]

    S --> W[WhiteNoise Static Files]
    S --> L[Local Media Storage]
    S -. Production configuration .-> R[Cloudflare R2 Storage]

```

**General architecture overview:**

StudyBank follows Django's Model-View-Template architecture. HTTP requests are routed through the project URL configuration to one of the application modules. Each app contains views that coordinate forms and domain models, and templates render the resulting HTML. Django's ORM provides persistence and relationships between accounts, study materials, tutoring data and notifications. Authentication is shared across the protected workflows through the custom `accounts.User` model.

**Module descriptions:**

- **accounts:** manages registration, authentication integration and profile editing. Its main views are `register` and `edit_profile`, and its user model is referenced by the other applications.
- **materials:** manages material upload, detail, search/filter, download tracking, material rating and catalog sorting. Sprint 3 added `MaterialDownload` and `MaterialRating`, plus the `rate_material` flow and rating/download-based sorting.
- **tutoring:** manages tutor registration and search, tutoring requests, tutor decisions, recurring tutor availability, session completion, tutoring ratings and tutor sorting. Sprint 3 added `TutorAvailability`, `TutoringRating`, completed-session handling and rating/popularity ordering.
- **notifications:** manages the user's notification list and unread count. Django signals observe `TutoringRequest` creation and status changes to create notifications for tutors and students for RF-19 and RF-20.
- **config:** contains project-wide settings, URL routing, middleware and environment-based configuration used by all applications.

**Changes from Deliverable 2:**

- Added the `notifications` application and its dependency on `TutoringRequest` events.
- Added material download tracking and material ratings for RF-13 and RF-14.
- Added tutor availability management for RF-15.
- Added completed tutoring-session ratings for RF-17.
- Added tutor sorting by rating/review count for RF-18.
- Added notification flows for RF-19 and RF-20.
- Confirmed the materials module includes the `search_materials` flow used by RF-05 and RF-06.
- Updated the tutoring module to include request completion as a prerequisite for rating a session.

---
 
### 1.3 Data Model
 
> ⚠️ **FALTANTE (GIS-3 — Gisel):** modelo **relacional** hecho en **GenMyModel** (la plantilla exige esa herramienta).
> - Incluir las 9 tablas actuales con tipos de datos, PK, FK, cardinalidad y la tabla intermedia `tutoring_tutorprofile_subjects` (corrección del docente al Deliverable 2).
> - Agregar las tablas nuevas del Sprint 3 (calificaciones de materiales y de tutorías, descargas, disponibilidad del tutor, notificaciones), con los nombres reales de los modelos cuando estén en `main`.
> - Escribir debajo, de forma explícita, **qué cambió** frente al Deliverable 2.
 
**Changes from Deliverable 2:**

<a href="https://github.com/user-attachments/assets/b0fab3f1-32aa-4cde-888a-f8fe6d020109" target="_blank">
  <img style="max-width: 100%; height: auto;" alt="Diagrama detallado" src="https://github.com/user-attachments/assets/b0fab3f1-32aa-4cde-888a-f8fe6d020109" />
</a>
<br>

*Click the diagram to open it in full size.*

**Changes from the previous version:** extended the relational model with the material feedback flow (`materials_materialdownload` for RF-14 and `materials_materialrating` for RF-13), the tutoring scheduling and feedback flow (`tutoring_tutoravailability` for RF-15 and `tutoring_tutoringrating` for RF-17/RF-18), and the notifications module (`notifications_notification` for RF-19/RF-20). The `tutoring_tutoringrequest` entity now carries the full session lifecycle (`scheduled_at`, `mode`, `message`, `status`, timestamps).

#### Entity Descriptions

##### accounts_university

`accounts_university` represents an institution available in StudyBank. A university may offer multiple academic programs, be associated with multiple users, and be associated with multiple study materials.

| Column | Type | Key |
|---|---|---|
| `id` | INT | PK |
| `name` | VARCHAR(150), UNIQUE | — |

##### accounts_program

`accounts_program` represents an academic program or major offered by a university. Each program belongs to one university, while one university may offer multiple programs.

| Column | Type | Key |
|---|---|---|
| `id` | INT | PK |
| `university_id` | INT | FK → `accounts_university` |
| `name` | VARCHAR(150) | — |

##### accounts_user

`accounts_user` represents a registered person on the platform. StudyBank uses the institutional email as the authentication identifier instead of a username. A user may belong to a university and a program, upload materials, have one tutor profile, submit tutoring requests as a student, rate and download materials, rate completed tutoring sessions, and receive notifications. `university` and `program` may remain empty when the account is created.

| Column | Type | Key |
|---|---|---|
| `id` | INT | PK |
| `program_id` | INT, NULL | FK → `accounts_program` |
| `university_id` | INT, NULL | FK → `accounts_university` |
| `password` | VARCHAR(128) | — |
| `last_login` | DATETIME, NULL | — |
| `is_superuser` | BOOL | — |
| `first_name` | VARCHAR(150) | — |
| `last_name` | VARCHAR(150) | — |
| `is_staff` | BOOL | — |
| `is_active` | BOOL | — |
| `date_joined` | DATETIME | — |
| `email` | VARCHAR(254), UNIQUE | — |
| `profile_picture` | VARCHAR(100), NULL | — |

##### materials_course

`materials_course` represents a course associated with study materials (e.g. Calculus I, Databases, Operating Systems). A course may be associated with multiple materials.

| Column | Type | Key |
|---|---|---|
| `id` | INT | PK |
| `name` | VARCHAR(150) | — |

##### materials_material

`materials_material` represents a study resource uploaded by a user (notes, exams, summaries, lab reports, documents or images). A material belongs to one uploader, one course, and one university. It may be downloaded and rated by multiple users.

| Column | Type | Key |
|---|---|---|
| `id` | INT| PK |
| `course_id` | INT | FK → `materials_course` |
| `university_id` | INT | FK → `accounts_university` |
| `uploaded_by_id` | INT| FK → `accounts_user` |
| `title` | VARCHAR(200) | — |
| `description` | TEXT, NULL | — |
| `file_type` | VARCHAR(20) | — |
| `file` | VARCHAR(100) | — |
| `uploaded_at` | DATETIME | — |

##### materials_materialdownload (RF-14)

`materials_materialdownload` records that a user downloaded a material. It enables the "Most Downloaded" ranking and gates the ability to rate a material. Each (material, user) pair is unique; repeated downloads update the counter and timestamp instead of creating new rows.

| Column | Type | Key |
|---|---|---|
| `id` | INT | PK |
| `material_id` | INT | FK → `materials_material` (CASCADE) |
| `user_id` | INT | FK → `accounts_user` (CASCADE) |
| `first_downloaded_at` | DATETIME | — |
| `last_downloaded_at` | DATETIME | — |
| `times_downloaded` | INT | — (DEFAULT 1) |
| — | — | UNIQUE (`material_id`, `user_id`) |

##### materials_materialrating (RF-13)

`materials_materialrating` stores a 1-to-5 star rating a user gives to a material. Each user may rate a given material only once; the rating can be updated afterwards.

| Column | Type | Key |
|---|---|---|
| `id` | INT | PK |
| `material_id` | INT | FK → `materials_material` (CASCADE) |
| `user_id` | INT | FK → `accounts_user` (CASCADE) |
| `score` | SMALLINT | — (CHECK 1–5) |
| `created_at` | DATETIME | — |
| `updated_at` | DATETIME | — |
| — | — | UNIQUE (`material_id`, `user_id`) |

##### tutoring_subject

`tutoring_subject` represents a subject that a tutor can offer (e.g. Calculus, Programming, Physics). Maintained as a fixed catalog through the Django administration panel.

| Column | Type | Key |
|---|---|---|
| `id` | INT | PK |
| `name` | VARCHAR(100), UNIQUE | — |

##### tutoring_tutorprofile

`tutoring_tutorprofile` extends a registered user with tutoring capabilities. Each tutor profile belongs to exactly one user (one-to-one), may offer one or more subjects, defines weekly availability slots, holds an approval status, and is hidden from tutor searches until approved.

| Column | Type | Key |
|---|---|---|
| `id` | INT | PK |
| `user_id` | INT, UNIQUE | FK → `accounts_user` (one-to-one) |
| `is_approved` | BOOL | — |

##### tutoring_tutorprofile_subjects (intermediate / junction table)

`tutoring_tutorprofile_subjects` is the **junction table** that implements the many-to-many relationship between `tutoring_tutorprofile` and `tutoring_subject`. Each row links one tutor profile to one subject, and the pair must be unique.

| Column | Type | Key |
|---|---|---|
| `id` | INT | PK |
| `tutorprofile_id` | INT| FK → `tutoring_tutorprofile` |
| `subject_id` | INT| FK → `tutoring_subject` |
| — | — | UNIQUE (`tutorprofile_id`, `subject_id`) |

##### tutoring_tutoravailability (RF-15)

`tutoring_tutoravailability` represents a recurring weekly time slot during which a tutor is available. Each slot belongs to one tutor profile. Slots must be unique per tutor, day and time range.

| Column | Type | Key |
|---|---|---|
| `id` | INT | PK |
| `tutor_id` | INT | FK → `tutoring_tutorprofile` (CASCADE) |
| `day_of_week` | SMALLINT | — (0 = Monday … 6 = Sunday) |
| `start_time` | TIME | — |
| `end_time` | TIME | — |
| `is_active` | BOOL | — (DEFAULT true) |
| — | — | UNIQUE (`tutor_id`, `day_of_week`, `start_time`, `end_time`) |

##### tutoring_tutoringrequest

`tutoring_tutoringrequest` represents a session request sent by a student to a tutor for a specific subject. It belongs to one student (`accounts_user`), one tutor (`tutoring_tutorprofile`), and one subject (`tutoring_subject`, `on_delete=PROTECT`, so a subject cannot be deleted while tutoring requests reference it).

| Column | Type | Key |
|---|---|---|
| `id` | INT | PK |
| `student_id` | INT | FK → `accounts_user` |
| `tutor_id` | INT | FK → `tutoring_tutorprofile` |
| `subject_id` | INT | FK → `tutoring_subject` (PROTECT) |
| `scheduled_at` | DATETIME | — |
| `mode` | VARCHAR(20) | — (in_person or virtual) |
| `message` | TEXT | — (max 500) |
| `status` | VARCHAR(20) | — (pending default, accepted, rejected, completed) |
| `created_at` | DATETIME | — |
| `updated_at` | DATETIME | — |

##### tutoring_tutoringrating (RF-17 / RF-18)

`tutoring_tutoringrating` stores the rating and feedback a student leaves after a completed tutoring session. It is tied one-to-one to a tutoring request, and references the student and the tutor profile involved.

| Column | Type | Key |
|---|---|---|
| `id` | INT | PK |
| `tutoring_request_id` | INT, UNIQUE | FK → `tutoring_tutoringrequest` (one-to-one, CASCADE) |
| `student_id` | INT | FK → `accounts_user` (CASCADE) |
| `tutor_id` | INT | FK → `tutoring_tutorprofile` (CASCADE) |
| `score` | SMALLINT | — (CHECK 1–5) |
| `feedback` | TEXT | — (max 1000) |
| `created_at` | DATETIME | — |

##### notifications_notification (RF-19 / RF-20)

`notifications_notification` represents an in-app notification delivered to a user (e.g. a new tutoring request, a status change, or a system message). It always targets one recipient and may optionally reference the tutoring request that triggered it.

| Column | Type | Key |
|---|---|---|
| `id` | INT | PK |
| `recipient_id` | INT | FK → `accounts_user` (CASCADE) |
| `tutoring_request_id` | INT, NULL | FK → `tutoring_tutoringrequest` (CASCADE) |
| `message` | VARCHAR(255) | — |
| `link` | VARCHAR(200) | — (may be empty) |
| `is_read` | BOOL | — (DEFAULT false) |
| `created_at` | DATETIME | — |

#### Relationships Summary

| Source entity | Cardinality | Target entity | Description |
|---|---|---|---|
| `accounts_university` | 1 : N | `accounts_program` | A university may offer multiple programs. |
| `accounts_university` | 1 : N | `accounts_user` | Multiple users may belong to one university. |
| `accounts_program` | 1 : N | `accounts_user` | Multiple users may belong to one program. |
| `accounts_user` | 1 : N | `materials_material` | A user may upload multiple materials. |
| `accounts_university` | 1 : N | `materials_material` | Multiple materials may belong to one university. |
| `materials_course` | 1 : N | `materials_material` | Multiple materials may belong to one course. |
| `materials_material` | 1 : N | `materials_materialdownload` | A material may be downloaded by multiple users. |
| `accounts_user` | 1 : N | `materials_materialdownload` | A user may download multiple materials. |
| `materials_material` | 1 : N | `materials_materialrating` | A material may be rated by multiple users. |
| `accounts_user` | 1 : N | `materials_materialrating` | A user may rate multiple materials. |
| `accounts_user` | 1 : 1 | `tutoring_tutorprofile` | A user may have at most one tutor profile. |
| `tutoring_tutorprofile` | 1 : N | `tutoring_tutorprofile_subjects` | A tutor profile links to many subject rows. |
| `tutoring_subject` | 1 : N | `tutoring_tutorprofile_subjects` | A subject links to many tutor-profile rows. |
| `tutoring_tutorprofile` ↔ `tutoring_subject` | N : M |  `tutoring_tutorprofile_subjects` | Tutors may offer several subjects and subjects may have several tutors — resolved through the junction table. |
| `tutoring_tutorprofile` | 1 : N | `tutoring_tutoravailability` | A tutor profile defines multiple weekly availability slots. |
| `accounts_user` | 1 : N | `tutoring_tutoringrequest` | A user may submit multiple tutoring requests as a student. |
| `tutoring_tutorprofile` | 1 : N | `tutoring_tutoringrequest` | A tutor may receive multiple tutoring requests. |
| `tutoring_subject` | 1 : N | `tutoring_tutoringrequest` | A subject may be referenced by multiple tutoring requests. |
| `tutoring_tutoringrequest` | 1 : 1 | `tutoring_tutoringrating` | A tutoring request may have at most one rating. |
| `accounts_user` | 1 : N | `tutoring_tutoringrating` | A student may author multiple tutoring ratings. |
| `tutoring_tutorprofile` | 1 : N | `tutoring_tutoringrating` | A tutor may receive multiple tutoring ratings. |
| `accounts_user` | 1 : N | `notifications_notification` | A user may receive multiple notifications. |
| `tutoring_tutoringrequest` | 1 : N | `notifications_notification` | A tutoring request may trigger multiple notifications (optional, nullable). |

#### Course and Subject Separation

`materials_course` and `tutoring_subject` are maintained as separate catalogs:

- `materials_course` is used by the study materials module.
- `tutoring_subject` is used by the tutoring module.

This separation lets both modules be developed independently. A future refactor may unify both entities if the team determines that they represent the same academic concept.

#### Current Implementation Status

The following tables are currently implemented:

- `accounts_university`
- `accounts_program`
- `accounts_user`
- `materials_course`
- `materials_material`
- `materials_materialdownload`
- `materials_materialrating`
- `tutoring_subject`
- `tutoring_tutorprofile`
- `tutoring_tutorprofile_subjects`
- `tutoring_tutoravailability`
- `tutoring_tutoringrequest`
- `notifications_notification`

The following table is implemented in a feature branch and not yet merged into `main`:

- `tutoring_tutoringrating` (RF-17 / RF-18)

Implementation status is tracked through GitHub Issues, Pull Requests, and the project board.

 
---
 
## 2. Corporate Image

### Website Logo preview

<p align="center">
  <img src="https://github.com/user-attachments/assets/69c8eb42-52bd-4740-87e6-a502b1d8da4e" alt="StudyBank" width="450">
</p>

### Official StudyBank Logo

<p align="center">
  <img src="https://github.com/user-attachments/assets/93afa1fe-2fc1-4004-9ce8-6935afa5deb4" alt="StudyBank Logo" width="400">
</p>

---

### Slogan

#### "Less Searching. More Learning. Greater Success."

---

### Color Palette

Colors currently defined in the project's stylesheet (`static/css/styles.css`, `:root` block):

| Swatch | Color | CSS variable | Hex | Use |
|---|---|---|---|---|
| ![#1a1d24](https://placehold.co/24x24/1a1d24/1a1d24.png) | Ink | `--ink` | `#1a1d24` | Main background |
| ![#242832](https://placehold.co/24x24/242832/242832.png) | Ink soft | `--ink-soft` | `#242832` | Surfaces and cards |
| ![#f5f2e9](https://placehold.co/24x24/f5f2e9/f5f2e9.png) | Paper | `--paper` | `#f5f2e9` | Main text |
| ![#a8a89c](https://placehold.co/24x24/a8a89c/a8a89c.png) | Paper dim | `--paper-dim` | `#a8a89c` | Secondary text |
| ![#e0a458](https://placehold.co/24x24/e0a458/e0a458.png) | Amber | `--amber` | `#e0a458` | Accent and highlights |
| ![#c47f2e](https://placehold.co/24x24/c47f2e/c47f2e.png) | Amber deep | `--amber-deep` | `#c47f2e` | Accent hover state |
| ![#333744](https://placehold.co/24x24/333744/333744.png) | Line | `--line` | `#333744` | Borders |
| ![#7fa88a](https://placehold.co/24x24/7fa88a/7fa88a.png) | OK | `--ok` | `#7fa88a` | Success states |
| ![#c96b6b](https://placehold.co/24x24/c96b6b/c96b6b.png) | Danger | `--danger` | `#c96b6b` | Error states |

**Typography:** Fraunces for headings and the brand name; Inter for interface text. Both are loaded from Google Fonts in `base.html` (Fraunces 400/600/900, Inter 400/500/600).
 
### Corporate Image Evidences

The following screenshots show how the StudyBank logo, slogan and color palette are applied consistently across the web application.

<p align="center">
  <img src="https://github.com/user-attachments/assets/3edf7bbe-8703-4d54-8dc8-5e170c8370f4" alt="Corporate image evidence 1" width="800">
  <br>
  <em>Evidence 1: Logo, slogan and color palette in the application.</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/62171a54-0c2c-49cf-b353-f1c25f0119b9" alt="Corporate image evidence 2" width="800">
  <br>
  <em>Evidence 2: Logo, slogan and color palette in the application.</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/2aac9460-f843-4d37-bf8a-fdc7719f4c4b" alt="Corporate image evidence 3" width="800">
  <br>
  <em>Evidence 3: Logo, slogan and color palette in the application.</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/90b56521-2df7-4621-9e1d-8b5b4d503299" alt="Corporate image evidence 4" width="800">
  <br>
  <em>Evidence 4: Logo, slogan and color palette in the application.</em>
</p>
 
---
 
## 3. Repository
 
- Repository: [svasquezs1/StudyBank-web](https://github.com/svasquezs1/StudyBank-web)
- Instructions to run the project: [README](https://github.com/svasquezs1/StudyBank-web/blob/main/README.md)
- Required libraries: [requirements.txt](https://github.com/svasquezs1/StudyBank-web/blob/main/requirements.txt)
> ⚠️ **FALTANTE (los tres):**
> - Hasta hoy no hay commits del Sprint 3 en `main`. La plantilla pide commits de **cada** integrante con mensajes descriptivos.
> - Si se agregan librerías nuevas, actualizar `requirements.txt`.
> - Actualizar el README con las funcionalidades nuevas del sprint.
> - Al cierre del sprint, agregar aquí la tabla de commits por integrante (como en Deliverable 2).
 
---
 
## 4. Video
 
> ⚠️ **FALTANTE (Sebastián: pitch y edición · Gisel: evidencia de usuarios):** video de **4 a 5 minutos** en el que aparezcan los tres integrantes, con esta estructura:
>
> | Parte | Duración | Contenido |
> |---|---|---|
> | Pitch, presentado por **un solo integrante** | 1 min | Integrantes, nombre del proyecto, problema, solución, dónde están y a dónde quieren llegar |
> | Requisitos del sprint | 1 min | Explicación breve de los requisitos, **sin leerlos** |
> | Evidencia | 2 min | Demostración de que se cumplieron los requisitos planeados |
> | Percepción del Product Owner o de usuarios | 1 min | Evidencia de lo que opinan el Product Owner o usuarios potenciales |
>
> Pendiente definir quién actúa como Product Owner y agendar la sesión con usuarios.
 
**Video link:**
 
> ⚠️ **FALTANTE**
 
---
 
## 5. Project Management
 
### 5.1 Backlog
 
- [Project Board](https://github.com/users/svasquezs1/projects/2)
- [Requirements](Requirements) — status, sprint, and responsible person for every requirement.
Requirements planned for Sprint 3:
 
| Issue | Requirement | Priority | Responsible | Status |
|---|---|---|---|---|
| [#14](https://github.com/svasquezs1/StudyBank-web/issues/14) | RF-13 — Rate a downloaded material | Should | Gisel | To Do |
| [#15](https://github.com/svasquezs1/StudyBank-web/issues/15) | RF-14 — Materials sorted by rating | Should | Gisel | To Do |
| [#16](https://github.com/svasquezs1/StudyBank-web/issues/16) | RF-15 — Tutor availability | Should | Samuel | ✅ Done — PR #68 |
| [#17](https://github.com/svasquezs1/StudyBank-web/issues/17) | RF-16 — Tutor profile with average rating | Should | Sebastián | To Do |
| [#18](https://github.com/svasquezs1/StudyBank-web/issues/18) | RF-17 — Rate a completed tutoring session | Should | Samuel | ✅ Done — PR #69 |
| [#19](https://github.com/svasquezs1/StudyBank-web/issues/19) | RF-18 — Tutors sorted by rating | Should | Samuel | ✅ Implemented — PR #70 via #69; issue #19 still open |
| [#20](https://github.com/svasquezs1/StudyBank-web/issues/20) | RF-19 — Notify tutor of a new request | Should | Sebastián | To Do |
| [#21](https://github.com/svasquezs1/StudyBank-web/issues/21) | RF-20 — Notify student of the decision | Should | Sebastián | To Do |
 
The acceptance criteria of each requirement are in its GitHub issue.
 
> ⚠️ **FALTANTE (los tres):**
> - **Tareas:** la plantilla pide tareas por requisito. Agregarlas en cada issue como lista de verificación (por ejemplo: modelo y migración, vista, plantilla, pruebas).
> - **Estado:** actualizar la columna de estado a medida que avanza el sprint, tanto aquí como en el Project Board.
> - **Estructura de los requisitos:** la plantilla pide los requisitos "en la estructura solicitada". Los textos de RF-13 a RF-20 deben tener criterio de validación (ver 7.3).
 
### 5.2 Weekly Meetings
 
See [Weekly Meetings — Sprint 3](Weekly-Meetings#sprint-3).
 
> 🔄 **PARTIAL:**
> - Samuel completed his individual answers for Sprint 3 (10/09, 17/09, 24/09, 01/10 and 08/10). Sebastián and Gisel still need to complete their individual answers using the questions required by the template.
> - **Reuniones con el Product Owner** (la plantilla exige registrarlas).
> - **Seguimientos con los gerentes de proyecto**, incluida la reunión del reporte de semáforo, con su fecha real.
 
### 5.3 Retrospective
 
See [Retrospectives — Sprint 3](Retrospectives).
 
> ✅ **DONE:** Sprint 1, Sprint 2 and Sprint 3 retrospective answers are documented on [Retrospectives](Retrospectives), using the three required questions.
 
---
 
## 6. Sprint Review
 
> ⚠️ **FALTANTE:** se hace en clase.
> 1. Pitch presentado por un solo integrante (Sebastián).
> 2. Demo de los requisitos del sprint por los integrantes, mostrando los de mayor valor para el producto final.
 
---
 
## 7. Corrections to Previous Deliverables
 
### 7.1 Corrections to Deliverable 2
 
Corrections requested by the instructor on [Deliverable 2](Deliverable-2), applied during Sprint 3.
 
| Correction | Where it is applied | Responsible | Status |
|---|---|---|---|
| Relational data model with data types and the intermediate table between TutorProfile and Subject | [1.3 Data Model](#13-data-model) | Gisel | ⚠️ Pending |
| Technology versions in the deployment diagram | [1.1 Deployment Diagram](#11-deployment-diagram) | Sebastián | ⚠️ Pending |
| Mockups of the Sprint 2 views | [7.2 Mockups](#72-mockups) | Sebastián, Gisel, Samuel | ✅ Done — RF-03, RF-05/RF-06, RF-11 and RF-12 mockups documented |
| Pitch by a single member and 4–5 minute length | [4. Video](#4-video) | Sebastián | ⚠️ Pending |
| Requirements with status, sprint, and responsible person | [Requirements](Requirements) | Sebastián | ⚠️ Pending |
| Weekly meetings answered individually, including 03/09/2026 | [Weekly Meetings](Weekly-Meetings) | Sebastián, Gisel, Samuel | 🔄 Samuel completed; Sebastián/Gisel still need their individual answers |
| Sprint 1 and Sprint 2 retrospectives | [Retrospectives](Retrospectives) | Sebastián, Gisel, Samuel | ✅ Done — retrospectives documented |
| Traceability: RF-06 merged without a pull request; unified Git identities | Repository (`.mailmap`, branch protection, comment on issue #7) | Sebastián, Gisel | ⚠️ Pending |
| Course filter missing on the materials list; materials list without login | Repository (branch `fix/materials-list-filter`) | Gisel | 🔄 In progress — commit `55765e2` (01/10/2026), not yet merged |
 
> ⚠️ Al terminar cada corrección, cambiar su estado a ✅ Done e indicar el PR o la página donde quedó.
 
### 7.2 Mockups
 
Wireframes of the views where the Sprint 2 requirements are reflected. Each mockup answers: **What?** (main content groups), **Where?** (structure of the information), and **How?** (user interaction).
 
### Edit Profile (RF-03)

![Materials Mockup](https://github.com/user-attachments/assets/c14b556f-20a3-4bcb-b889-9cdcd1620cb0)

*   **What?** 
    *   Global navigation bar at the top.
    *   View header with the "Materials" title and a brief description.
    *   Main text search bar.
    *   Filter section with four dropdown menus and an action button.
    *   Result cards displaying the study materials.

*   **Where?** 
    *   The navigation menu is located at the top margin, with the logo on the left and links on the right.
    *   The title and instructions are in the top-left area of the main content section.
    *   The search bar extends horizontally right below the descriptive text.
    *   The filter selectors (University, Program, Course, and Topic) are aligned in a horizontal row alongside the "Filter" button.
    *   Search results appear at the bottom organized in card format, showing the document title, author, format (e.g., PDF), rating, and the download button.

*   **How?** 
    *   The student can type directly into the search bar to find a material by its name.
    *   The user can use the dropdown menus to narrow the search hierarchically (for example, exclusively selecting Universidad EAFIT, followed by their academic program, course, and specific topic).
    *   The user clicks the yellow "Filter" button to apply the criteria and update the results.
    *   The user reviews the materials and clicks the "Download" button on the corresponding card to download the file to their device.
 
#### Search and Filter Materials (RF-05, RF-06)
 
![Study Material Mockup](https://github.com/user-attachments/assets/6bd7e9f2-5028-4fbf-bb7b-5e31e6607ee1)

*   **What?** 
    *   Global navigation bar at the top.
    *   View header with the title "Study material" and a descriptive subtitle.
    *   Primary action button labeled "Upload material".
    *   Search and filter area containing a text input field, a course dropdown menu, a "Search" button, and a "Clear" option.
    *   Dynamic text indicator showing the number of search results found.
    *   Result cards displaying the study materials with labels for document type, title, course, university (Universidad EAFIT), uploader email, and an action button.
    *   Footer containing the platform name and academic project details.

*   **Where?** 
    *   The navigation menu is horizontally aligned at the top edge of the screen.
    *   The section title and its description are located in the top-left area of the main content section.
    *   The "Upload material" button is positioned directly below the descriptive text on the left.
    *   The search bar, course dropdown, and search controls are aligned horizontally on the right side, opposite the main title.
    *   The results count message is placed centrally, just above the material cards.
    *   The material result cards are arranged in a grid layout in the lower central area.
    *   The footer is placed at the very bottom margin of the page.

*   **How?** 
    *   The student clicks the "Upload material" button to navigate to the resource submission form.
    *   The user types keywords into the search input and selects a specific course from the dropdown menu to filter the content.
    *   The user clicks the "Search" button to execute the query, which updates the view and displays a confirmation message with the active search parameters.
    *   The user clicks the "Clear" text link next to the search button to reset all active filters.
    *   The user clicks the "View Details" button on a specific card to access the full information of that particular document or exam.
 
#### Tutoring Request (RF-11)
 
This flow is composed of two main views: finding a tutor and filling out the request form.

#### Part 1: Find a Tutor View

![Find a Tutor Mockup](https://github.com/user-attachments/assets/02b5770f-020e-410b-9992-9eb4b0e93fc0)

*   **What?** 
    *   Global navigation bar at the top.
    *   Header with the section label "TUTOR SEARCH", the main title "Find a tutor", and a brief description.
    *   Search controls featuring a "Subject" dropdown menu and a "Search" button.
    *   A result card displaying an approved tutor.
    *   The tutor result card contains the tutor's email address (`svasquezs1@eafit.edu.co`), the subject they teach ("Calculo 3"), and a "Request tutoring" action button.

*   **Where?** 
    *   The navigation menu is horizontally aligned at the top edge of the screen.
    *   The search form and results are enclosed within a large, centered dark card.
    *   Inside the main container, the title and subtitle are located at the top left.
    *   The subject dropdown and the "Search" button are horizontally aligned directly below the subtitle.
    *   The tutor result card is nested inside the main container, positioned below the search controls.
    *   Inside the result card, the tutor's email is aligned to the left, the subjects to the right, and the action button spans the bottom.

*   **How?** 
    *   The user interacts with the "Subject" dropdown menu to filter the list of tutors.
    *   The user clicks the "Search" button to execute the query and display matching tutors.
    *   The user clicks the "Request tutoring" button on a specific tutor's card to proceed to the session request form.

---

#### Part 2: Request Tutoring Form View

![Request Tutoring Mockup](https://github.com/user-attachments/assets/737561b6-86b5-4642-9160-1d15d120ce84)

*   **What?** 
    *   Global navigation bar at the top.
    *   Main container card for the tutoring request form.
    *   Header featuring the label "TUTORING REQUEST", the title "Request tutoring", and text specifying the target tutor's email address[cite: 3].
    *   Form fields including a "Subject" dropdown, a "Preferred date and time" picker, a "Tutoring mode" dropdown, and a "Message for the tutor" text area.
    *   Primary action button labeled "Send request".

*   **Where?** 
    *   The global navigation menu remains at the top margin.
    *   The entire form is enclosed in a dark container centered on the screen.
    *   The titles and target tutor information are located at the top of the container.
    *   The input fields (Subject, Date/Time, Mode, Message) are arranged vertically below the header text.
    *   The "Send request" button is located at the bottom left of the form area.

*   **How?** 
    *   The student uses the "Subject" dropdown to select the specific class they need help with.
    *   The student interacts with the date and time picker inputs to set their preferred schedule for the session.
    *   The student selects the "Tutoring mode" from the provided dropdown list.
    *   The student types specific details or questions in the "Message for the tutor" text box.
    *   The student clicks the yellow "Send request" button to submit the application to the selected tutor.

#### Part 3: My Requests View (Confirmation)

![My Requests Mockup](https://github.com/user-attachments/assets/6949eec2-eff7-4ac2-9bb7-5947ebd0d43c)

*   **What?** 
    *   Global navigation bar at the top.
    *   Header featuring the section label "MY TUTORING REQUESTS" and the main title "My requests".
    *   System feedback message confirming the successful submission: "Tutoring request sent successfully. Your request is waiting for the tutor's response."
    *   A list of request cards displaying the details of the student's tutoring requests.
    *   Each card contains the subject ("Calculo 3"), the target tutor's email, date and time, tutoring mode, current status ("Pending"), and the attached message.

*   **Where?** 
    *   The global navigation menu remains at the top margin.
    *   The title and success message are located at the top of the main central container.
    *   The request cards are vertically stacked below the success message within the container.
    *   Inside each card, the session details are organized into a two-column grid layout.

*   **How?** 
    *   Upon submitting a request, the student is automatically redirected to this view to see the confirmation message.
    *   The student reviews the details of their submitted requests and verifies that the status is set to "Pending" while awaiting the tutor's response.
 
#### Incoming Requests — Accept or Reject (RF-12)

![Incoming Requests Mockup](https://github.com/user-attachments/assets/a99db663-286a-45a7-a1f7-d7b6faff4db6)

*   **What?** 
    *   Global navigation bar at the top.
    *   Header with the section label "TUTORING REQUESTS", the main title "Incoming requests", and a brief descriptive subtitle.
    *   A detailed request card displaying information about a pending tutoring session.
    *   The card data includes the subject ("Calculo 3"), the requesting student's email, date and time, tutoring mode, current status ("Pending"), and a specific message from the student.
    *   Action buttons to respond to the request, labeled "Accept" and "Reject".

*   **Where?** 
    *   The navigation menu is positioned horizontally at the top edge of the screen.
    *   The main title and description are located in the top-left area of the main content container.
    *   The pending request card is placed centrally below the header text.
    *   Inside the card, the session details are organized into a two-column layout.
    *   The "Accept" and "Reject" buttons are vertically stacked in the bottom-left corner of the request card.

*   **How?** 
    *   The tutor reviews the session details, schedule, and student message directly on the card.
    *   The tutor clicks the primary yellow "Accept" button to approve the tutoring session.
    *   Alternatively, the tutor clicks the secondary "Reject" button to decline the student's request.
 
 
### 7.3 Pending Corrections to Deliverable 1
 
Corrections from the instructor's feedback on [Deliverable 1](Deliverable-1) that remained open.
 
> ✅ **DONE (SAM-1 — Samuel):** functional requirements were rewritten in the requested template structure on [Requirements](Requirements), each with a validation criterion and the correct MoSCoW keyword (SHALL / SHOULD / COULD / WON'T). RF-21 to RF-33 were converted from user-story wording and RF-26 now uses COULD.
 
> ✅ **DONE (SAM-1 — Samuel):** non-functional requirements were rewritten on [Requirements](Requirements) using objective wording and explicit verification criteria. Subjective expressions and the negative password-storage statement were removed.
 
> ⚠️ **FALTANTE (GIS-5 — Gisel):** "frequency of use" en los requisitos lógicos de base de datos.
 
> ✅ **DONE (SAM-2 — Samuel; shared with GIS-5):** [Requirements](Requirements) now includes Purpose, Scope, Definitions, References, External Interfaces, Performance Requirements and Design Constraints.