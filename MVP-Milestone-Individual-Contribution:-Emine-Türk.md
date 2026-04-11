# MVP Milestone Individual Contribution: Emine Türk

### Emine Türk (Frontend)

**Responsibilities**
- Developed key components of the web frontend application for the MVP.
- Contributed to user profile management, authentication recovery (forgot password), fallback routing, and event participation actions.
- Improved frontend UX by refactoring user journey flows, specifically focusing on event interactions.
- Managed edge cases, error states, and unauthenticated access scenarios across the whole application.
- Contributed actively to technical requirements and code implementations.

**Main Contributions**
- Implemented the complete **Forgot Password** flow, establishing a secure account recovery structure.
- Built the **Profile Editing** feature, enabling users to seamlessly update their personal model information via the frontend.
- Designed and implemented global **Fallback State Pages**, managing 404 (Not Found) and 403 (Access Denied) errors to provide a polished, unified application experience instead of browser-level crashes.
- Implemented the **Leave Event** functionality, enabling active participants to smoothly withdraw from events.
- Refactored and improved the Leave Event UX loop by migrating the action from the 'My Events' overview cards down to the contextual 'Event Detail' page, thereby preventing accidental clicks and enhancing the user journey.
- Created foundational interactive component stubs during the initial architecture phase of the project structure.

**Pull Requests**
- **[PR #228](https://github.com/bounswe/bounswe2026group11/pull/228)** ([Issue #223](https://github.com/bounswe/bounswe2026group11/issues/223)): Implemented the forgot password flow connecting the UI with backend recovery endpoints.
- **[PR #239](https://github.com/bounswe/bounswe2026group11/pull/239)** ([Issue #168](https://github.com/bounswe/bounswe2026group11/issues/168)): Implemented the profile editing flow for user personal details management.
- **[PR #282](https://github.com/bounswe/bounswe2026group11/pull/282)** ([Issue #189](https://github.com/bounswe/bounswe2026group11/issues/189)): Implemented restricted access (403) and fallback (404) state pages, alongside updating global routing structures.
- **[PR #378](https://github.com/bounswe/bounswe2026group11/pull/378)** (and related refactoring PRs): Added the Leave Event action to the MVP and later refactored the UI to move the action button from the My Events list to the dedicated Event Detail page.
- **[PR #108](https://github.com/bounswe/bounswe2026group11/pull/108)**: Added foundational stub components to the frontend application layout.

**Tests**
- Verified routing behavior, guarded routes, and edge cases for Fallback (404) and Restricted Access (403) pages.
- Tested and handled form validation, disabled states, and error messaging for the Forgot Password and Profile Edit forms.
- Verified the correct rendering, state updates, and potential rollback of the Leave Event action interacting with `EventDetailPage.tsx` and `useEventDetailViewModel`.

**Additional Information**
- Organized the user experience flows iteratively based on testing (e.g. moving the Leave Event button).
- Contributed to team discussions, PR reviews, and feature alignments during the MVP sprint.
