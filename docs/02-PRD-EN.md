# Product Requirements Document (PRD)

## 1. Document Header

| Field | Value |
|---|---|
| **Project Title** | CineStack – Cinema Management System |
| **Document Version** | v1.0 |
| **Last Updated** | 2026-07-04 |
| **Author / Owner** | Independent developer (solo portfolio project) |
| **Status** | Draft |

---

## 2. Overview

CineStack is a management system for a single physical cinema (not a multi-location chain). It allows the cinema's admin/staff to manage halls, seats, the movie catalog, and the showtime schedule, without the complexity of online booking or ticket sales in the first phase.

The goal of this project isn't purely commercial; it is an **individual portfolio project** built to gain hands-on depth in software architecture, correct data modeling, and industry-level practices (database-level constraints, domain-driven app separation, clean REST API design).

The architecture is fully **decoupled backend/frontend**: the backend exposes a REST API built with Django + Django REST Framework, and the frontend is a professional, high-quality React SPA developed and deployed independently.

**Phased scope:**
- **Phase 1 (this document):** Core management — Hall, Seat, Movie, Showtime. No booking, payment, or customer accounts.
- **Phase 2 (future):** Seat reservation (`ShowtimeSeat`), ticket pricing, online payment, customer accounts, sales reporting.

---

## 3. Problem Statement

Small independent cinemas often rely on manual methods (spreadsheets, paper calendars, or generic non-specialized tools) to manage their screening schedule. This creates several core problems:

- **Showtime overlaps:** Without a system that automatically prevents two showtimes from overlapping in the same hall, scheduling errors caused by human oversight are common.
- **Ignoring cleaning time:** A sufficient gap is required between two consecutive showtimes to clear and prepare the hall; generic tools don't support this kind of domain-specific logic.
- **Data inconsistency:** Movie information, cast/crew, and hall capacity are typically kept in separate files, making it hard to keep them in sync.

Generic event-management solutions (like online calendars) don't implement these industry-specific domain constraints, which is why a dedicated system is needed.

---

## 4. Goals & Success Metrics

### Goals

**Business Goals:**
- Build a reliable software foundation that later phases (booking, payment) can be added onto without a major rewrite.

**User Goals:**
- Cinema staff/admin can define a new showtime in minutes, without worrying about time conflicts.
- Centralized, non-duplicated management of the movie catalog and its cast/crew.

**Technical Goals:**
- Guarantee data integrity at the database level, not only at the application layer.
- An extensible architecture so that adding booking/pricing in Phase 2 doesn't require structural changes to the Phase 1 models.
- Hands-on practice with industry-level patterns: exclusion constraints, domain-based app separation, a documented REST API.

### Success Metrics

Since this is a portfolio project (not a product with real end users yet), the metrics are more about "technical quality" than business KPIs:

| Metric | Target |
|---|---|
| Test coverage for showtime-overlap logic | ≥ 90% of overlap scenarios (start/end/partial/full overlap) covered |
| Attempting to create an overlapping showtime via the API | Must be rejected with a 400/409 error, not a raw database error |
| Query for a day's list of showtimes | Under 100ms with sample data (~500 showtimes) |
| API documentation | 100% of endpoints documented in Swagger/OpenAPI |

> **Note:** If you plan to eventually present this project to employers, I'd suggest adding one or two "demo-friendly" metrics as well, such as "time to create a new showtime through the UI: under 30 seconds" — these tend to land better in a live demo.

---

## 5. Target Users (Personas)

### Persona 1: Cinema Manager (Admin)
- **Sample profile:** Reza, 40, manager of an independent cinema with 3 halls.
- **Needs:** An overview of the weekly showtime schedule, the ability to add/edit movies and halls, and confidence that no conflicts exist without manual checking.
- **Constraints:** Limited technical background; needs a simple UI, not a command-line tool.
- **Access level:** Full (CRUD on all entities).

### Persona 2: Scheduling Staff
- **Sample profile:** Sara, 25, responsible for the daily scheduling of showtimes.
- **Needs:** Quickly register new showtimes, view the hall schedule broken down by day.
- **Constraints:** Should not be able to delete movies or halls (scheduling only) — this should be reflected at the permission layer.
- **Access level:** Restricted (full access to `Showtime`, read-only on `Movie`/`Hall`).

---

## 6. User Stories

### Admin Stories
- As an admin, I want to define a new hall with its own capacity and cleaning buffer, so I can schedule more precisely.
- As an admin, I want to define a hall's seats (row, number, type), so the hall's real capacity reflects the actual registered seats.
- As an admin, I want to register a new movie along with its genres and cast/crew (actor/director/writer), so the movie catalog stays complete.
- As an admin, I want to get a clear error message when attempting to create an overlapping showtime, instead of a raw technical database error.

### Staff Stories
- As a scheduling staff member, I want to create a new showtime for a given movie and hall within a time range, so the end time is calculated automatically.
- As a scheduling staff member, I want to view a hall's showtime schedule for a specific day, so I can find open time slots.

### Customer Stories (future phases — out of scope for Phase 1)
- As a customer, I want to view available seats for a showtime and reserve them. *(Phase 2)*
- As a customer, I want to pay for tickets online. *(Phase 2)*

---

## 7. Functional Requirements

### 7.1 Core Features (Phase 1)
- Movie catalog management (Movie, Genre, Person, Credit)
- Hall and seat management (Hall, Seat, SeatType)
- Showtime scheduling (Showtime)
- A REST API for all of the above, protected by staff authentication

### 7.2 Business Rules

| Rule | Description |
|---|---|
| end_time calculation | `end_time = start_time + Movie.duration + Hall.cleaning_buffer` — calculated in the `Showtime` model's `save()` and persisted (not just a computed property). |
| Default cleaning buffer | 15 minutes, overridable per `Hall`. |
| Preventing showtime overlap | A hall cannot have more than one showtime in a given time range; enforced via a database-level `ExclusionConstraint` (PostgreSQL + `btree_gist`). |
| Hall capacity | Not stored as an independent value; computed via a `property` based on the related `Seat` count, to avoid data inconsistency. |
| Seat uniqueness | The combination of `(hall, row, number)` must be unique (`UniqueConstraint`). |
| Seat type | A separate `SeatType` model (not simple choices), to support differentiated pricing in Phase 2. |
| Cast/crew role | `Credit` is a through-model with a `role` field (actor/director/writer), not a plain M2M. |

### 7.3 Detailed Requirements

**Hall Management**
- REQ-001: The system shall support creating, editing, and deleting a hall.
- REQ-002: The system shall apply a default cleaning buffer of 15 minutes when none is specified.
- REQ-003: The system shall expose each hall's capacity as a computed value (from seat count) in the API response.

**Seat Management**
- REQ-004: The system shall register a seat with a row letter, a number, and a seat type.
- REQ-005: The system shall not allow two seats with the same row and number within the same hall.

**Movie Management**
- REQ-006: The system shall register a movie with a title, duration, genres (multiple), and a cast/crew list (each with a role).

**Showtime Scheduling**
- REQ-007: The system shall automatically compute and persist `end_time` when a showtime is created.
- REQ-008: The system shall prevent, at the database level, two overlapping showtimes in the same hall.
- REQ-009: The system shall return a meaningful HTTP 400 error via the API when an overlapping showtime is attempted — i.e., the database error must be caught and translated at the API layer, not leaked directly to the client.

**Authentication & Access**
- REQ-010: All write endpoints (POST/PUT/PATCH/DELETE) shall be restricted to `is_staff` users.
- REQ-011: Read endpoints (GET) may remain open to staff in Phase 1 (since customers don't yet have access to the system).

---

## 8. Non-Functional Requirements (NFRs)

- **Performance:** API response time under 200ms for typical read operations, assuming a low-traffic load (single-cinema scale, not industrial scale).
- **Security:** Staff authentication via Django's built-in auth + DRF (`SessionAuthentication` or `TokenAuthentication`); CSRF protection for session-based auth; carefully configured CORS for the separate React frontend.
- **Scalability:** The data model should be designed so that adding multi-cinema support in the future is feasible, even though it is intentionally not implemented in Phase 1.
- **Usability:** API errors should return understandable messages (not raw Django tracebacks).
- **Reliability:** Migrations must be idempotent and revertible.
- **Maintainability:** Domain-based app separation (`venues`, `movies`, `scheduling`), automated tests for overlap logic, API documentation via OpenAPI/Swagger.

---

## 9. Data Model (ERD)

### Entities

**Hall**
- `id`, `name`, `cleaning_buffer` (default: 15 min)
- Capacity: **computed** via a property, not a standalone field.

**Seat**
- `id`, `hall` (FK → Hall), `row` (letter), `number` (integer), `seat_type` (FK → SeatType)
- Constraint: `unique_together (hall, row, number)`

**SeatType**
- `id`, `name` (e.g., Regular, VIP)
- (Phase 2: a base price field will be added to this model)

**Movie**
- `id`, `title`, `duration` (minutes), `genres` (M2M → Genre)

**Genre**
- `id`, `name`

**Person**
- `id`, `full_name`

**Credit** (through-model)
- `id`, `movie` (FK → Movie), `person` (FK → Person), `role` (choices: actor / director / writer)

**Showtime**
- `id`, `movie` (FK → Movie), `hall` (FK → Hall), `start_time`, `end_time` (computed and persisted)
- Constraint: `ExclusionConstraint` on `tsrange(start_time, end_time)` per `hall` (requires the `btree_gist` extension)

### Relationships
- `Hall 1 → N Seat`
- `Seat N → 1 SeatType`
- `Movie N ↔ N Genre`
- `Movie N ↔ N Person` (via `Credit`, with a `role` field)
- `Hall 1 → N Showtime`
- `Movie 1 → N Showtime`

### Database-Level Business Constraints
- `ExclusionConstraint` to prevent showtime time overlaps within a hall.
- `UniqueConstraint` for seat uniqueness within a hall.
- Suggested `CheckConstraint`: `end_time > start_time` as an additional protective layer (even though it's always computed in `save()`, it doesn't hurt to enforce it at the database level too).

---

## 10. Technical Specifications

### Tech Stack
- **Backend:** Django + Django REST Framework (DRF)
- **Frontend:** React (separate SPA, on the `feature/frontend` branch)
- **Database:** PostgreSQL 16
- **Infrastructure:** Docker + Docker Compose
- **CORS:** `django-cors-headers` (since the React frontend calls the API from a different origin)

### Architecture Overview

**App Structure:**
```
venues/       → Hall, Seat, SeatType
movies/       → Movie, Genre, Person, Credit
scheduling/   → Showtime
```

**API Design Principles:**
- REST, resource-based: `/api/halls/`, `/api/movies/`, `/api/showtimes/`, etc.
- API versioning is decided from the start: `/api/v1/...` — since changing the API structure after the React frontend is connected would be costly.
- Showtime-overlap errors should be caught at the `serializer.validate()` level so a clean error message is returned (instead of a raw PostgreSQL `IntegrityError`).

### Key Technical Decisions

**Why PostgreSQL?**
It's one of the few common databases that supports `ExclusionConstraint` on time ranges (`tsrange` + a GiST index); this feature is necessary to enforce the "no overlapping showtimes" rule at the database level. SQLite does not support this.

**Why an ExclusionConstraint?**
Because application-level (Python) validation is vulnerable to race conditions — two simultaneous requests could both pass application-level validation and still create an overlap in the database. An exclusion constraint solves this at the root (database level).

**Why a separate REST API instead of Django templates?**
Because the goal is a professional, high-quality React SPA frontend, a full backend/frontend separation is required. This decision adds some cost (needing DRF, CORS, API-based authentication) but is worth it for demonstrating full-stack skill in a portfolio.

**Note on authentication:**
The "out of scope" note in the original requirements document (no need for user accounts/authentication) refers to **customer** accounts, not admin/staff. Since the API is now exposed to a separate frontend, staff authentication (using the already-installed `django.contrib.auth`) is **required** and is considered part of Phase 1.

---

## 11. API Specifications

A separate document is recommended: `03-api-spec.md`, including:
- The full list of endpoints (`/api/v1/halls/`, `/api/v1/seats/`, `/api/v1/movies/`, `/api/v1/showtimes/`, ...)
- Sample request/response payloads for each
- Status codes (including the exact behavior when an overlapping showtime is attempted)
- Automatic documentation via `drf-spectacular` or similar, to generate a Swagger/OpenAPI spec

> This section is intentionally just referenced here and deferred to a separate file, since endpoint-level detail changes as the models evolve and is better kept independent.

---

## 12. User Interface (Wireframes/Mockups)

This section is not yet defined and should be completed during the frontend design phase (`feature/frontend` branch). Suggested key screens for Phase 1:
- General dashboard (summary of today's showtimes)
- Hall and seat management screen
- Movie catalog screen
- Showtime schedule/calendar (weekly or daily view, broken down by hall)

---

## 13. Out of Scope (Phase 1)

- ❌ Seat reservation (`ShowtimeSeat`)
- ❌ Ticket pricing
- ❌ Online payment
- ❌ **Customer** accounts and authentication (staff/admin authentication is part of Phase 1 — see Section 10)
- ❌ Sales reporting
- ❌ Multi-cinema support
- ❌ Notifications (email/SMS)

---

## 14. Assumptions & Dependencies

**Assumptions:**
- We assume the cinema is a single physical facility, not multiple branches.
- Seats are fixed and rarely change (physical seat rearrangement is out of scope).
- No hall will have more than 26 rows (limited by the English alphabet).
- All staff/admin interact through a single panel (the React SPA), not multiple different clients.

**Dependencies:**
- PostgreSQL 16 (with the `btree_gist` extension installed)
- Docker for the development/deployment environment
- Django REST Framework
- django-cors-headers

---

## 15. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Showtime overlap due to a race condition | Medium | High | Database-level `ExclusionConstraint` (not just application-level validation) |
| Raw database error (`IntegrityError`) leaking to the end user via the API | Medium | Medium | Catch the error in `serializer.validate()` and return a meaningful message |
| API exposed without proper authentication | Low (if REQ-010 is followed) | High | Restrict write endpoints to `is_staff`, configure CORS correctly |
| Inconsistency between `Hall.capacity` and the actual seat count | Low (since capacity is removed/computed) | Medium | Use a property instead of a standalone field |
| A single Django app growing too large over time | Medium | Low | Split into `venues` / `movies` / `scheduling` from the start |

---

## 16. Timeline & Milestones

*(This section has been removed per current project decision and may be added later if needed.)*

---

## 17. Glossary

| Term | Definition |
|---|---|
| **Showtime** | A specific screening of a movie in a specific hall, within a defined time range. |
| **Cleaning Buffer** | The time gap required between the end of one showtime and the start of the next in the same hall, for cleaning and preparation. |
| **Seat** | A fixed physical seat with row and number coordinates, belonging to a specific hall. |
| **Exclusion Constraint** | A PostgreSQL database-level constraint that prevents overlapping values (e.g., time ranges) in a column or group of columns. |
| **Credit** | A relational record between a movie and a person, along with that person's role (actor/director/writer). |

---

## 18. Appendices

Currently empty — to be added if market research or user interviews are conducted in the future.
