# Project Overview

## Problem

University students often struggle to find reliable study materials and access tutors who can help them understand difficult topics. Study resources are frequently scattered across different platforms, personal chats, cloud folders, and informal groups, making them difficult to locate and verify.

This situation can increase the time students spend searching for academic support, generate unnecessary academic stress, and negatively affect their learning experience.

## Target Group

StudyBank is intended primarily for university students at Universidad EAFIT who:

- Need academic study materials.
- Want to share their own study resources.
- Need tutoring support for difficult subjects.
- Want to register as tutors and offer academic help to other students.

Users are expected to have basic familiarity with web browsers, file uploads, and standard online forms. No specialized technical knowledge or training is required.

## Proposed Solution

StudyBank is a standalone web application designed to centralize academic study materials and connect university students with tutors.

The platform is divided into two main functional areas:

### Study material sharing

Registered users will be able to:

- Upload study materials.
- Associate materials with a subject, university, and file type.
- Search and filter available materials.
- View material details.
- Download academic resources.
- Rate downloaded materials.

### Tutoring

Registered users will be able to:

- Register as tutors.
- Select the subjects they are able to teach.
- Search for approved tutors by subject.

Additional tutoring functions, such as requesting tutoring sessions and accepting or rejecting requests, are planned for later requirements and are not part of the currently implemented functionality.

## Product Perspective

StudyBank is a standalone and self-contained web application. It is not a component of an existing Universidad EAFIT system and does not currently depend on integration with university platforms or third-party academic systems.

The application follows Django's Model-View-Template architecture and is accessed through a responsive web interface.

## System Interfaces

### User interface

Users interact with StudyBank exclusively through a responsive web application accessible from modern desktop and mobile browsers.

The interface follows the shared visual design defined by the team:

- Dark background.
- Amber accent color.
- Fraunces typography for headings.
- Inter typography for general text.
- Consistent navigation bar and footer.

### Hardware interface

StudyBank has no direct hardware dependency. Users only need:

- A device capable of running a modern web browser.
- An internet connection.

### Software interfaces

The project uses the following software components:

- Django as the web framework.
- SQLite as the relational database during the current development stage.
- WhiteNoise for serving static files.
- Cloudflare R2-compatible storage for production file storage when configured.
- Local file storage during development when external storage credentials are not available.

### Communication interface

Communication between the browser and the server takes place through standard HTTP or HTTPS requests.

### Memory

No unusual memory constraints apply. The system runs within the resource limits of the free-tier hosting environment used for deployment (PythonAnywhere).

### Operations

StudyBank operates as a standard request-response web application. There are no background batch jobs, scheduled tasks, or long-running processes in the current scope.

### Site adaptation requirements

Each deployment environment (local development vs. production) is configured exclusively through environment variables (`.env`), including the secret key, debug flag, allowed hosts, and optional Cloudflare R2 credentials. No source code changes are required to adapt the system between environments.

## Environment Configuration

The application is configured through environment variables, including:

- `SECRET_KEY`
- `DEBUG`
- `ALLOWED_HOSTS`
- Optional Cloudflare R2 credentials

This allows the project to run in local and production environments without modifying the source code.

## MVP Scope

The Minimum Viable Product includes or plans to include the following core capabilities:

- User registration using an institutional email.
- User login.
- User profile management.
- Uploading study materials.
- Searching and filtering study materials.
- Viewing and downloading study materials.
- Rating study materials.
- Ranking materials based on ratings.
- Tutor registration.
- Tutor search by subject.

Tutoring requests and their management are part of the broader product scope, but should only be presented as completed once their corresponding requirements have been implemented.

## Out of Scope

The following features are outside the current MVP:

- Online payments.
- Internal messaging.
- Integrated video calls.
- Artificial intelligence features.
- Integration with university information systems.
- Support for institutions other than Universidad EAFIT.

## Limitations

a) **Regulatory policies.** Registration is restricted to institutional email addresses ending in `@eafit.edu.co`; the system does not currently support users from other institutions.

b) **Hardware limitations.** None beyond requiring a device capable of running a modern web browser with internet access.

c) **Interfaces to other applications.** The system depends on Cloudflare R2 for production file storage; if R2 is not configured, file storage falls back to the local filesystem, which is not suitable for a multi-server production deployment.

d) **Parallel operation.** Not applicable; the system does not run in parallel with a legacy system it replaces.

e) **Audit functions.** Not implemented in the current scope. Django's admin panel provides basic staff-only visibility into records, but no dedicated audit log exists yet.

f) **Control functions.** Access to protected actions (uploading material, registering as a tutor, requesting tutoring) is restricted to authenticated users through Django's authentication framework.

g) **Signal handshake protocols.** Not applicable; the system does not communicate with external hardware devices.

h) **Quality requirements.** See the Non-Functional Requirements section in Requirements Specification (usability, performance, security, browser compatibility).

i) **Criticality of the application.** StudyBank is an academic support tool; it does not process financial transactions or safety-critical data. Its failure would inconvenience users but does not pose a safety risk.

j) **Safety and security considerations.** Passwords are stored using Django's default password hashing (PBKDF2); access to protected resources is restricted to authenticated users; tutor profiles require administrative approval before appearing in search results.

k) **Physical/mental considerations.** Not applicable to the current scope of the product.

## Security Considerations

- Passwords are stored using Django's password hashing system.
- Protected actions are restricted to authenticated users.
- Tutor profiles must be approved before appearing in tutor searches.
- Sensitive configuration values are managed through environment variables.

## Business Goals

- Facilitate access to academic study materials.
- Connect students with approved tutors.
- Promote collaborative learning.
- Reduce the time required to find academic resources.
- Improve access to academic support.
- Validate the platform among Universidad EAFIT students.