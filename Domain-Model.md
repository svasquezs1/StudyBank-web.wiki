# Domain Model

This page describes the main entities of StudyBank and the relationships between them.

The domain model reflects the current structure of the project and distinguishes between implemented entities and entities planned for later iterations.

---

## Entity-Relationship Diagram

```mermaid
erDiagram
    UNIVERSITY ||--o{ PROGRAM : "offers"
    UNIVERSITY ||--o{ USER : "attended by"
    PROGRAM ||--o{ USER : "enrolled in"

    UNIVERSITY ||--o{ MATERIAL : "associated with"
    COURSE ||--o{ MATERIAL : "categorizes"
    USER ||--o{ MATERIAL : "uploads"

    USER ||--o| TUTORPROFILE : "has"
    TUTORPROFILE }o--o{ SUBJECT : "offers"

    UNIVERSITY {
        int id PK
        string name
    }

    PROGRAM {
        int id PK
        string name
        int university_id FK
    }

    USER {
        int id PK
        string email
        string password
        int university_id FK
        int program_id FK
        image profile_picture
    }

    COURSE {
        int id PK
        string name
    }

    MATERIAL {
        int id PK
        string title
        text description
        int uploaded_by_id FK
        int course_id FK
        int university_id FK
        string file_type
        file file
        datetime uploaded_at
    }

    SUBJECT {
        int id PK
        string name
    }

    TUTORPROFILE {
        int id PK
        int user_id FK
        boolean is_approved
    }
```

---

## Entity Descriptions

### University

`University` represents an institution available in StudyBank.

A university may:

- Offer multiple academic programs.
- Be associated with multiple users.
- Be associated with multiple study materials.

Main attribute:

- `name`: unique name of the university.

---

### Program

`Program` represents an academic program or major offered by a university.

Each program belongs to one university, while one university may offer multiple programs.

Main attributes:

- `name`: name of the academic program.
- `university_id`: foreign key referencing `University`.

---

### User

`User` represents a registered person on the platform.

StudyBank uses the institutional email as the authentication identifier instead of a username.

A user may:

- Belong to a university.
- Belong to an academic program.
- Upload study materials.
- Have one tutor profile.
- Use a profile picture.

Main attributes:

- `email`: unique institutional email ending in `@eafit.edu.co`.
- `password`: securely hashed user password.
- `university_id`: optional foreign key referencing `University`.
- `program_id`: optional foreign key referencing `Program`.
- `profile_picture`: optional user profile image.

The current implementation allows `university` and `program` to remain empty when a user account is created.

---

### Course

`Course` represents a course associated with study materials.

Examples include:

- Calculus I.
- Databases.
- Operating Systems.
- Artificial Intelligence.

A course may be associated with multiple materials.

Main attribute:

- `name`: course name.

---

### Material

`Material` represents a study resource uploaded by a user.

Examples include:

- Notes.
- Exams.
- Summaries.
- Lab reports.
- Documents or images used as academic support.

A material belongs to:

- One uploader.
- One course.
- One university.

Main attributes:

- `title`: material title.
- `description`: explanation of the material.
- `uploaded_by_id`: foreign key referencing `User`.
- `course_id`: foreign key referencing `Course`.
- `university_id`: foreign key referencing `University`.
- `file_type`: fixed material classification.
- `file`: uploaded resource.
- `uploaded_at`: upload date and time.

The `Course` and `Material` entities belong to the study materials module and may still be under development depending on the current sprint scope.

---

### Subject

`Subject` represents a subject that a tutor can offer.

Examples include:

- Calculus.
- Programming.
- Physics.
- Databases.
- Algorithms.
- Operating Systems.
- Artificial Intelligence.

A subject may be offered by multiple tutors, and a tutor may offer multiple subjects.

Main attribute:

- `name`: unique subject name.

Subjects are maintained as a fixed catalog through the Django administration panel.

---

### TutorProfile

`TutorProfile` extends a registered user with tutoring capabilities.

Each tutor profile:

- Belongs to exactly one user.
- May offer one or more subjects.
- Contains an approval status.
- Is hidden from tutor searches until approved.

Main attributes:

- `user_id`: one-to-one reference to `User`.
- `is_approved`: indicates whether the tutor has been approved by an administrator.

The relationship between `TutorProfile` and `Subject` is many-to-many.

---

## Relationships Summary

| Source entity | Relationship | Target entity | Description |
|---|---|---|---|
| University | One-to-many | Program | A university may offer multiple programs. |
| University | One-to-many | User | Multiple users may belong to one university. |
| Program | One-to-many | User | Multiple users may belong to one program. |
| User | One-to-many | Material | A user may upload multiple materials. |
| University | One-to-many | Material | Multiple materials may belong to one university. |
| Course | One-to-many | Material | Multiple materials may belong to one course. |
| User | One-to-one | TutorProfile | A user may have at most one tutor profile. |
| TutorProfile | Many-to-many | Subject | Tutors may offer several subjects, and subjects may have several tutors. |

---

## Course and Subject Separation

`Course` and `Subject` are currently maintained as separate catalogs:

- `Course` is used by the study materials module.
- `Subject` is used by the tutoring module.

This separation was chosen to allow both modules to be developed independently.

A future refactor may unify both entities if the team determines that they represent the same academic concept.

---

## Planned Tutoring Request Entity

A future version of the domain model may include a `TutoringRequest` entity.

Its expected purpose is to connect:

- A student.
- A tutor.
- A subject.
- A proposed date and time.
- A session mode, such as virtual or in person.
- A request status, such as pending, accepted, or rejected.

This entity is associated with the planned tutoring request and management requirements.

It is not included in the current diagram because it has not yet been implemented.

---

## Current Implementation Status

The following domain entities are currently implemented:

- `University`
- `Program`
- `User`
- `Subject`
- `TutorProfile`

The following entities are part of the documented product domain but may remain under development depending on the sprint status:

- `Course`
- `Material`
- `TutoringRequest`

Implementation status is tracked through GitHub Issues, Pull Requests, and the project board.