# Architecture and Diagrams

This page describes the current technical architecture of StudyBank, its main components, dependencies, communication flow, and deployment configuration.

The application is designed as a standalone Django web system and follows the Model-View-Template architectural pattern.

## Index

- [1. Architecture Overview](#1-architecture-overview)
- [2. High-Level Architecture Diagram](#2-high-level-architecture-diagram)
- [Component Diagram](#component-diagram)
- [3. Model-View-Template Pattern](#3-model-view-template-pattern)
- [4. Application Modules](#4-application-modules)
  - [Accounts Module](#accounts-module)
  - [Materials Module](#materials-module)
  - [Tutoring Module](#tutoring-module)
- [5. Request-Response Flow](#5-request-response-flow)
- [6. Tutor Registration Flow](#6-tutor-registration-flow)
- [7. Tutor Search Flow](#7-tutor-search-flow)
- [8. Data Storage](#8-data-storage)
  - [Relational Database](#relational-database)
  - [Static Files](#static-files)
  - [Media Files](#media-files)
- [9. External Software Components](#9-external-software-components)
- [10. Environment Configuration](#10-environment-configuration)
- [11. Deployment Diagram](#11-deployment-diagram)
- [12. Deployment Environments](#12-deployment-environments)
- [13. Security Architecture](#13-security-architecture)
- [14. Interface Design](#14-interface-design)
- [15. Current Architecture Status](#15-current-architecture-status)

---

## 1. Architecture Overview

StudyBank is a self-contained web application composed of three main functional modules:

- User and account management.
- Study material management.
- Tutoring management.

Users access the system through a web browser. Requests are processed by Django, which communicates with the application models and database before returning an HTML response.

The current application does not expose or consume an external public API.

---

## 2. High-Level Architecture Diagram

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
    end

    D --> URL
    URL --> V
    V --> M
    V --> T
    V --> A
    T --> B

    M --> DB[(SQLite Database)]

    S --> W[WhiteNoise Static Files]
    S --> L[Local Media Storage]
    S -. Production configuration .-> R[Cloudflare R2 Storage]
```

---

## Component Diagram

<img width="100%" style="max-width: 900px;" alt="Diagrama de componetes" src="https://github.com/user-attachments/assets/d3dc5b73-d4d7-46c5-9d54-79fd3417a17a" />


The diagram shows three components: **accounts**, **materials**, and **tutoring**, along with their connections. The **accounts** component contains the functions:

- Register a new account using an institutional email (`register`).
- Log in with an institutional email and password (`login`).
- Edit profile data — university, program, and profile picture (`edit_profile`).
- Log out of the current session (`logout`).

The **materials** component contains the functions:

- Upload a study material, associating it with a course, university, and file type (`upload`).
- List all available study materials (`material_list`).
- View the details of a selected material (`material_detail`).
- Download a material (`download_material`).

The **tutoring** component contains the functions:

- Register as a tutor, indicating the subjects offered (`register_tutor`).
- Search for approved tutors by subject (`tutor_search`).
- Request a tutoring session from a tutor, specifying date, time, and mode (`request_tutoring`).
- View the student's own tutoring requests and their status (`my_tutoring_requests`).
- View the tutoring requests received by a tutor (`incoming_tutoring_requests`).
- Accept a pending tutoring request (`accept_tutoring_request`).
- Reject a pending tutoring request (`reject_tutoring_request`).

Additionally, the diagram shows that both **materials** and **tutoring** depend on the `login` function of **accounts**: every function in these two components is restricted to authenticated users, so none of them can be executed without a valid session. This dependency is represented with dashed lines directed to the `login` interface.

Finally, all the functionalities represented in this diagram are explicitly available on the web application through buttons, menus, or other navigation options.

---

## 3. Model-View-Template Pattern

StudyBank follows Django's Model-View-Template pattern.

### Model

Models represent the data and business entities of the application.

Examples include:

- `University`
- `Program`
- `User`
- `Subject`
- `TutorProfile`

Models define:

- Database fields.
- Relationships between entities.
- Data constraints.
- Representation of persisted information.

### View

Views receive HTTP requests, execute the required application logic, interact with models, and select the response to return.

Examples of current tutoring views include:

- Tutor registration.
- Tutor search by subject.

Views also enforce access restrictions through Django authentication decorators such as `login_required`.

### Template

Templates define the HTML presented to users.

The project uses a shared base template that provides:

- Navigation bar.
- Footer.
- Shared styles.
- Page title blocks.
- Reusable layout structure.

Specific templates extend the shared base template.

Examples include:

- Home page.
- User registration page.
- Tutor registration page.
- Tutor search page.

---

## 4. Application Modules

### Accounts Module

The `accounts` module is responsible for:

- Institutional user registration.
- Custom user authentication.
- Universities.
- Academic programs.
- User profile information.
- Profile pictures.

The custom `User` model uses the institutional email address as the login identifier instead of a username.

---

### Materials Module

The `materials` module is intended to support:

- Uploading study materials.
- Searching materials.
- Filtering materials.
- Viewing material details.
- Downloading materials.
- Rating and ranking materials.

Some capabilities may remain under development depending on the current sprint scope.

---

### Tutoring Module

The `tutoring` module currently supports:

- A fixed catalog of subjects.
- Tutor profile registration.
- Selection of one or more subjects.
- Administrative tutor approval.
- Searching approved tutors by subject.

Planned tutoring capabilities include:

- Tutor availability.
- Tutor profile details.
- Tutoring requests.
- Accepting or rejecting requests.
- Session ratings.
- Notifications.

---

## 5. Request-Response Flow

The following diagram represents the standard request flow in StudyBank:

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant URLRouter as Django URL Router
    participant View as Django View
    participant Model as Django Model
    participant Database
    participant Template

    User->>Browser: Selects an action
    Browser->>URLRouter: Sends HTTP request
    URLRouter->>View: Resolves URL
    View->>Model: Executes application logic
    Model->>Database: Reads or writes data
    Database-->>Model: Returns data
    Model-->>View: Returns model objects
    View->>Template: Sends context data
    Template-->>Browser: Returns rendered HTML
    Browser-->>User: Displays the page
```

---

## 6. Tutor Registration Flow

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant View as register_tutor View
    participant Form as TutorRegistrationForm
    participant TutorProfile
    participant Database

    User->>Browser: Opens tutor registration
    Browser->>View: GET /tutoring/register/
    View->>Form: Creates empty form
    Form-->>Browser: Displays available subjects

    User->>Browser: Selects subjects and submits
    Browser->>View: POST selected subjects
    View->>Form: Validates submitted data

    alt Form is valid
        Form->>TutorProfile: Creates tutor profile
        TutorProfile->>Database: Saves user and subjects
        Database-->>View: Tutor profile created
        View-->>Browser: Redirects to Home
    else Form is invalid
        View-->>Browser: Displays validation errors
    end
```

A tutor profile is created with `is_approved = False`. An administrator must approve it before the tutor appears in search results.

---

## 7. Tutor Search Flow

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant View as tutor_search View
    participant TutorProfile
    participant Database

    User->>Browser: Opens tutor search
    Browser->>View: GET /tutoring/search/
    View->>Database: Requests approved tutors
    Database-->>View: Returns approved tutor profiles
    View-->>Browser: Displays tutors

    User->>Browser: Selects a subject
    Browser->>View: GET with subject parameter
    View->>Database: Filters approved tutors by subject
    Database-->>View: Returns matching tutors
    View-->>Browser: Displays filtered results
```

Only tutor profiles with `is_approved = True` are included in the results.

---

## 8. Data Storage

### Relational Database

StudyBank currently uses SQLite as its relational database engine.

SQLite stores:

- User accounts.
- Universities.
- Academic programs.
- Tutor profiles.
- Subjects.
- Relationships between tutors and subjects.
- Other application records as modules are implemented.

SQLite is appropriate for local development and the current academic project stage.

---

### Static Files

Static files include:

- CSS.
- JavaScript.
- Interface images.
- Django administration assets.

WhiteNoise is used to serve static assets directly from the Django application.

The main visual design is stored in:

```text
static/css/styles.css
```

---

### Media Files

Media files include:

- User profile pictures.
- Uploaded study materials.

During local development, media files may be stored in the local filesystem.

For production, the project is prepared to use Cloudflare R2 through an S3-compatible storage interface when the required credentials are configured.

---

## 9. External Software Components

StudyBank depends on the following software components:

| Component | Purpose |
|---|---|
| Python | Main programming language |
| Django | Web framework |
| SQLite | Relational database |
| WhiteNoise | Static file serving |
| Pillow | Image processing support |
| django-storages | External storage integration |
| boto3 | S3-compatible storage communication |
| Cloudflare R2 | Optional production media storage |
| GitHub | Source control, issues, pull requests, Wiki and project board |

---

## 10. Environment Configuration

StudyBank uses environment variables to separate configuration from source code.

Important variables include:

```text
SECRET_KEY
DEBUG
ALLOWED_HOSTS
```

Optional production storage variables include Cloudflare R2 credentials and bucket configuration.

This approach allows the same source code to be used across local and production environments without placing sensitive information directly in the repository.

An example configuration file is provided through:

```text
.env.example
```

Actual `.env` files and secret values must not be committed to GitHub.

---
## 11. Deployment Diagram

<img width="100%" alt="Deployment Diagram" src="https://github.com/user-attachments/assets/fad5c470-2f5c-45b9-aa35-a264701fda37" />

The deployment diagram shows two main types of devices: the client (on the left) and the server (in the center), where the application
runs.

The **client device** is the access point from which users connect to the application. Since it is a web application, users can access it from computers and mobile devices. Each type of device is represented as an independent node, and each operating system has a web browser installed, which allows access to the application.

The **server device**, named `PythonAnywhere Server`, hosts the application. Since it will be deployed on PythonAnywhere, the operating system is specified as Linux. The elements that must be installed on the server are also listed: the programming language, the package manager, the version control system, and the project's components — the web framework and the required libraries (`Pillow`, `django-storages`, `boto3`, `whitenoise`, `python-dotenv`).

The diagram also includes the **project's apps**, which correspond to the application's modules: `accounts`, `materials`, and `tutoring`. It also indicates the file that contains the list of project dependencies (`requirements.txt`).

Finally, the database used is specified — SQLite3 — along with the tables that will be created in the web application, grouped by the app that owns them: `University`, `Program`, and `User` (accounts); `Course` and `Material` (materials); `Subject`, `TutorProfile`, and `TutoringRequest` (tutoring).

The `Cloudflare R2` device is represented without internal details, as it is only used conditionally in production when the corresponding credentials are configured; in local development, uploaded files are stored on the local filesystem instead.

---
## 12. Deployment Environments

### Local Development

The local environment uses:

- Python virtual environment.
- Django development server.
- SQLite database.
- Local media storage.
- Environment variables for local configuration.

The local server is started with:

```bash
python manage.py runserver
```

It is accessed through:

```text
http://127.0.0.1:8000/
```

The Django development server is used only for development and testing.

### Production

A production environment is expected to use:

- HTTPS.
- `DEBUG=False`.
- A secure `SECRET_KEY`.
- Explicitly configured allowed hosts.
- Persistent media storage.
- Cloudflare R2 when configured.
- A production-compatible WSGI or ASGI server.

The specific production deployment platform must be documented once the final deployment environment is confirmed.

---

## 13. Security Architecture

StudyBank applies the following security controls:

- Password hashing through Django authentication.
- Institutional email validation.
- Unique email addresses.
- Authentication-required views.
- Django CSRF protection in forms.
- Environment variables for secret configuration.
- Tutor approval before public appearance in searches.
- Restricted Django administration access.
- Separation of development and production settings.

Passwords are never stored as plain text.

---

## 14. Interface Design

The user interface follows a shared design system:

- Dark visual theme.
- Amber accent colors.
- Fraunces font for headings.
- Inter font for regular interface text.
- Shared navigation bar.
- Shared footer.
- Reusable buttons and cards.
- Responsive layouts.

The base interface structure is defined in:

```text
templates/base.html
```

All main application pages should extend this shared template to maintain consistent navigation and presentation.

---

## 15. Current Architecture Status

The following components are currently implemented:

- Django project configuration.
- Custom user model.
- Institutional email validation.
- User registration.
- Shared navigation and visual design.
- University and program entities.
- Tutor registration.
- Subject selection.
- Administrative tutor approval.
- Tutor search by subject.
- Django administration integration.

The following components remain planned or under development:

- Complete material management.
- Material ratings and rankings.
- Tutor availability.
- Tutor profile details.
- Tutoring requests.
- Request acceptance and rejection.
- Notifications.
- Tutoring session ratings.
- Final production deployment.

Architecture and implementation status are tracked through GitHub Issues, Pull Requests, and the project board.