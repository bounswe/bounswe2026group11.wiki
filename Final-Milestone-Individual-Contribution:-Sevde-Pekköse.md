### Sevde Pekköse (@sevdepekkose) (Mobile)

1. **Responsibilities:**
   Mobile contributor. Responsible for major mobile-side work across home/discovery flows, profile and session management, private event participation flows, ticket wallet/check-in, public profile and badge surfaces, audience filters, and final milestone mobile testing/validation artifacts.

2. **Main Contributions:**
   - Implemented the mobile ticket wallet and host check-in/scanning flow, then followed it with synchronization, scanner race-condition, and UI consistency fixes so ticketing worked reliably in the final demo period ([#474](https://github.com/bounswe/bounswe2026group11/issues/474), [#620](https://github.com/bounswe/bounswe2026group11/issues/620), [PR #586](https://github.com/bounswe/bounswe2026group11/pull/586), [PR #619](https://github.com/bounswe/bounswe2026group11/pull/619), [PR #632](https://github.com/bounswe/bounswe2026group11/pull/632))
   - Added the mobile public user profile screen and badge system, including public profile navigation, badge modals, and profile-linked event interactions ([#437](https://github.com/bounswe/bounswe2026group11/issues/437), [#497](https://github.com/bounswe/bounswe2026group11/issues/497), [PR #609](https://github.com/bounswe/bounswe2026group11/pull/609))
   - Implemented private-event and participation-management flows on mobile, including invitation handling, join-request withdrawal, invitation revocation, join-request image attachments, and event reporting UX ([#471](https://github.com/bounswe/bounswe2026group11/issues/471), [#426](https://github.com/bounswe/bounswe2026group11/issues/426), [#463](https://github.com/bounswe/bounswe2026group11/issues/463), [#480](https://github.com/bounswe/bounswe2026group11/issues/480), [PR #532](https://github.com/bounswe/bounswe2026group11/pull/532), [PR #574](https://github.com/bounswe/bounswe2026group11/pull/574), [PR #578](https://github.com/bounswe/bounswe2026group11/pull/578), [PR #579](https://github.com/bounswe/bounswe2026group11/pull/579))
   - Expanded mobile discovery and event usability with the home page, search/filter infrastructure, audience attribute filters, mini-map/native navigation integration, and total rating count presentation ([#500](https://github.com/bounswe/bounswe2026group11/issues/500), [#469](https://github.com/bounswe/bounswe2026group11/issues/469), [#506](https://github.com/bounswe/bounswe2026group11/issues/506), [#503](https://github.com/bounswe/bounswe2026group11/issues/503), [PR #550](https://github.com/bounswe/bounswe2026group11/pull/550), [PR #623](https://github.com/bounswe/bounswe2026group11/pull/623), [PR #627](https://github.com/bounswe/bounswe2026group11/pull/627))
   - Implemented change-password flow, and public profile-related refinements ([#433](https://github.com/bounswe/bounswe2026group11/issues/433) ,[PR #548](https://github.com/bounswe/bounswe2026group11/pull/548))
   - Added major final-milestone test and validation support by creating Maestro E2E flows, stabilizing dev-build automation, publishing mobile MVP/final review test reports, and iteratively fixing regressions discovered during end-to-end validation ([PR #656](https://github.com/bounswe/bounswe2026group11/pull/623))

3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [Issue #474](https://github.com/bounswe/bounswe2026group11/issues/474): Added the mobile ticket wallet and check-in system, including ticket viewing, live QR behavior, scanning flows, and mobile-side ticket state handling.
     - [Issue #497](https://github.com/bounswe/bounswe2026group11/issues/497): Added the public user profile screen and badge system on mobile, including badge presentation and public-profile navigation from event-related surfaces.
     - [Issue #471](https://github.com/bounswe/bounswe2026group11/issues/471): Added full private event creation support for mobile.
   - **Non-Code-Related:**
     - [Issue #522](https://github.com/bounswe/bounswe2026group11/issues/522): Wrote individual acceptance test cases for Lab 9 to define user-facing test scenarios.
     - [Issue #662](https://github.com/bounswe/bounswe2026group11/issues/662): Created the test execution reports for backend, frontend, and mobile and filled section 4.6.
     - [Issue #518](https://github.com/bounswe/bounswe2026group11/issues/518): Wrote requirements review part of the Lab 9.

4. **Pull Requests:**
   - **Merged (final milestone period):**
     - [PR #656](https://github.com/bounswe/bounswe2026group11/pull/656): Add mobile Maestro E2E flows and default home map view
     - [PR #632](https://github.com/bounswe/bounswe2026group11/pull/632): fix(mobile): optimize ticket synchronization and fix scanner race conditions
     - [PR #627](https://github.com/bounswe/bounswe2026group11/pull/627): feat(mobile): add audience attribute filters and UI indicators
     - [PR #623](https://github.com/bounswe/bounswe2026group11/pull/623): feat(mobile): display total rating counts on profile and event screens
     - [PR #619](https://github.com/bounswe/bounswe2026group11/pull/619): fix(mobile): stabilize mobile ticketing and refine event UI consistency
     - [PR #609](https://github.com/bounswe/bounswe2026group11/pull/609): feat(mobile): add public user profile screen and badge system
     - [PR #586](https://github.com/bounswe/bounswe2026group11/pull/586): feat(mobile): mobile ticket wallet and checkin
     - [PR #579](https://github.com/bounswe/bounswe2026group11/pull/579): feat(mobile): implement event reporting and refine join request UI
     - [PR #578](https://github.com/bounswe/bounswe2026group11/pull/578): feat(mobile): add image attachment support to join requests
     - [PR #574](https://github.com/bounswe/bounswe2026group11/pull/574): feat(mobile): implement join request withdrawal and invitation revocation
     - [PR #560](https://github.com/bounswe/bounswe2026group11/pull/560): feat(mobile): refine notification system
     - [PR #550](https://github.com/bounswe/bounswe2026group11/pull/550): feat(mobile): integrate mini-map and native navigation in event details
     - [PR #548](https://github.com/bounswe/bounswe2026group11/pull/548): feat(mobile): implement change password flow
     - [PR #532](https://github.com/bounswe/bounswe2026group11/pull/532): feat(mobile): add private event creation and privacy helper text
   - **Reviewed:**
     - [PR #647](https://github.com/bounswe/bounswe2026group11/pull/647): feat(mobile): allow editing event photo
     - [PR #642](https://github.com/bounswe/bounswe2026group11/pull/642): fix(frontend): show past invitations in invitations page
     - [PR #640](https://github.com/bounswe/bounswe2026group11/pull/640): feat(mobile): allow multi-select category filter in discovery
     - [PR #630](https://github.com/bounswe/bounswe2026group11/pull/630): feat(mobile): add event map clustering and location overlays 
     - [PR #628](https://github.com/bounswe/bounswe2026group11/pull/628): feat(mobile): move invitations to profile and improve create flow
     - [PR #612](https://github.com/bounswe/bounswe2026group11/pull/612): feat(mobile): add Turkish/English localization to mobile app
     - [PR #611](https://github.com/bounswe/bounswe2026group11/pull/611): feat(mobile): improved the ui and ux
     - [PR #604](https://github.com/bounswe/bounswe2026group11/pull/604): feat(mobile): host event editing and attendance reconfirmation on detail
     - [PR #594](https://github.com/bounswe/bounswe2026group11/pull/594): feat(mobile): fixed inconsistencies in the mapview, event detail screen and agreed backend invitations contract
     - [PR #573](https://github.com/bounswe/bounswe2026group11/pull/573): feat(mobile): show approximate-location indicator for protected events
     - [PR #572](https://github.com/bounswe/bounswe2026group11/pull/572): feat(mobile): create and render route-type events on mobile
     - [PR #568](https://github.com/bounswe/bounswe2026group11/pull/568): feat(mobile): polish map view layout, category markers, and event cal…
     - [PR #557](https://github.com/bounswe/bounswe2026group11/pull/557): fix(backend): stop stale QR streams on disconnect
     - [PR #549](https://github.com/bounswe/bounswe2026group11/pull/549): feat(mobile): added the map view toggle to event discovery screen
     - [PR #544](https://github.com/bounswe/bounswe2026group11/pull/544): feat(mobile): implement dark mode across the mobile app
     - [PR #539](https://github.com/bounswe/bounswe2026group11/pull/539): feat(mobile): adds a full in-app notification center to the mobile client 

5. **AI Transparency & Documentation:**
   1. **Tool summary:**
      1. Codex: Used mainly for debugging, code inspection, and repository/history tracing. Also used as the primary assistant for authoring E2E test scripts and view-model debugging. It provided real-time code suggestions and helped generate the repetitive YAML structures for Maestro test flows.
      2. Antigravity: Used for agentic code generation throughout feature implementation. The prompting pattern was conversational: describing the feature to be implemented, manually testing the result, then describing any observed issues and asking for a fix iteratively. It was specifically utilized for cross-layer analysis (checking backend logic to implement mobile flows).
   2. **Example Prompts:**
      - "I am now on the correct feature branch and I want to implement E2E tests for the mobile application. What are the necessary steps to configure the environment and author the first automated test flow?"
      - "Analyze the backend to understand the QR token generation and validation logic. Based on this, implement the corresponding mobile flow to support dynamic QR fetching, ensuring that these changes do not affect any other existing components or navigation flows."

6. **Individual Testing Efforts:**
   1. `mobile/src/services/ticketService.test.ts`, `mobile/src/viewmodels/event/useEventDetailViewModel.test.tsx`, `mobile/src/viewmodels/event/useMyEventsViewModel.test.tsx`, `mobile/src/viewmodels/ticket/useTicketViewModel.test.tsx`, `mobile/src/views/event/EventDetailView.test.tsx`, `mobile/src/views/events/MyEventsView.test.tsx`, commit `c846723`: Unit and view-model coverage for the mobile ticket wallet, event detail ticket behavior, and host/my-events ticket flows.
   2. `mobile/src/viewmodels/ticket/useTicketViewModel.test.tsx`, commit `17d7cdc`: Test coverage for ticket synchronization behavior while fixing scanner race conditions and polling issues.
   3. `mobile/src/viewmodels/profile/useChangePasswordViewModel.test.tsx`, commit `36eb9ce`: Unit tests for the change-password flow, validation behavior, and profile integration on mobile.
   4. `mobile/src/viewmodels/home/useHomeViewModel.test.tsx`, commit `9eee5c8`: Coverage for mobile home/discovery filters and user-driven search behavior.
   5. `mobile/src/viewmodels/profile/useProfileViewModel.test.tsx`, `mobile/src/viewmodels/profile/usePublicProfileViewModel.test.tsx`, `mobile/src/viewmodels/profile/useEditProfileViewModel.test.tsx`, commit `f035c0e`: Tests for public profile rendering, badge/profile state handling, and profile-related mobile view-model behavior.
   6. `mobile/src/viewmodels/event/useEventDetailViewModel.test.tsx`, commit `542cb0c`: Tests for the event feedback flow and event-detail state transitions.
   7. `mobile/src/services/api.test.ts`, `mobile/src/services/sessionManager.test.ts`, commits `f2e8334`, `2963652`: Tests for refresh-token session handling, API/session-manager integration, and persistent mobile auth behavior.
   8. `mobile/src/views/profile/EditProfileView.test.tsx`, commit `6bc13be`: Test maintenance and stabilization for the edit-profile flow while aligning auth/profile screens.
   9. `mobile/src/views/event/EventDetailView.test.tsx`, `mobile/src/views/event/CreateEventView.test.tsx`, commit `dd2c9dc`: Regression-oriented test fixes while resolving console errors and mobile test instability.
   10. `mobile/.maestro/login-flow.yaml`, `mobile/.maestro/host-approve-join-request-test.yaml`, `mobile/.maestro/my-events-view-ticket-test.yaml`, `mobile/.maestro/protected-event-join-request-test.yaml`, commit `7cf5373`: End-to-end mobile Maestro coverage for core demo journeys including login, invitations, join requests, favorites, editing, and ticket-related flows.

7. **Additional Information:**
   Beyond feature implementation, I produced mobile testing/report artifacts, added Maestro E2E coverage for critical user journeys, and repeatedly stabilized ticketing, notifications, navigation, and profile flows based on issues discovered during manual end-to-end testing and dev-build verification.