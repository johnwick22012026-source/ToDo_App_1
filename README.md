Jira Project: ToDO_App_1 (key: TODOA1)

# Architecture & Design Document — TODO Notes SPA

Target stack
- Frontend: React + Vite (single-page, no frontend routing)
- Backend: FastAPI (Python 3.12+)
- Database: SQLite (via SQLAlchemy)
- Data validation: Pydantic
- API contract: REST endpoints as defined by backend/api/notes.py

Traceability
- Frontend communicates with Backend REST API endpoints described in this document.
- Backend uses a SQLite database via SQLAlchemy models described below.
- Jira is the source of truth for planning; GitHub is the source of truth for code.

1) Problem Statement
- Build a complete, minimal but maintainable Single-Page TODO Notes Application.
- Requirements focus on CRUD (Create, Read, Update/Complete, Delete), search, and empty state UX.
- No authentication; public, single-page experience.

2) Goals & Non-Goals
- Goals (OKRs, measurable):
  - G1: All major features (add/view/complete/delete/search) implemented with acceptance criteria met.
  - G2: Frontend-backend integration passing end-to-end tests; UI responsive on desktop/tablet/mobile.
  - G3: SQLite persistence validated (CRUD operations persist across sessions).
  - G4: Documentation (architecture README) complete and traceable to Jira tasks.
- Non-Goals:
  - User authentication, multi-user support, or advanced routing.
  - Server-side rendering or mobile-native implementation.

3) User Stories
- As a user, I want to add a note with a title and content, so I can capture ideas.
- As a user, I want to view all notes in a list, so I can review my tasks.
- As a user, I want to mark a note as completed, so I can track progress.
- As a user, I want to delete a note, so I can remove finished or unwanted items.
- As a user, I want to search notes by title or content, so I can find items quickly.
- As a user, I want a friendly empty-state UI when no notes exist, so the app feels polished.

4) Requirements
- Functional
  - FR1: Create note (title required, content optional) via API; UI updates immediately.
  - FR2: Retrieve all notes on load and after create/delete/update; supports partial data consistency.
  - FR3: Complete note (set completed and completed_at); UI reflects change.
  - FR4: Delete note; edge-case: prevent deletion of incomplete notes via backend constraint (see acceptance criteria).
  - FR5: Search notes by query (case-insensitive) across title/content; results update in realtime as user types.
  - FR6: Empty state rendering when no notes exist.
- Non-Functional
  - NFR1: Accessibility (ARIA roles, keyboard navigation for main actions).
  - NFR2: Performance: initial fetch under 200ms for small datasets; acceptable with caching.
  - NFR3: Security: no authentication; validate inputs to backend; guard against invalid IDs.
  - NFR4: Observability: minimal error handling with user-friendly messages.
  - NFR5: Maintainability: clean code separation between frontend components, API layer, and backend models.

API Contract (per backend/api/notes.py)
- Endpoints exist:
  - GET /notes
