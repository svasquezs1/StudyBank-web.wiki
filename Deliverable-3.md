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
 
<img width="100%" style="max-width: 900px;" alt="Component Diagram" src="https://github.com/user-attachments/assets/d3dc5b73-d4d7-46c5-9d54-79fd3417a17a" />
Image updated on 10/09/2026.
 
> ⚠️ **FALTANTE (Samuel):** diagrama mejorado con los requisitos de este sprint.
> - Confirmar que la imagen del 10/09 incluye `search_materials` (RF-05, RF-06), que faltaba en el Deliverable 2.
> - Agregar las funciones de RF-13 a RF-20 y la app `notifications` si se crea, con sus dependencias.
> - Agregar la **visión general de la arquitectura** (la plantilla la pide explícitamente).
> - Escribir la **descripción de cada módulo** (accounts, materials, tutoring y los nuevos) con sus funciones.
> - Escribir debajo, de forma explícita, **qué cambió** frente al Deliverable 2.
 
**General architecture overview:**
 
> ⚠️ **FALTANTE**
 
**Module descriptions:**
 
> ⚠️ **FALTANTE**
 
**Changes from Deliverable 2:**
 
> ⚠️ **FALTANTE**
 
---
 
### 1.3 Data Model
 
> ⚠️ **FALTANTE (GIS-3 — Gisel):** modelo **relacional** hecho en **GenMyModel** (la plantilla exige esa herramienta).
> - Incluir las 9 tablas actuales con tipos de datos, PK, FK, cardinalidad y la tabla intermedia `tutoring_tutorprofile_subjects` (corrección del docente al Deliverable 2).
> - Agregar las tablas nuevas del Sprint 3 (calificaciones de materiales y de tutorías, descargas, disponibilidad del tutor, notificaciones), con los nombres reales de los modelos cuando estén en `main`.
> - Escribir debajo, de forma explícita, **qué cambió** frente al Deliverable 2.
 
**Changes from Deliverable 2:**

<a href="https://github.com/user-attachments/assets/2a402fb5-277d-458d-b77e-5760b5a937a4" target="_blank">
  <img style="max-width: 100%; height: auto;" alt="Diagrama detallado" src="https://github.com/user-attachments/assets/2a402fb5-277d-458d-b77e-5760b5a937a4" />
</a>
<br>
<small><i>Haz clic en la imagen para ampliarla.</i></small>

*Click the diagram to open it in full size.*

**Changes from the previous version:** converted the entity-relationship diagram into a relational model with data types, and added the intermediate table `tutoring_tutorprofile_subjects` for the many-to-many relationship between TutorProfile and Subject.
 
---
 
## 2. Corporate Image
 
### Logo
 
> ⚠️ **FALTANTE (Gisel):** logo (isotipo, logotipo o imagotipo). Hoy la marca solo aparece como texto en el navbar: "Study" en color claro y "Bank" en ámbar, con la tipografía Fraunces.
 
### Slogan
 
> ⚠️ **FALTANTE (Gisel)**
 
### Color Palette
 
Colors currently defined in the project's stylesheet (`static/css/styles.css`):
 
| Color | Hex | Use |
|---|---|---|
| Ink | `#1a1d24` | Main background |
| Ink soft | `#242832` | Surfaces and cards |
| Paper | `#f5f2e9` | Main text |
| Paper dim | `#a8a89c` | Secondary text |
| Amber | `#e0a458` | Accent and highlights |
| Amber deep | `#c47f2e` | Accent hover state |
| Line | `#333744` | Borders |
| OK | `#7fa88a` | Success states |
| Danger | `#c96b6b` | Error states |
 
**Typography:** Fraunces for headings and the brand name; Inter for interface text.
 
> ⚠️ **FALTANTE (Gisel):** confirmar si esta paleta se mantiene como la oficial de la marca o se ajusta junto con el logo. Se recomienda mostrarla también como muestras de color (imagen).
 
### Product Screenshots
 
> ⚠️ **FALTANTE (Gisel):** capturas de las pantallas principales donde se vean el logo, el slogan y la paleta ya integrados (por ejemplo: inicio, lista de materiales, búsqueda de tutores, perfil).
 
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
| [#16](https://github.com/svasquezs1/StudyBank-web/issues/16) | RF-15 — Tutor availability | Should | Samuel | To Do |
| [#17](https://github.com/svasquezs1/StudyBank-web/issues/17) | RF-16 — Tutor profile with average rating | Should | Sebastián | To Do |
| [#18](https://github.com/svasquezs1/StudyBank-web/issues/18) | RF-17 — Rate a completed tutoring session | Should | Samuel | To Do |
| [#19](https://github.com/svasquezs1/StudyBank-web/issues/19) | RF-18 — Tutors sorted by rating | Should | Samuel | To Do |
| [#20](https://github.com/svasquezs1/StudyBank-web/issues/20) | RF-19 — Notify tutor of a new request | Should | Sebastián | To Do |
| [#21](https://github.com/svasquezs1/StudyBank-web/issues/21) | RF-20 — Notify student of the decision | Should | Sebastián | To Do |
 
The acceptance criteria of each requirement are in its GitHub issue.
 
> ⚠️ **FALTANTE (los tres):**
> - **Tareas:** la plantilla pide tareas por requisito. Agregarlas en cada issue como lista de verificación (por ejemplo: modelo y migración, vista, plantilla, pruebas).
> - **Estado:** actualizar la columna de estado a medida que avanza el sprint, tanto aquí como en el Project Board.
> - **Estructura de los requisitos:** la plantilla pide los requisitos "en la estructura solicitada". Los textos de RF-13 a RF-20 deben tener criterio de validación (ver 7.3).
 
### 5.2 Weekly Meetings
 
See [Weekly Meetings — Sprint 3](Weekly-Meetings#sprint-3).
 
> ⚠️ **FALTANTE (los tres):**
> - Respuestas individuales de las semanas del Sprint 3 (10/09, 17/09, 24/09, 01/10, 08/10), con las preguntas de la plantilla: *What did you do last week? What are you going to do this week? Are there any obstacles in the way?*
> - **Reuniones con el Product Owner** (la plantilla exige registrarlas).
> - **Seguimientos con los gerentes de proyecto**, incluida la reunión del reporte de semáforo, con su fecha real.
 
### 5.3 Retrospective
 
See [Retrospectives — Sprint 3](Retrospectives).
 
> ⚠️ **FALTANTE (los tres):** la retrospectiva se hace **después** del Sprint Review, respondiendo: What should we continue to do? What should we start doing? What should we stop doing?
 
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
| Mockups of the Sprint 2 views | [7.2 Mockups](#72-mockups) | Sebastián, Gisel, Samuel | ⚠️ Pending |
| Pitch by a single member and 4–5 minute length | [4. Video](#4-video) | Sebastián | ⚠️ Pending |
| Requirements with status, sprint, and responsible person | [Requirements](Requirements) | Sebastián | ⚠️ Pending |
| Weekly meetings answered individually, including 03/09/2026 | [Weekly Meetings](Weekly-Meetings) | Sebastián, Gisel, Samuel | ⚠️ Pending |
| Sprint 1 and Sprint 2 retrospectives | [Retrospectives](Retrospectives) | Sebastián, Gisel, Samuel | ⚠️ Pending |
| Traceability: RF-06 merged without a pull request; unified Git identities | Repository (`.mailmap`, branch protection, comment on issue #7) | Sebastián, Gisel | ⚠️ Pending |
| Course filter missing on the materials list; materials list without login | Repository (branch `fix/materials-list-filter`) | Gisel | 🔄 In progress — commit `55765e2` (01/10/2026), not yet merged |
 
> ⚠️ Al terminar cada corrección, cambiar su estado a ✅ Done e indicar el PR o la página donde quedó.
 
### 7.2 Mockups
 
Wireframes of the views where the Sprint 2 requirements are reflected. Each mockup answers: **What?** (main content groups), **Where?** (structure of the information), and **How?** (user interaction).
 
#### Edit Profile (RF-03)
 
> ⚠️ **FALTANTE (SEB-6 — Sebastián):** imagen y respuestas a What, Where y How.
 
#### Search and Filter Materials (RF-05, RF-06)
 
> ⚠️ **FALTANTE (GIS-4 — Gisel):** imagen y respuestas a What, Where y How.
 
#### Tutoring Request (RF-11)
 
> ⚠️ **FALTANTE (SAM-3 — Samuel):** imagen y respuestas a What, Where y How.
 
#### Incoming Requests — Accept or Reject (RF-12)
 
> ⚠️ **FALTANTE (SAM-3 — Samuel):** imagen y respuestas a What, Where y How.
 
Log out (RF-21) appears as a button in the navigation bar of the mockups.
 
### 7.3 Pending Corrections to Deliverable 1
 
Corrections from the instructor's feedback on [Deliverable 1](Deliverable-1) that remained open.
 
> ⚠️ **FALTANTE (SAM-1 — Samuel):** requisitos funcionales con la estructura de la plantilla.
> - Criterio de validación para cada requisito.
> - RF-21 a RF-33 pasados del formato de historia de usuario al formato de la plantilla.
> - Palabra clave según la prioridad (Must → SHALL, Should → SHOULD, Could → COULD, Won't → WON'T); RF-26 es Could pero dice SHOULD.
 
> ⚠️ **FALTANTE (SAM-1 — Samuel):** requisitos no funcionales sin términos subjetivos ("intuitive and user-friendly", "fast", "normal operating conditions", "seamlessly"), sin enunciados negativos y con criterio de verificación.
 
> ⚠️ **FALTANTE (GIS-5 — Gisel):** "frequency of use" en los requisitos lógicos de base de datos.
 
> ⚠️ **FALTANTE (SAM-2, GIS-5 — Samuel y Gisel):** secciones que evalúa la rúbrica y que no existen en la wiki: Purpose, Scope, Definitions, References, External Interfaces, Performance Requirements y Design Constraints.