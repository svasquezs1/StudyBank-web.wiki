# Retrospectives

## Retrospective 1 — Sprint 1

### What should we continue to do?

- Keep dividing the work by functional area so each team member has clear ownership.
- Continue using GitHub issues and descriptive commits to preserve traceability.
- Keep reviewing the requirements together before implementing them.

### What should we start doing?

- Start recording weekly meetings with the required individual questions from the beginning of each sprint.
- Start adding explicit validation criteria to requirements before development begins.
- Start checking the deliverable template earlier instead of waiting until the sprint closes.

### What should we stop doing?

- Stop leaving documentation until the final days of the sprint.
- Stop using requirement wording that is difficult to verify objectively.
- Stop relying only on screenshots as meeting evidence without dates, attendees, and written conclusions.

---

## Retrospective 2 — Sprint 2

### What should we continue to do?

- Continue integrating features through small pull requests and testing the main user flows locally.
- Keep the responsibilities by module while reviewing integration points as a team.
- Continue using the project board to make sprint progress visible.

### What should we start doing?

- Start testing interactions between modules earlier, especially flows that depend on authentication and tutoring state changes.
- Start updating the Wiki at the same time a requirement is completed.
- Start reviewing architecture and data-model diagrams whenever the implementation changes.

### What should we stop doing?

- Stop writing weekly reports only in collective form when the template requires individual answers.
- Stop leaving architecture sections describing features as planned after those features are already implemented.
- Stop closing a sprint without checking the rubric item by item.

---

## Retrospective 3 — Sprint 3

### What should we continue to do?

- Continue adding automated tests for each new requirement and running the complete test suite before merging.
- Keep using pull-request review before integrating changes into `main`.
- Continue coordinating dependencies between materials, tutoring, and notifications instead of treating each feature in isolation.

### What should we start doing?

- Start resolving merge conflicts as soon as the base branch changes to avoid accumulating integration work.
- Start closing or updating GitHub issues immediately when their implementation reaches `main`.
- Start maintaining the component diagram and requirement status table as living documentation throughout the sprint.

### What should we stop doing?

- Stop allowing Wiki status tables to remain outdated after a requirement has already been merged.
- Stop postponing shared documentation tasks until the end of the sprint.
- Stop assuming that a feature works only because its isolated tests pass; continue validating the full project test suite before merge.

---

## Retrospective 4 — Sprint 4

**Date:** 12/11/2026, after the Sprint 4 review · **Attendees:** Sebastián Vásquez, Gisel Jaramillo, Samuel Serna

### What should we continue to do?

- Continue integrating every requirement through a pull request reviewed by another member; with `main` protected, all Sprint 4 work (PR #74 to #88) entered this way.
- Keep adding automated tests with each requirement and running the whole suite before merging: the project ends with 185 tests without failures.
- Keep dividing the sprint into items without dependencies between members, which let each one work at their own pace.

### What should we start doing?

- Start deploying to AWS as soon as each pull request is merged, instead of updating the server at the end of the sprint.
- Start merging the pull requests that touch the same files as early as possible, to avoid conflicts like the one between RF-23 and UX-01.
- Start testing the application with real users during the sprint, not only at the end.

### What should we stop doing?

- Stop leaving the individual answers of the weekly meetings for the last days of the sprint.
- Stop opening pull requests on the last day, which leaves little time for review.
- Stop pasting code by hand into the editor; copying the files avoids whitespace changes that make reviews harder.
