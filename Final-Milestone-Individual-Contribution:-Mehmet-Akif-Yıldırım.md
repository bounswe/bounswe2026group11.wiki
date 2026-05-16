### Mehmet Akif Yıldırım (@asdakif) (Backend / Frontend)

1. **Responsibilities:**
  Backend and web contributor. Responsible for major final-milestone backend work around event participation/access control, tickets, notifications, badges, and public profile APIs; also responsible for major web frontend work including full Turkish/English localization, public profile surfaces, and discovery filtering. Contributed to final-milestone documentation/planning issues as well.

2. **Main Contributions:**
   - Implemented full Turkish/English localization for the web app and followed it with cleanup/fix PRs across discover, validation errors, document language, and remaining UI surfaces ([#508](https://github.com/bounswe/bounswe2026group11/issues/508), [PR #643](https://github.com/bounswe/bounswe2026group11/pull/643), [PR #648](https://github.com/bounswe/bounswe2026group11/pull/648), [PR #651](https://github.com/bounswe/bounswe2026group11/pull/651), [PR #653](https://github.com/bounswe/bounswe2026group11/pull/653))
   - Implemented the badge and achievement system in the backend, and later added historical badge backfill so already-completed events/users could receive awards retroactively ([#435](https://github.com/bounswe/bounswe2026group11/issues/435), [#595](https://github.com/bounswe/bounswe2026group11/issues/595), [PR #545](https://github.com/bounswe/bounswe2026group11/pull/545), [PR #597](https://github.com/bounswe/bounswe2026group11/pull/597))
   - Implemented public profile backend APIs for equipment and showcase assets, then added the public profile page and later badge rendering / join-request profile links on web ([#495](https://github.com/bounswe/bounswe2026group11/issues/495), [#496](https://github.com/bounswe/bounswe2026group11/issues/496), [PR #605](https://github.com/bounswe/bounswe2026group11/pull/605), [PR #607](https://github.com/bounswe/bounswe2026group11/pull/607), [PR #659](https://github.com/bounswe/bounswe2026group11/pull/659))
   - Strengthened backend participation and visibility rules: missing join-flow validations, approximate protected-event locations, pending-invited private event detail access, cancel join requests / revoke invitations, and minimum-age filtering in discovery ([#467](https://github.com/bounswe/bounswe2026group11/issues/467), [#489](https://github.com/bounswe/bounswe2026group11/issues/489), [#460](https://github.com/bounswe/bounswe2026group11/issues/460), [PR #510](https://github.com/bounswe/bounswe2026group11/pull/510), [PR #533](https://github.com/bounswe/bounswe2026group11/pull/533), [PR #542](https://github.com/bounswe/bounswe2026group11/pull/542), [PR #554](https://github.com/bounswe/bounswe2026group11/pull/554), [PR #638](https://github.com/bounswe/bounswe2026group11/pull/638))
   - Added notification orchestration for event cancellation and join-request-related flows, and extended ticketing behavior so it works correctly across all event privacy levels ([#251](https://github.com/bounswe/bounswe2026group11/issues/251), [#547](https://github.com/bounswe/bounswe2026group11/issues/547), [PR #538](https://github.com/bounswe/bounswe2026group11/pull/538), [PR #601](https://github.com/bounswe/bounswe2026group11/pull/601))
   - Added change-password support and audience-oriented event attributes (`child_friendly`, `family_oriented`) in the backend ([#431](https://github.com/bounswe/bounswe2026group11/issues/431), [PR #541](https://github.com/bounswe/bounswe2026group11/pull/541), [PR #576](https://github.com/bounswe/bounswe2026group11/pull/576))

3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [Issue #508](https://github.com/bounswe/bounswe2026group11/issues/508): Added Turkish/English localization to the web app and established the core i18n structure later completed with cleanup/fix PRs.
     - [Issue #435](https://github.com/bounswe/bounswe2026group11/issues/435): Added the badge and achievement system, including backend domain, persistence, service logic, HTTP endpoints, and OpenAPI documentation.
     - [Issue #467](https://github.com/bounswe/bounswe2026group11/issues/467): Added missing event and join-flow constraint validations, including centralized eligibility checks for age/gender restrictions and past-start rejection.
   - **Non-Code-Related:**
     - [Issue #518](https://github.com/bounswe/bounswe2026group11/issues/518): Prepared the Lab 9 Requirements Review work item.
     - [Issue #519](https://github.com/bounswe/bounswe2026group11/issues/519): Prepared the Lab 9 Acceptance Testing Strategy work item.
     - [Issue #522](https://github.com/bounswe/bounswe2026group11/issues/522): Prepared the Lab 9 Individual Acceptance Tests work item.

4. **Pull Requests:**
   - **Merged (final milestone period):**
     - [PR #659](https://github.com/bounswe/bounswe2026group11/pull/659): feat(frontend): public profile badges and join request profile links
     - [PR #653](https://github.com/bounswe/bounswe2026group11/pull/653): fix(frontend): main app i18n cleanup
     - [PR #651](https://github.com/bounswe/bounswe2026group11/pull/651): fix(frontend): localize discover, errors, point picker, and document lang
     - [PR #648](https://github.com/bounswe/bounswe2026group11/pull/648): fix(frontend): bug fixes for TR/EN
     - [PR #643](https://github.com/bounswe/bounswe2026group11/pull/643): feat(frontend): add Turkish/English localization to web app
     - [PR #638](https://github.com/bounswe/bounswe2026group11/pull/638): feat(backend-frontend): add minimum-age event filtering
     - [PR #608](https://github.com/bounswe/bounswe2026group11/pull/608): fix(frontend): allow hosts to end in-progress events
     - [PR #607](https://github.com/bounswe/bounswe2026group11/pull/607): feat(frontend): add public profile page and profile assets
     - [PR #605](https://github.com/bounswe/bounswe2026group11/pull/605): feat(backend): add public profile equipment and showcase APIs
     - [PR #601](https://github.com/bounswe/bounswe2026group11/pull/601): fix(backend): enable ticketing for all event privacy levels
     - [PR #597](https://github.com/bounswe/bounswe2026group11/pull/597): fix(backend): backfill historical badge awards
     - [PR #576](https://github.com/bounswe/bounswe2026group11/pull/576): feat(backend): add child_friendly and family_oriented audience attributes to events
     - [PR #554](https://github.com/bounswe/bounswe2026group11/pull/554): feat(backend): allow users to cancel join requests and hosts to revoke invitations
     - [PR #545](https://github.com/bounswe/bounswe2026group11/pull/545): feat(backend): add badge and achievement system
     - [PR #542](https://github.com/bounswe/bounswe2026group11/pull/542): feat(backend): allow pending-invited users to view private event detail
     - [PR #541](https://github.com/bounswe/bounswe2026group11/pull/541): feat(backend): add change-password endpoint
     - [PR #538](https://github.com/bounswe/bounswe2026group11/pull/538): feat(backend): add notification triggers for event cancellation and join requests
     - [PR #533](https://github.com/bounswe/bounswe2026group11/pull/533): feat(backend): return approximate location for protected events
     - [PR #510](https://github.com/bounswe/bounswe2026group11/pull/510): feat(backend): add missing event and join-flow constraint validations
     - [PR #388](https://github.com/bounswe/bounswe2026group11/pull/388): feat(frontend): add default location editing to profile page
     - [PR #386](https://github.com/bounswe/bounswe2026group11/pull/386): feat(frontend): add favorite locations tab to Favorites page
     - [PR #377](https://github.com/bounswe/bounswe2026group11/pull/377): feat(frontend): show expiry warning banner for events nearing auto-completion
     - [PR #376](https://github.com/bounswe/bounswe2026group11/pull/376): feat(frontend): add favorite toggle button on event detail page
   - **Reviewed:**
     - [PR #655](https://github.com/bounswe/bounswe2026group11/pull/655): fix(frontend): improve discover map card scrolling
     - [PR #556](https://github.com/bounswe/bounswe2026group11/pull/556): feat(backend): add event reporting system
     - [PR #555](https://github.com/bounswe/bounswe2026group11/pull/555): feat(backend): support image attachment for join requests
     - [PR #551](https://github.com/bounswe/bounswe2026group11/pull/551): feat(backend): add discussion and review comments system
     - [PR #537](https://github.com/bounswe/bounswe2026group11/pull/537): chore(backend): add postman collection generator
     - [PR #531](https://github.com/bounswe/bounswe2026group11/pull/531): feat(frontend): add admin notifications and participation management pages
     - [PR #530](https://github.com/bounswe/bounswe2026group11/pull/530): feat(frontend): add backoffice shell and admin list views
     - [PR #529](https://github.com/bounswe/bounswe2026group11/pull/529): feat(backend): add admin notification and manual participation actions

5. **AI Transparency & Documentation:**
   1. **Tool summary:**
      1. Claude (Claude Code): Used for agentic code generation throughout feature implementation. The prompting pattern was conversational: describing the feature to be implemented, manually testing the result, then describing any observed issues and asking for a fix iteratively.
      2. Codex: Used as a debugging assistant during the final milestone period. I mainly used it to inspect code structure, reason about backend/frontend implementation details, diagnose issues, and refine feature behavior while developing and testing changes.
   2. **Prompts:**
      Unfortunately, no formal prompt log was maintained for the agentic code generation sessions, and the conversations were not preserved in a structured form. However, the workflow was generally as described above: describing the intended feature or issue, testing the result manually, and then iterating through follow-up prompts for fixes and refinements.

6. **Individual Testing Efforts:**
   1. `backend/internal/application/badge/service_test.go`, commit `879aa7f`: Unit tests for the badge and achievement system, covering award eligibility and service-level badge behavior for the new backend module.
   2. `backend/internal/application/event/service_test.go`, `backend/internal/domain/join_eligibility_test.go`, `backend/tests_integration/event_test.go`, commits `31dd8d2`, `49811dc`: Unit and integration tests for join-flow eligibility rules, including age/gender rejection and validation behavior.
   3. `backend/internal/application/event/helpers_test.go`, `backend/internal/domain/event_test.go`, commit `119d299`: Tests for approximate protected-event location behavior.
   4. `backend/internal/application/join_request/service_test.go`, `backend/internal/application/invitation/service_test.go`, `backend/internal/adapter/out/httpapi/event_handler/event_handler_test.go`, commit `86d0d44`: Tests for cancel join request and revoke invitation flows.
   5. `backend/internal/application/profile/service_test.go`, `backend/tests_integration/profile_test.go`, `backend/internal/adapter/out/httpapi/image_upload_handler/image_upload_handler_test.go`, commit `3d76fc9`: Service, handler, and integration coverage for public profile equipment/showcase APIs and profile asset upload flows.
   6. `frontend/src/components/LanguageSwitcher.test.tsx`, `frontend/src/contexts/LocaleContext.test.tsx`, `frontend/src/i18n/index.test.ts`, `frontend/src/i18n/locales.test.ts`, `frontend/src/viewmodels/auth/useLoginViewModel.test.tsx`, commit `f7b1069`: Unit tests for the web i18n foundation and localized auth/UI behavior.
   7. `frontend/src/services/profileService.test.ts`, `frontend/src/views/profile/PublicProfilePage.test.tsx`, `frontend/src/views/events/EventDetailPage.test.tsx`, commit `71481be`: Tests for public profile rendering, data loading, and profile-linked event detail behavior.
   8. `backend/internal/application/ticket/service_test.go`, `backend/tests_integration/ticket_test.go`, `backend/internal/application/admin/service_test.go`, commit `28e6704`: Tests for ticketing behavior across event privacy levels and reconfirmation-related ticket activation.
   9. `backend/internal/application/badge/service_test.go`, `backend/internal/application/event/service_test.go`, `backend/internal/application/participation/service_test.go`, commit `29bbb8a`: Tests for historical badge backfill and completion-triggered award recovery.
   10. `backend/internal/application/event/service_test.go`, `backend/tests_integration/event_test.go`, `frontend/src/viewmodels/discover/useDiscoverViewModel.test.ts`, commit `7b445b4`: Backend, integration, and frontend view-model tests for minimum-age filtering in discovery.

7. **Additional Information:**
   I was actively involved in preparing the final demo flow and validating the web application before the presentation. I performed extensive manual end-to-end testing across the main user journeys, including event discovery, joining and join-request flows, localization, profile/public profile pages, and ticket-related interactions. I also helped populate the platform with realistic demo content and used this process to identify regressions, UX inconsistencies, and flow-level issues before the final milestone demo.