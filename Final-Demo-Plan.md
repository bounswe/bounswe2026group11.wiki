# Final Demo Plan

## Demo Goal

The goal of the final milestone demo is to present **Social Event Mapper** as a more complete cross-platform event platform.

The demo should show how users can discover, join, manage, attend, and review events while hosts and administrators manage participation, trust, moderation, and event lifecycle flows.

The final demo extends the MVP journey by demonstrating:

- list and map-based event discovery
- public, protected, and private event participation flows
- invitation-based access for private events
- host-side event management
- event editing, versioning, and reconfirmation
- notifications for participation and event updates
- digital tickets and QR-based attendance validation
- post-event feedback
- moderation and admin review
- improved mobile and web user experience

## Demo Principles

- The demo is a product story, not a technical tutorial.
- All flows should use deployed, live, HTTPS-accessible applications.
- Demo data should be realistic and already prepared.
- Risky or slow setup actions should be avoided during the live presentation.
- Each feature should be explained through user value.
- Web and mobile should feel connected as parts of the same platform.
- The demo should highlight how the platform behaves differently for public, protected, and private events.

## Personas

| Persona | Name | Role | Purpose in Demo |
|---|---|---|---|
| Host | Zeynep Kaya | Event organizer | Creates and manages events, sends private invitations, edits event details, validates tickets |
| Participant | Mert Demir | Regular user | Discovers public/protected events, receives private invitation, joins/requests participation, uses ticket, leaves feedback |
| Existing Participant | Elif Yılmaz | Invited or pre-approved participant | Used for private invitation, ticketing, and history scenarios if needed |
| Admin | Admin User | Platform moderator | Reviews reported events and moderation items |

## Platform Division

| Platform | Main Responsibility |
|---|---|
| Mobile | Discovery, map view, event details, private invitation handling, join/request flow, notifications, tickets, profile, feedback |
| Web | Host dashboard, private event creation, invitation management, event editing/versioning, request approval/rejection, admin/moderation flow |
| Backend | Shared data consistency, privacy enforcement, constraints, statuses, tickets, notifications, moderation, event lifecycle |

## Demo Structure

The demo will follow one connected story:

1. A host creates a private event on the web platform.
2. The host invites a participant to the private event.
3. The participant receives the private event invitation on mobile.
4. The participant opens the invitation and accepts/joins the private event.
5. The participant also explores public/protected events using list and map discovery.
6. The host edits an important detail of the private event.
7. The participant receives an update and reconfirms attendance.
8. The participant receives or views a digital ticket.
9. The host validates attendance using the QR/ticket flow.
10. The participant leaves post-event feedback.
11. An admin reviews a reported event or moderation item.

## User Scenarios

### Scenario 1 — Host Creates a Private Event

**User:** Zeynep Kaya  
**Platform:** Web

Zeynep creates a private event from the web platform. The event is not generally discoverable and should only be visible to invited users.

This scenario demonstrates:

- private event creation
- privacy-level behavior
- host-side event management
- event creation form
- access control rules
- visibility restrictions for private events

### Scenario 2 — Host Invites a Participant

**User:** Zeynep Kaya  
**Platform:** Web

After creating the private event, Zeynep opens the event management page and invites Mert to participate.

This scenario demonstrates:

- invitation-based participation
- private event guest management
- host control over private event access
- participant invitation flow

### Scenario 3 — Participant Receives Private Event Invitation

**User:** Mert Demir  
**Platform:** Mobile

Mert receives an invitation notification for the private event. He opens the notification and navigates to the private event detail page.

This scenario demonstrates:

- invitation notifications
- notification center behavior
- deep-link/navigation behavior
- private event access for invited users
- mobile event detail page

### Scenario 4 — Participant Accepts Private Event Invitation

**User:** Mert Demir  
**Platform:** Mobile

Mert accepts the private event invitation. After accepting, the event appears as part of his participation-related flows.

This scenario demonstrates:

- private event invitation acceptance
- participant state update
- cross-platform state consistency
- private event visibility after invitation

### Scenario 5 — Discovering Public and Protected Events

**User:** Mert Demir  
**Platform:** Mobile

Mert opens the discovery screen and browses other events through list and map views. He sees public and protected events, but not private events unless invited.

This scenario demonstrates:

- event discovery
- search/filter behavior
- list/map toggle
- location-based browsing
- public event visibility
- protected event visibility
- private event exclusion from general discovery

### Scenario 6 — Protected Event Request Flow

**User:** Mert Demir  
**Platform:** Mobile and Web

Mert opens a protected event and sends a join request. The host later approves or rejects the request from the web platform.

This scenario demonstrates:

- protected event participation rules
- request-to-join flow
- host approval/rejection
- contrast between private invitation and protected request-based participation

### Scenario 7 — Event Editing, Versioning, and Reconfirmation

**User:** Zeynep Kaya and Mert Demir  
**Platforms:** Web and Mobile

Zeynep edits a critical private event field, such as time or location. The event version/changelog is updated. Mert receives an update and is asked to reconfirm attendance.

This scenario demonstrates:

- host event editing
- event versioning
- changelog visibility
- critical update handling
- reconfirmation flow
- trust and transparency for participants

### Scenario 8 — Ticketing and Attendance

**User:** Mert Demir and Zeynep Kaya  
**Platforms:** Mobile and Web

Mert views his digital ticket for the private event. Zeynep validates the ticket using the host-side attendance flow.

This scenario demonstrates:

- digital ticket generation
- ticket lifecycle state
- QR-based validation
- attendance tracking
- host admission workflow

### Scenario 9 — Post-Event Feedback

**User:** Mert Demir  
**Platform:** Mobile

After attending a completed event, Mert leaves a rating or comment. The event or host profile reflects feedback and rating count.

This scenario demonstrates:

- completed event flow
- post-event comments/reviews
- rating count
- trust signals
- participation history

### Scenario 10 — Admin Moderation

**User:** Admin User  
**Platform:** Web

The admin opens the moderation panel and reviews a reported event. The admin takes a moderation action or shows the available moderation outcome.

This scenario demonstrates:

- reporting workflow
- admin review
- moderation outcomes
- platform governance

## Proposed Demo Script

> The exact timing can be adjusted depending on the required presentation length.  
> The target flow is around 10 minutes, but lower-priority sections can be shortened if needed.

---

### 0:00 – 0:40 — Opening

**Speaker:** Cansu Er  
**Action:** Open landing page or prepared opening screen.

**Talking Points:**

“Hello, we are presenting the final milestone of Social Event Mapper. Our project has evolved from a basic event discovery MVP into a fuller event platform. Today, we will show the journey from private event creation to invitation, participation, event updates, ticketing, feedback, and moderation across mobile and web.”

**Highlight keywords:**

- Create
- Invite
- Discover
- Participate
- Manage
- Attend
- Review
- Moderate

---

### 0:40 – 1:50 — Web: Host Creates a Private Event

**Speaker:** Mehmet Kaan Ünsel  
**Driver:** Oğuz Özer

**Actions:**

- Open the web app as Zeynep Kaya.
- Navigate to `Create Event`.
- Fill the important event fields:
  - title
  - description
  - category
  - location
  - time interval
  - privacy level = private
  - capacity
  - optional image/tags if visible
- Submit the event.
- Show that the event appears in the host’s event management page.

**Talking Points:**

“Here, the host creates a private event. Unlike public and protected events, private events are not shown in general discovery. They are only accessible to invited users. This is useful for closed groups, internal gatherings, or events where the host wants full control over participation.”

**Highlight:**

- privacy level = `Private`
- event status = `Active`
- participant count starts from zero or host-only state
- event is managed by the host

---

### 1:50 – 2:40 — Web: Host Invites Participant

**Speaker:** Mehmet Kaan Ünsel  
**Driver:** Oğuz Özer

**Actions:**

- Open the newly created private event’s management page.
- Open invitation or guest management section.
- Invite Mert Demir.
- Show invitation status as pending/sent if visible.

**Talking Points:**

“Since this is a private event, users cannot simply find it from discovery and join. The host explicitly invites selected participants. This demonstrates the invitation-based access model for private events.”

**Highlight:**

- private event access is controlled by invitation
- invitation status is visible to the host
- the participant will receive a notification or invitation entry

---

### 2:40 – 3:40 — Mobile: Participant Receives Private Event Invitation

**Speaker:** Buğra Keser  
**Driver:** Sevde Pekköse

**Actions:**

- Switch to the mobile app as Mert Demir.
- Open notification center or invitations page.
- Show private event invitation.
- Tap the invitation.
- Open the private event detail page.

**Talking Points:**

“On the mobile side, the invited participant receives a private event invitation. Even though the event is private and not shown in general discovery, the invited user can access it through the invitation flow.”

**Highlight:**

- invitation notification is clear
- tapping the invitation opens the relevant event
- private event access is granted only to invited users

---

### 3:40 – 4:20 — Mobile: Participant Accepts Private Invitation

**Speaker:** Buğra Keser  
**Driver:** Sevde Pekköse

**Actions:**

- On the private event detail page, tap `Accept Invitation` or equivalent action.
- Show accepted/joined state.
- Optionally show the event in profile/history or upcoming events if available.

**Talking Points:**

“After accepting the invitation, the participant becomes part of the event. This shows how private participation differs from public direct joining and protected request-based joining.”

**Highlight:**

- invitation accepted
- participant state changes
- event becomes available in the user’s participation flow

---

### 4:20 – 5:20 — Mobile: Discovery with List and Map View

**Speaker:** Buğra Keser  
**Driver:** Sevde Pekköse

**Actions:**

- Go to the discovery screen.
- Show event list.
- Search for a public or protected event.
- Apply category or location/radius filter.
- Switch to map view.
- Tap an event marker.
- Open event detail.

**Talking Points:**

“Besides private events, users can still discover public and protected events through the discovery experience. The list view supports quick scanning, while the map view helps users explore events geographically.”

**Highlight:**

- public and protected events appear in discovery
- private events do not appear unless the user is invited
- map view improves location-based exploration
- filters and search support faster discovery

---

### 5:20 – 6:00 — Mobile/Web: Protected Event Request Flow

**Speaker:** Mehmet Kaan Ünsel or Buğra Keser  
**Drivers:** Sevde Pekköse and Oğuz Özer

**Actions:**

- On mobile, open a protected event.
- Tap `Request to Join`.
- Show pending state.
- On web, open host request management page.
- Approve or show an already pending/approved request.

**Talking Points:**

“This protected event demonstrates a different privacy model. Protected events are visible in discovery, but users cannot join directly. They must send a request, and the host decides whether to approve it.”

**Highlight:**

- public = direct join
- protected = request approval
- private = invitation only

---

### 6:00 – 7:10 — Web: Event Editing and Versioning

**Speaker:** Mehmet Kaan Ünsel  
**Driver:** Oğuz Özer

**Actions:**

- Return to the private event management page.
- Edit a critical field, such as:
  - time
  - location
  - meeting point
  - privacy level
- Save changes.
- Show event changelog or version history.
- Mention that participants must reconfirm if the change is critical.

**Talking Points:**

“Hosts can now manage events beyond creation and cancellation. When a critical event detail changes, the system stores the change in the event version history and triggers reconfirmation for approved participants. This helps participants understand what changed before they commit again.”

**Highlight:**

- event editing
- visible changelog/version history
- critical change detection
- reconfirmation requirement

---

### 7:10 – 7:55 — Mobile: Reconfirmation Flow

**Speaker:** Buğra Keser  
**Driver:** Sevde Pekköse

**Actions:**

- Return to mobile as Mert.
- Open event update notification or private event detail page.
- Show changed field/changelog.
- Tap `Reconfirm Attendance`.
- Show reconfirmed state.

**Talking Points:**

“On the participant side, the user can review the important event update and reconfirm attendance. This keeps the event lifecycle transparent and prevents users from missing critical changes.”

**Highlight:**

- event update notification
- changelog visibility
- reconfirmation action
- updated attendance state

---

### 7:55 – 8:55 — Ticketing and Attendance Validation

**Speaker:** Mehmet Kaan Ünsel  
**Drivers:** Sevde Pekköse and Oğuz Özer

**Actions:**

- On mobile, show Mert’s digital ticket or QR code for the accepted private event.
- On web, open host attendance or ticket validation page.
- Validate the ticket or show already validated ticket state.

**Talking Points:**

“After participation is confirmed, the participant can access a digital ticket. Hosts can validate the ticket during the event. This adds the foundation for attendance tracking and admission control.”

**Highlight:**

- digital ticket generated for approved/accepted participant
- ticket has lifecycle state
- QR validation supports attendance confirmation
- host can track attendance

---

### 8:55 – 9:35 — Post-Event Feedback

**Speaker:** Buğra Keser  
**Driver:** Sevde Pekköse

**Actions:**

- Open a completed event from profile/history.
- Submit or show existing rating/comment.
- Show rating count or feedback section.

**Talking Points:**

“After an event is completed, participants can leave feedback. This strengthens trust in the platform by making event quality and organizer reliability more visible.”

**Highlight:**

- completed event state
- feedback/review flow
- rating count
- trust signal for future participants

---

### 9:35 – 10:20 — Admin Moderation Flow

**Speaker:** Cansu Er or Mehmet Kaan Ünsel  
**Driver:** Oğuz Özer

**Actions:**

- Switch to admin/moderation panel.
- Show reported event or pending moderation item.
- Review the report.
- Show moderation action or updated status.

**Talking Points:**

“The final milestone also adds governance features. Users can report inappropriate events, and admins can review them through the moderation flow. This supports trust and safety as the platform grows.”

**Highlight:**

- report review
- admin moderation action
- platform governance
- safety and trust

---

### 10:20 – 10:40 — Closing

**Speaker:** Cansu Er

**Talking Points:**

“To summarize, Social Event Mapper now supports a broader event lifecycle: private invitations, discovery, participation, host management, event updates, ticketing, feedback, and moderation. The web and mobile apps work together to provide a coherent cross-platform event experience.”

## Demo Data Strategy

### User Roles

| User | Role | Purpose |
|---|---|---|
| Zeynep Kaya | Host | Creates private event, invites participants, edits event, validates tickets |
| Mert Demir | Participant | Receives invitation, accepts private event, discovers events, uses ticket, leaves feedback |
| Elif Yılmaz | Existing participant/invitee | Used as backup invited user or pre-approved participant |
| Admin User | Admin/moderator | Reviews reported events and moderation queue |

### Pre-Populated Events

| Event Type | Purpose |
|---|---|
| Private active event | Backup if live private event creation fails |
| Public active event | Demonstrates direct join and discovery |
| Protected active event | Demonstrates request-to-join and approval |
| Event with pending invitation | Backup for private invitation flow |
| Event with accepted invitation | Backup for ticketing and reconfirmation |
| Event with pending join request | Backup for protected request flow |
| Event with approved participant | Supports ticketing and attendance demo |
| Event with critical update | Supports versioning and reconfirmation |
| Completed event | Supports feedback/review flow |
| Canceled event | Supports lifecycle state visibility |
| Reported event | Supports admin moderation demo |

### Required Pre-Populated States

- At least one private event
- At least one pending private invitation
- At least one accepted private invitation
- At least one invitation notification
- At least one event update notification
- At least one protected event with pending join request
- At least one approved participant
- At least one generated digital ticket
- At least one valid or used ticket state
- At least one completed event with existing feedback
- At least one reported event awaiting admin review
- At least one event with changelog/version history
- At least one canceled event
- At least one public event visible in discovery
- At least one protected event visible in discovery

### Edge Case Data

| Edge Case | Reason |
|---|---|
| Private event | Shows invitation-only visibility |
| Protected event | Shows request-based participation |
| Public event | Shows direct joining |
| Full or near-full event | Shows capacity constraint behavior if needed |
| Canceled event | Shows lifecycle handling |
| Completed event | Enables feedback and history |
| Reported event | Enables moderation flow |
| Event with changed time/location | Demonstrates reconfirmation |
| Event with pending invitation | Avoids relying on live invitation creation |
| Event with generated ticket | Avoids relying on live ticket generation |

## Role Assignment

### Active Speaking Roles

| # | Role | Responsibility | Person |
|---|---|---|---|
| 1 | Moderator / Opener / Closer | Introduces the demo, explains overall story, handles transitions | Cansu Er |
| 2 | Web Driver | Performs host and admin actions on web | Oğuz Özer |
| 3 | Web-side Narrator | Explains private event creation, invitation management, event versioning, ticket validation, moderation | Mehmet Kaan Ünsel |
| 4 | Mobile Driver | Performs mobile invitation, discovery, join/request, notifications, ticket, feedback actions | Sevde Pekköse |
| 5 | Mobile-side Narrator | Explains participant journey, private invitation, discovery, reconfirmation, mobile UX | Buğra Keser |

### Support Roles

| # | Role | Responsibility | Person |
|---|---|---|---|
| 6 | Timekeeper | Tracks timing and gives silent cues | Utku Yiğit Demir |
| 7 | Observer / Note Taker | Watches instructor/customer reactions and records feedback | Mehmet Akif Yıldırım |
| 8 | Observer / Backup Support | Takes notes and helps if a transition or technical issue occurs | Emine Türk |

## Rehearsal Checklist

Before the final demo, the team should rehearse the full flow and verify:

- [ ] Web app is deployed and accessible with `https://`
- [ ] Mobile app build/demo environment is ready
- [ ] Demo accounts are created
- [ ] Demo accounts are already authenticated where possible
- [ ] Required demo data exists
- [ ] Private event creation works
- [ ] Private invitation flow works
- [ ] Invitation notification appears or pre-created notification exists
- [ ] Private event is not visible in general discovery for non-invited users
- [ ] Invited user can access the private event
- [ ] Web and mobile show consistent event states
- [ ] Public event direct join works or backup state exists
- [ ] Protected event request flow works or backup state exists
- [ ] Approval flow works or backup state exists
- [ ] Notification center has relevant data
- [ ] Map view loads correctly
- [ ] Event editing/versioning screen is ready
- [ ] Reconfirmation flow is ready
- [ ] Ticket screen is ready
- [ ] Ticket validation flow is ready
- [ ] Feedback flow is ready
- [ ] Admin moderation flow is ready
- [ ] Backup tabs/screenshots are prepared
- [ ] Timekeeper has timing checkpoints
- [ ] Speakers know their transitions

## Backup Plan

| Failure Case | Backup Action |
|---|---|
| Internet connection fails | Use backup hotspot or recorded screenshots/video only if necessary |
| Deployed web app is slow | Use preloaded tabs and avoid refreshing |
| Mobile app crashes | Restart from prepared screen or use backup device |
| Private event creation fails | Switch to pre-created private event |
| Invitation creation fails | Use pre-created pending invitation |
| Invitation notification does not appear | Open invitations page or use pre-created notification |
| Invited event does not open from notification | Open the event directly from invitations/upcoming events |
| Map does not load | Switch to list discovery and explain map support briefly |
| Protected join request creation fails | Use pre-created pending request |
| Approval does not update immediately | Refresh preloaded participant screen or use already approved request |
| Event edit fails | Show pre-created event with changelog |
| Reconfirmation flow fails | Show event detail with pending reconfirmation state |
| Ticket generation fails | Show pre-generated ticket |
| QR validation fails | Show already validated ticket state |
| Admin moderation action fails | Show pending report and explain available action |
| Time runs short | Skip protected request comparison and detailed admin flow; prioritize private invitation, discovery, versioning, ticketing |

## Priority if Time Is Limited

If the demo needs to be shortened, prioritize:

1. Private event creation
2. Private invitation flow
3. Mobile invitation acceptance
4. Discovery with list/map
5. Event editing and reconfirmation
6. Ticketing
7. Feedback
8. Admin moderation
9. Protected request comparison

## Final Notes

The demo should present Social Event Mapper as a coherent platform rather than a collection of separate features.

The strongest story is:

A host creates a private event, invites a participant, the participant accepts the invitation, receives updates, reconfirms after important changes, attends with a ticket, gives feedback, and the platform remains trustworthy through moderation and host-side management.

This flow demonstrates the final milestone’s main value: a fuller event lifecycle across discovery, participation, communication, attendance, trust, and governance.