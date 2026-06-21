# Bug Findings (Prioritized by Business Impact)

## P1 — High impact

### 1) Missing project creation entry point
- **File:** [src/app/dashboard/page.tsx](src/app/dashboard/page.tsx#L36-L79)
- **Category:** Architecture
- **Severity:** High
- **Description:**
  > When a user opens the dashboard and looks for a way to start a new project, the app shows only the project list and no creation control, but it should provide a visible create-project action.
  The backend already supports `POST /api/projects`, so this is a frontend omission rather than a missing API. This blocks the core workflow for creating new project spaces.

### 2) Missing project deletion flow
- **File:** [src/app/projects/[id]/page.tsx](src/app/projects/[id]/page.tsx#L82-L168)
- **Category:** Architecture
- **Severity:** High
- **Description:**
  > When a user is on a project details page and wants to remove an unwanted project, the app shows no delete action or confirmation flow, but it should allow an admin to delete the project safely.
  The API already defines a delete endpoint for admins, so the UI is not exposing a supported action. This makes project cleanup and lifecycle management impossible from the interface.

## P2 — Medium impact

### 3) Missing project update flow
- **File:** [src/app/projects/[id]/page.tsx](src/app/projects/[id]/page.tsx#L82-L94)
- **Category:** Architecture
- **Severity:** Medium
- **Description:**
  > When a user views a project and needs to change its name or description, the app shows only static read-only details, but it should provide an edit workflow for authorized users.
  The server-side `PATCH /api/projects/:id` logic exists, but the page never offers a way to call it. This prevents users from correcting or maintaining project metadata after creation.

### 4) Empty task title is accepted without validation feedback
- **File:** [src/app/projects/[id]/page.tsx](src/app/projects/[id]/page.tsx#L96-L138)
- **Category:** Data Integrity
- **Severity:** Medium
- **Description:**
  > When a user clicks the Add button without entering a task title, the app silently does nothing, but it should show a clear validation message telling the user that a title is required.
  The submit handler checks `newTitle.trim()` but does not set an error state before returning. This creates a poor user experience and allows incomplete task records to be unintentionally blocked.
