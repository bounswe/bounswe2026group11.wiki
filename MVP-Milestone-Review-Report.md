## D6. Milestone Review

### D6.1 Project Status

#### Summary and decisions

The milestone reviewed here is the **MVP delivery completed at April 7, 2026**. The team delivered a usable first version of **Social Event Mapper** across backend, web, and mobile.

The MVP focused on the core end-to-end journey:
- authentication and session management
- profile management and participation history
- event creation and cancellation
- event discovery with search and filtering
- public and protected participation flows
- favorites and favorite locations
- deployment, CI/CD, and OpenAPI documentation

The main scope decisions for the MVP were:
- prioritize a coherent cross-platform core flow over advanced features
- use **web** primarily for host-side management and event creation
- use **mobile** primarily for discovery, participation, favorites, and profile/history flows
- keep request handling page-based for MVP instead of building a full notification center
- defer or keep partial advanced features such as ticketing, moderation, discussion, rich notifications, and map-first discovery

#### Summary of feedback and reflections

The milestone artifacts suggest that the team achieved a stable and demoable MVP with a clear story across all three surfaces. The project also shows good process maturity through the presence of planning pages, weekly meeting notes, RAM, CI pipelines, deployment workflows, and an MVP demo plan.

The strongest aspects of the milestone appear to be:
- a working full-stack baseline instead of isolated prototypes
- clear separation of responsibilities across backend, web, mobile, and DevOps
- documented process and milestone artifacts on the wiki
- release and deployment support through GitHub Actions

TODO:
- Add the actual feedback received from the instructor, customer, or lab review.
- Add a short reflection on what the team would improve before the next milestone.

### D6.2 Deliverables

| Deliverable | Status | Evidence |
|---|---|---|
| D1. Software Requirements Specification | Complete | [Requirements](https://github.com/bounswe/bounswe2026group11/wiki/Requirements) |
| D2. Software Design (UML) | Complete | [Class Diagrams](https://github.com/bounswe/bounswe2026group11/wiki/Class-Diagrams), [Sequence Diagrams](https://github.com/bounswe/bounswe2026group11/wiki/All-Sequence-Diagrams), [Use Case Diagram](https://github.com/bounswe/bounswe2026group11/wiki/Use-Case-Diagram-(Final)) |
| D3. Scenarios and Mockups | Complete | [Scenario 1](https://github.com/bounswe/bounswe2026group11/wiki/Scenario-1-%E2%80%90-Discovering-and-Joining-an-Event), [Scenario 2](https://github.com/bounswe/bounswe2026group11/wiki/Scenario-2-%E2%80%90-Private-Event-Organization), [Scenario 3](https://github.com/bounswe/bounswe2026group11/wiki/Scenario-3-%E2%80%90-Athletics-Community-Organizes-a-Walking-Event) |
| D4. Management & Planning | Complete | [Project Plan](https://github.com/bounswe/bounswe2026group11/wiki/Project-Plan), [Communication Plan](https://github.com/bounswe/bounswe2026group11/wiki/Communication-Plan), [Responsibility Assignment Matrix](https://github.com/bounswe/bounswe2026group11/wiki/Responsibility-Assignment-Matrix) |
| D5. Pre-release Software | Complete | [Pre-release / MVP milestone](https://github.com/bounswe/bounswe2026group11/releases/tag/mvp-milestone) |
| D6. Milestone Review | Draft | This page |

#### Reflection

The main milestone deliverables are present and already linked from the wiki. The biggest remaining gap is not the existence of artifacts, but the lack of some review-specific evidence such as milestone feedback notes and machine-readable test report links.

### D6.3 Requirements

The following requirements appear to be addressed or substantially addressed in the MVP:

- `1.1.3`, `1.1.4`, `1.2.1`-`1.2.3`, `1.3.1`
- `2.1.1`-`2.1.5`, `2.2.2`, `2.3.1`-`2.3.3`, `2.4.1`
- `3.2.1`-`3.2.3`, `3.3.1`
- Portions of `3.1.1`-`3.1.3`
- `4.1.1`-`4.1.4`
- `4.4.1`-`4.4.3`
- Portions of `4.5.1`-`4.5.4`
- `5.2.1`, `5.3.1`, `5.4.1`-`5.4.2`, `5.5.1`-`5.5.2`, `5.6.1`-`5.6.2`
- `6.1.1`-`6.1.2`, `6.2.1`-`6.2.2`
- Portions of `6.3.1`-`6.3.3`
- `6.4.2`

Requirements that appear partial or deferred beyond the MVP include:
- `3.4.1`-`3.4.3`
- `4.2.2`-`4.3.3`
- the map-view part of `5.1.1`
- `6.5.1`-`6.5.5`
- `7.x`, `9.x`, and `10.x`

### D6.4 Testing

#### D6.4.1 Test plan & strategy

The MVP used a layered testing strategy:

- **Backend unit tests** validate business logic and HTTP-layer behavior.
- **Backend integration tests** run against PostgreSQL using `testcontainers-go`.
- **Frontend tests** use Vitest for web-side logic and UI behavior.
- **Mobile tests** use Jest for service, view-model, and screen-level behavior.
- **Manual API testing** is supported through Swagger UI.
- **Manual UI testing** was used for the end-to-end demo flows on web and mobile.
- **CI pipelines** run backend, frontend, and mobile checks on pull requests and on pushes to `dev` and `main`.

The current repository contains:
- 26 backend Go test files
- 7 backend integration test files under `backend/tests_integration/`
- 10 frontend test files
- 29 mobile test files

#### D6.4.2 Test Execution Reports

Backend API: `TODO - add HTML report link` | `TODO - add XML link`

Web App: `TODO - add HTML report link` | `TODO - add XML link`

Mobile App: `TODO - add HTML report link` | `TODO - add XML link`

#### D6.4.3 Impact Analysis

**Coverage:**

Automated test coverage exists across backend, web, and mobile, and CI workflows are configured for all three surfaces. However, a consolidated numeric coverage percentage is not currently published in the repository, and the expected HTML/XML report artifacts are not yet linked.

**Bug Detection:**

1. Backend CI combines build checks, `go vet`, linting, unit tests, integration tests, and Docker image verification, which helps catch API, schema, and deployment regressions early.
2. Frontend and mobile test suites cover core flows such as discovery, event detail, favorites, auth services, and view-model logic, helping detect UI and integration regressions before release.

**Readiness:**

The project appears ready for an **MVP-level review and demo** of the core user journeys. The main remaining risks are incomplete or partial advanced features, lack of published test report artifacts, and requirement-document drift that should be resolved before the next milestone.

### D6.5 Planning and Team Process

#### Description

The team used a structured process centered around:
- GitHub issues and pull requests as the main technical coordination mechanism
- WhatsApp for quick communication and urgent coordination
- Google Meet for weekly team meetings
- subgroup ownership for backend, web frontend, mobile, and DevOps responsibilities
- wiki-based documentation for planning, meeting notes, and milestone artifacts
- CI/CD workflows for continuous validation and deployment support

#### Evaluation

The team process appears disciplined and well documented. Ownership was visible, planning artifacts were produced on time, and the demo itself was prepared with role assignments and fallback planning.

The clearest strengths were:
- documented communication and planning
- clear sub-team ownership
- regular review through PRs and CI
- a demo plan tied directly to implemented MVP flows

The main improvement areas are:
- recording milestone feedback more explicitly after reviews
- keeping requirements synchronized with actual implementation choices
- attaching formal test reports instead of only describing the strategy

#### Links to screenshots, documents

- [Project Plan](https://github.com/bounswe/bounswe2026group11/wiki/Project-Plan)
- [Communication Plan](https://github.com/bounswe/bounswe2026group11/wiki/Communication-Plan)
- [Responsibility Assignment Matrix](https://github.com/bounswe/bounswe2026group11/wiki/Responsibility-Assignment-Matrix)
- [MVP Demo Plan](https://github.com/bounswe/bounswe2026group11/wiki/MVP-Demo-Plan)
- [Test Plan & Coverage](https://github.com/bounswe/bounswe2026group11/wiki/Test-Plan-&-Coverage)
- [MVP Milestone Deliverables](https://github.com/bounswe/bounswe2026group11/wiki/MVP-Milestone-Deliverables)
