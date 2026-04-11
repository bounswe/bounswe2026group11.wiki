## D6. Milestone Review

### D6.1 Project Status

#### Summary and milestone alignment

The milestone under review is the **MVP target delivery dated April 7, 2026**. As defined in the [MVP Milestone](https://github.com/bounswe/bounswe2026group11/wiki/MVP-Milestone) page, the goal was to deliver a usable first version of **Social Event Mapper** centered on registration, event creation, discovery, participation, and host-side management. Based on the implemented backend, web, and mobile flows, together with the [MVP Demo Plan](https://github.com/bounswe/bounswe2026group11/wiki/MVP-Demo-Plan), we consider the MVP milestone goals to have been achieved within the finalized MVP scope.

The delivered MVP provides a coherent end-to-end journey across all three layers:
- authentication, session handling, and profile setup
- profile management and participation history
- event creation, host management, and event cancellation
- list-based event discovery with search and filtering
- public join flow and protected join-request approval flow
- favorites, favorite locations, and event metrics
- deployment support, CI/CD workflows, release packaging, and OpenAPI documentation

The alignment between the milestone goals and the implemented MVP can be summarized as follows:

| MVP goal defined in the milestone | Status | How it was achieved |
|---|---|---|
| Deliver a usable first version of the platform | Completed | A working full-stack baseline was produced across backend, web, and mobile, and organized into a demoable story |
| Support user access and account setup | Completed | Registration/login, session handling, forgot-password flow, and profile management are implemented |
| Support host-side event creation and management | Completed | Hosts can create events, monitor their own events, review requests, and cancel events |
| Support event discovery and filtering | Completed | Users can browse events in list view, search by keyword, and filter by category, location, radius, and time |
| Support participation flows based on privacy rules | Completed | Public events allow direct joining, while protected events require a host-approved join request |
| Support engagement and continuity features | Completed | Favorites, favorite locations, profile/history pages, and event metrics are available in the MVP |
| Keep the product reviewable and deployable | Completed | The project includes release artifacts, CI workflows, deployment automation, and a dedicated MVP demo plan |

#### Development decisions and scope changes

While the milestone goals were achieved, several important development decisions were made to keep the MVP focused and deliverable:

- We prioritized a **coherent, testable end-to-end core flow** over breadth. Instead of trying to implement every long-term feature, the MVP concentrated on the shortest path from account access to discovery, participation, and host management.
- We intentionally split platform responsibilities: **web** was used mainly for host-side tasks such as event creation and request management, while **mobile** focused on discovery, joining, favorites, and profile/history flows. This decision also matches the [MVP Demo Plan](https://github.com/bounswe/bounswe2026group11/wiki/MVP-Demo-Plan).
- Although early customer feedback emphasized both **list view and map view**, the team adopted a **list-first discovery strategy** for the MVP. This preserved the core discovery value while reducing implementation and demo risk.
- The MVP implemented **public** and **protected** participation flows as the primary privacy model for this milestone, while invitation-heavy **private-event** flows were intentionally left for later work.
- Request tracking was kept **page-based** in host and participant views instead of building a full real-time notification center during the MVP.
- The team also refined some technical details during development, such as using an **email OTP flow** for MVP registration and recovery, and keeping the create-event flow centered on reliable point-based location input even though route-based events remain part of the broader product direction.
- Advanced features such as discussion/comments, moderation/reporting, rich notifications, full event version history, and reconfirmation logic were treated as **post-MVP extensions** rather than blockers for the first usable release.

These decisions did not reduce the milestone's main value; rather, they made it possible to satisfy the actual MVP objective stated in the milestone page: delivering a usable and reviewable first version of the product.

#### Customer feedback, elicitation impact, and reflections

Customer and stakeholder conversations had a direct effect on both the MVP scope and the wording of the requirements. The most helpful elicitation questions were the ones that clarified **behavior and priority**, not just desirable features:

- **Question 12 ("How should users discover events?")** was especially important because it clarified that discovery should ultimately support both list and map views. This directly shaped the product direction and led to the MVP decision to start with a stable list/search/filter flow first.
- **Question 14 ("How should the system handle event updates or cancellations?")** was highly influential because it turned event lifecycle into a concrete requirement set. The answers led to explicit status handling, visibility of canceled events, and later lifecycle-oriented requirements such as versioning and reconfirmation.
- **Question 15 ("What should be the minimum features of the first version?")** was the key scope-setting question. It helped separate must-have MVP flows from valuable but non-essential ideas.
- **Questions 7, 9, and 10** were also important because they transformed event pages from simple listings into richer domain objects with visible metrics, optional constraints, and clearer participation expectations.

Several stakeholder responses directly transformed the requirements and our implementation priorities:

- The customer's request for **three privacy tiers** and a **pending-request approval mechanism** shaped the privacy and participation model. For the MVP, this became a concrete focus on **public** and **protected** flows.
- The request that canceled events should **remain visible with a clear status** transformed the lifecycle model and reinforced the use of `Active`, `Completed`, and `Canceled` states.
- Feedback that participant counts and save counts should be visible made **event metrics**, **favorites**, and **history-based trust signals** part of the MVP story rather than optional polish.
- Stakeholder feedback on **Google Maps navigation**, **discussion/comments**, **custom tags**, **category suggestions**, **event reporting**, and **moderation** expanded and clarified the requirements set, even where some of these items were consciously deferred beyond the MVP.
- Feedback about requirement wording and consistency also helped improve the quality of the requirements document itself, not only the feature list.

In addition to the earlier elicitation meetings, the MVP demo also produced concrete feedback for the next milestone:

- The customer requested **file attachment support for join requests**, especially image or PDF upload, so that users can provide evidence for event-specific constraints.
- The customer requested that **discovery results should respect age and gender restrictions more strictly**, so users should be shown events they are eligible for and ineligible events should be filtered out.
- The customer requested a short **privacy-level explanation on the create-event screen** so that hosts can better understand the difference between public, protected, and private visibility/participation models before publishing an event.

These items do not block the MVP story we demonstrated, but they are valuable usability and domain-fit improvements. They were recorded as actionable feedback and will be addressed as part of the **Final Milestone** scope.

Our main reflection is that the most valuable feedback was the feedback that reduced ambiguity and revealed where the current MVP could better match real usage. It helped the team convert a broad product idea into a smaller but complete first release, while also identifying the highest-value refinements for the next iteration. In hindsight, the team could have documented some scope reductions even earlier and linked each major feedback item more explicitly to the corresponding requirement update; however, the milestone as a whole shows that the team was able to absorb feedback, make pragmatic scope decisions, and still deliver all core MVP goals promised in the [MVP Milestone](https://github.com/bounswe/bounswe2026group11/wiki/MVP-Milestone) page.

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

The following requirements are addressed in the MVP:

- `1.1.3`, `1.1.4`, `1.2.1`-`1.2.3`, `1.3.1`
- `2.1.1`-`2.1.5`, `2.2.2`, `2.3.1`-`2.3.3`, `2.4.1`
- Portions of `3.1.1`-`3.1.3`
- `3.2.1`-`3.2.3`, `3.3.1`,`3.3.2`
- `4.1.1`-`4.1.4`
- `4.4.1`-`4.4.3`
- Portions of `4.5.1`-`4.5.6`
- `5.1.1`
- `5.2.1`, `5.3.1`-`5.3.2`, `5.4.1`-`5.4.2`, `5.5.1`-`5.5.2`, `5.6.1`-`5.6.2`,`5.7.1`-`5.7.2`
- `6.1.1`-`6.1.2`, `6.2.1`-`6.2.2`
- `6.3.1`-`6.3.3`
- `6.4.2`
- `8.1.1`,`8.3.1`
- `11.1.1`-`11.1.2`, `11.2.1`
- `13.1.1`-`13.1.2`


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

Web App: [Web App Frontend Coverage HTML Report](https://bounswe.github.io/bounswe2026group11/frontend-coverage.html)

Mobile App: [Mobile Coverage HTML Report](https://bounswe.github.io/bounswe2026group11/mvp-review/mobile/coverage/index.html) | [XML](https://bounswe.github.io/bounswe2026group11/mvp-review/mobile/mobile-junit.xml)


#### D6.4.3 Impact Analysis

The impact analysis is based on the project’s [Test Plan & Coverage](https://github.com/bounswe/bounswe2026group11/wiki/Test-Plan-&-Coverage) page, the configured CI workflows, and the generated backend, frontend, and mobile test reports.

Coverage:
- Automated tests exist for backend, frontend, and mobile, and core MVP flows are covered by a combination of automated and manual testing.
- The backend report uses Go’s built-in **statement coverage** tooling and shows **41.3% total statement coverage**. It provides detailed file-level and line-highlighted visibility into covered and uncovered code paths.
- Backend coverage is strongest in several core business and handler areas, including event validation, join request handling, participation logic, rating helpers, authentication validation, event handlers, image upload handlers, middleware, and favorite location handling.
- The backend report also reveals lower or missing automated coverage in some infrastructure and bootstrap-oriented files, such as server startup, database initialization, JWT adapters, PostgreSQL repository adapters, and some wiring/configuration paths. These areas are partly exercised through integration tests and deployment/manual verification, but they remain candidates for stronger automated coverage.
- The frontend report covers **44 files** and shows **21.1% statement coverage, 52.7% branch coverage, 32.2% function coverage, and 21.1% line coverage**.
- Frontend coverage is concentrated in important MVP-facing areas such as app routing, authenticated API client behavior and token refresh handling, validation utilities, event status helpers, image resize logic, event detail view-model behavior, favorites state management, my-events state handling, and key event page rendering behavior.
- The frontend report also shows comparatively lower coverage in some shared shell components, route guards, logo/branding components, and other UI structure files that are less directly exercised by the current automated suite.
- The mobile test suite covers utility functions, API/service logic, session management, authentication flows, event creation and detail flows, favorite events/locations, profile flows, and selected UI components.
- The generated mobile coverage report shows **75.55% statement coverage, 59.92% branch coverage, 66.50% function coverage, and 77.12% line coverage**.

Bug Detection:
1. Backend CI includes static checks, linting, unit tests, integration tests, and Docker image verification.
2. Backend tests help detect regressions in authentication, event discovery and validation, join request handling, participation, ratings, image upload, favorite locations, and HTTP handler behavior.
3. Frontend tests help detect regressions in routing, token refresh behavior, validators, event detail interactions, favorites state, my-events filtering, and selected page-level rendering behavior.
4. Mobile tests help detect regressions in auth, discovery, event detail, favorites, profile, validation, and participation flows.
5. The mobile test execution report confirms that all mobile tests passed successfully: **29 test suites and 352 tests passed**.
6. The mobile XML report provides a machine-readable execution summary with **352 tests, 0 failures, and 0 errors**.

Readiness:
- The system is ready for MVP-level review and demo of the core user journeys.
- The backend, frontend, and mobile reports provide concrete evidence that important business flows are covered by automated tests.
- The passing automated suites provide confidence that the main implemented flows behave as expected across the three surfaces.
- Remaining risks are mostly related to limited automated coverage for some UI edge cases, platform-specific mobile behavior, infrastructure/bootstrap code, and flows that still require manual end-to-end validation.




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
| Sevde Pekköse | Mobile | [MVP Milestone Individual Contribution: Sevde Pekköse](https://github.com/bounswe/bounswe2026group11/wiki/MVP-Milestone-Individual-Contribution:-Sevde-Pekköse) |
| Oğuz Özer | Frontend | [MVP Milestone Individual Contribution: Oğuz Özer](https://github.com/bounswe/bounswe2026group11/wiki/MVP-Milestone-Individual-Contribution:-O%C4%9Fuz-%C3%96zer) |
| Mehmet Akif Yıldırım | Backend | [MVP Milestone Individual Contribution: Mehmet Akif Yıldırım](https://github.com/bounswe/bounswe2026group11/wiki/MVP-Milestone-Individual-Contribution:-Mehmet-Akif-Yıldırım) |
| Cansu Er | Mobile | [MVP Milestone Individual Contribution: Cansu Er](https://github.com/bounswe/bounswe2026group11/wiki/MVP-Milestone-Individual-Contribution:-Cansu-Er)|
| Emine Türk | Frontend | [MVP Milestone Individual Contribution: Emine Türk](https://github.com/bounswe/bounswe2026group11/wiki/MVP-Milestone-Individual-Contribution:-Emine-T%C3%BCrk)|

