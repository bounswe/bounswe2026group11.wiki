# Test Plan & Coverage

## Testing Strategy

The project uses four layers of testing aligned with the MVP delivery goals:

**Unit Tests** — test business logic in isolation using in-memory fakes. No database, no network. Cover the application layer (`app/auth`, `app/event`) and HTTP adapter layer (`adapter/driving/httpapi`). Every service method and handler is tested against success paths, validation failures, and edge cases. Run with `go test ./...`.

**Integration Tests** — test the full stack against a real PostgreSQL instance via `testcontainers-go`. Verify that SQL queries, transactions, DB triggers, and constraints work correctly end to end. Run with `go test -tags=integration ./tests/integration/`.

**Manual / API Testing** — endpoints are exercised against the live local stack (Docker Compose) using Swagger UI at `http://localhost/api/docs/`. The mock OTP mailer logs codes to the server console for verification during development.

**Manual UI Testing (Mobile)** — the React Native / Expo application is tested manually on a real device or emulator (Android/iOS). Core user flows — registration, login, event creation, event discovery, and participation — are exercised screen by screen to verify correct rendering, navigation, form validation feedback, and API integration.

---
| Feature | Unit | Backend Integration | Frontend | Mobile Manual | Issue # | Status |
|---|---|---|---|---|---|---|
| **1. Authentication & User Accounts** | | | | | | |
| Registration via email OTP — success path | ✅ | ✅ | 🔲 | 🔲 | | In Progress |
| Registration — invalid email format | ✅ | — | 🔲 | 🔲 | | In Progress |
| Registration — OTP expired | ✅ | — | 🔲 | 🔲 | | In Progress |
| Registration — OTP wrong code (attempt tracking) | ✅ | — | 🔲 | 🔲 | | In Progress |
| Registration — OTP attempt exhaustion | ✅ | — | 🔲 | 🔲 | | In Progress |
| Registration — duplicate email / username | ✅ | ✅ | 🔲 | 🔲 | | In Progress |
| Username / email availability check | ✅ | ✅ | 🔲 | 🔲 | | In Progress |
| Login with username + password — success | ✅ | ✅ | 🔲 | 🔲 | | In Progress |
| Login — wrong password | ✅ | ✅ | 🔲 | 🔲 | | In Progress |
| Login — user not found | 🔲 | 🔲 | 🔲 | 🔲 | | Planned |
| Token refresh & rotation | ✅ | ✅ | — | — | | In Progress |
| Refresh token reuse detection | ✅ | ✅ | — | — | | In Progress |
| Absolute session limit (60 days) | ✅ | — | — | — | | In Progress |
| Logout | ✅ | ✅ | 🔲 | 🔲 | | In Progress |
| JWT auth middleware — valid token | ✅ | — | — | — | | Done |
| JWT auth middleware — missing / expired / malformed token | ✅ | — | — | — | | Done |
| **2. User Profile & History** | | | | | | |
| View user profile | 🔲 | 🔲 | 🔲 | 🔲 | | Planned |
| Edit profile (display name, bio, photo) | 🔲 | 🔲 | 🔲 | 🔲 | | Planned |
| View created events | 🔲 | 🔲 | 🔲 | 🔲 | | Planned |
| View participation history | 🔲 | 🔲 | 🔲 | 🔲 | | Planned |
| **3. Event Creation & Lifecycle** | | | | | | |
| Create event — success path (with location, tags, constraints) | ✅ | ✅ | 🔲 | 🔲 | | In Progress |
| Create event — optional end time | ✅ | ✅ | 🔲 | 🔲 | | In Progress |
| Create event — empty title rejected | ✅ | ✅ | 🔲 | 🔲 | | In Progress |
| Create event — too many tags rejected | ✅ | ✅ | 🔲 | 🔲 | | In Progress |
| Create event — invalid privacy level rejected | ✅ | ✅ | 🔲 | 🔲 | | In Progress |
| Create event — end time before start time rejected | ✅ | ✅ | 🔲 | 🔲 | | In Progress |
| Create event — unauthenticated request rejected (401) | ✅ | — | 🔲 | 🔲 | | In Progress |
| Cancel event as host | 🔲 | 🔲 | 🔲 | 🔲 | | Planned |
| Event status: Active → Completed (after end time) | 🔲 | 🔲 | — | — | | Planned |
| Event status: Active → Canceled | 🔲 | 🔲 | 🔲 | 🔲 | | Planned |
| **4. Event Discovery** | | | | | | |
| List events with pagination | 🔲 | 🔲 | 🔲 | 🔲 | | Planned |
| Search by title, description, tags | 🔲 | 🔲 | 🔲 | 🔲 | | Planned |
| Filter by location radius (PostGIS) | 🔲 | 🔲 | 🔲 | 🔲 | | Planned |
| Filter by time range | 🔲 | 🔲 | 🔲 | 🔲 | | Planned |
| Filter by category | 🔲 | 🔲 | 🔲 | 🔲 | | Planned |
| Private events hidden from discovery | 🔲 | 🔲 | 🔲 | 🔲 | | Planned |
| **5. Privacy & Participation Flows** | | | | | | |
| Public event — direct join | 🔲 | 🔲 | 🔲 | 🔲 | | Planned |
| Public event — participant count increment | 🔲 | 🔲 | — | — | | Planned |
| Protected event — join request creation | 🔲 | 🔲 | 🔲 | 🔲 | | Planned |
| Protected event — host approves join request | 🔲 | 🔲 | 🔲 | 🔲 | | Planned |
| Protected event — host rejects join request | 🔲 | 🔲 | 🔲 | 🔲 | | Planned |
| Private event — host invites user by username | 🔲 | 🔲 | 🔲 | 🔲 | | Planned |
| Private event — user accepts invitation | 🔲 | 🔲 | 🔲 | 🔲 | | Planned |
| Private event — user declines invitation | 🔲 | 🔲 | 🔲 | 🔲 | | Planned |
| Participant count tracked for approved users only | 🔲 | 🔲 | — | — | | Planned |
| **6. Event Details & Engagement** | | | | | | |
| View event details | 🔲 | 🔲 | 🔲 | 🔲 | | Planned |
| Save / favorite an event | 🔲 | 🔲 | 🔲 | 🔲 | | Planned |
| View favorite events list | 🔲 | 🔲 | 🔲 | 🔲 | | Planned |
| Event metrics (participant count, pending count, save count) | 🔲 | 🔲 | 🔲 | 🔲 | | Planned |
| **7. Request & Invitation Tracking** | | | | | | |
| Host views pending join requests | 🔲 | 🔲 | 🔲 | 🔲 | | Planned |
| User views invitation status | 🔲 | 🔲 | 🔲 | 🔲 | | Planned |
| **8. Basic Event Consistency** | | | | | | |
| Participation count sync via DB triggers | 🔲 | 🔲 | — | — | | Planned |
| Favorite count sync via DB triggers | 🔲 | 🔲 | — | — | | Planned |
| Access control enforced consistently across privacy types | 🔲 | 🔲 | 🔲 | 🔲 | | Planned |

**Legend:** ✅ Implemented — 🔲 Planned — — Not applicable
---

## User Acceptance Criteria

The MVP is acceptable from a user perspective when the following scenarios work correctly end to end:

### 1. Authentication and User Accounts

- A new user can register with email OTP verification and receive a valid session
- A registered user can log in with username or email and password
- Invalid credentials are rejected with clear error messages
- Sessions expire correctly; refresh token rotation works without requiring re-login
- A user can check if a username or email is already taken before completing registration

### 2. Event Creation and Lifecycle

- An authenticated host can create a public, protected, or private event with mandatory fields: title, location, start time, privacy type, and capacity
- Up to 5 custom tags and optional participation constraints can be attached
- Events with invalid data are rejected with clear field-level error messages (empty title, too many tags, end time before start time, invalid privacy level)
- Event, location, tags, and constraints are always persisted atomically — partial writes never occur
- A host can cancel an event

### 3. Event Discovery (planned)

- Users can discover public and protected events through list view, search, and filters
- Events can be filtered by location radius, time range, category, and tags
- Private events do not appear in public discovery

### 4. Privacy and Participation Flows (planned)

- Public events: any user can join immediately
- Protected events: users submit a join request; host approves or rejects
- Private events: host invites users by username; users accept or decline
- Participant counts are tracked correctly for approved participants only

### 5. Event Details and Engagement (planned)

- Users can view event details and save events to favorites
- Hosts can view pending join requests and manage invitations

---

## Acceptance Threshold

The MVP is considered shippable when:

- All unit and integration tests pass (`go test ./...` and `go test -tags=integration`)
- The full registration → login → create event flow works on the deployed server (socialeventmapper.com)
- All three participation flows (public, protected, private) behave consistently with the visibility rules defined in the MVP scope
- Event lifecycle transitions (Active → Completed, Active → Canceled) work correctly
- The core user flows (registration, login, event creation, and event discovery) work end to end on the mobile application running on a real device or emulator without crashes or broken navigation.