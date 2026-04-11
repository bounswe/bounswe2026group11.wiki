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
| D7. Individual Contributions | Draft | This page |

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

The detailed testing strategy, coverage matrix, user acceptance criteria, and acceptance threshold are documented on the following page:

- [Test Plan & Coverage](https://github.com/bounswe/bounswe2026group11/wiki/Test-Plan-&-Coverage)

The project uses:
- backend unit tests
- backend integration tests with PostgreSQL and testcontainers
- frontend unit/UI tests with Vitest
- mobile tests with Jest
- manual API testing through Swagger UI
- manual UI testing for end-to-end demo flows

#### D6.4.2 Test Execution Reports

Backend API: [Backend Coverage HTML Report](https://bounswe.github.io/bounswe2026group11/backend-coverage.html)

Web App: TODO  
Mobile App: TODO

#### D6.4.3 Impact Analysis

The impact analysis is based on the project’s [Test Plan & Coverage](https://github.com/bounswe/bounswe2026group11/wiki/Test-Plan-&-Coverage) page and the configured CI workflows.

Coverage:
- Automated tests exist for backend, frontend, and mobile.
- Core MVP flows are covered by a combination of automated and manual testing.

Bug Detection:
1. Backend CI includes static checks, linting, unit tests, integration tests, and Docker image verification.
2. Frontend and mobile test suites help detect regressions in auth, discovery, event detail, favorites, and participation flows.

Readiness:
- The system is ready for MVP-level review and demo of the core user journeys.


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

## D7. Individual Contributions

| Team Member | Subgroup | Individual Contribution Page |
|---|---|---|
| Buğra Keser | Mobile | [MVP Milestone Individual Contribution: Buğra Keser](https://github.com/bounswe/bounswe2026group11/wiki/MVP-Milestone-Individual-Contribution:-Bu%C4%9Fra-Keser) |


