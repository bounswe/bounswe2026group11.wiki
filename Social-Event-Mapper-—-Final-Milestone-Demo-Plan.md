# Social Event Mapper — Final Milestone Demo Plan

## Demo Goal

Show how Social Event Mapper has evolved from an MVP into a broader cross-platform platform by focusing on features that were **not central in the MVP demo**:

- map-based and location-aware discovery
- favorite locations as reusable discovery centers
- protected-event participation with host approval
- in-app notifications
- ticket visibility and admin/backoffice verification
- private-event invitation flow
- coherent behavior across mobile, web, and admin surfaces

## Live Demo Requirement

- **Deployment URL:** `https://www.socialeventmapper.com`
- **Constraint:** the demo must be shown on the deployed HTTPS version, not localhost
- **Preparation rule:** all tabs, devices, and user sessions should already be authenticated before the demo starts

## Personas

| Persona | Name | Role |
|---------|------|------|
| Persona 1 — Host | Zeynep Kaya | Hosts a protected event and a private event, reviews join requests on web, and manages participant approvals |
| Persona 2 — Participant | Mert Demir | Uses the mobile app to discover events via map and favorite locations, sends join requests, receives notifications, and accepts private invitations |
| Persona 3 — Admin | Elif Yılmaz | Uses the backoffice to inspect ticket and notification state after live participant actions |

## Platform Division

- **Web:** host-side join request approval, event management, admin/backoffice verification
- **Mobile:** map-based discovery, favorite location selection, join request submission, notification inbox, private invitation acceptance

## 8-Minute Demo Timeline

### 0:00 – 0:35 — Opening
**Cansu Er**

**What to say:**
“Hello, we are presenting the final milestone version of Social Event Mapper. In this demo, we will focus on the features that extend the project beyond the MVP: map-based discovery, approval-driven participation, notifications, ticket visibility, and admin support across a live deployed system.”

**Action:**
Open the deployed landing page or opening slide with 4 keywords:

- **Discover**
- **Approve**
- **Notify**
- **Verify**

---

### 0:35 – 1:55 — Mobile: Discover a protected event using map and favorite location
**Sevde Pekköse and Buğra Keser**

**Action:**
- Participant is already logged in on mobile
- Open the **Home / Discovery** screen
- Show the **List / Map toggle**
- Select a pre-saved **favorite location**
- Apply a **radius** filter around that location
- Optionally use a keyword or category filter very briefly
- Show that multiple realistic events exist
- Open the target **protected event**

**What to say:**
“This part shows how discovery has expanded beyond the MVP. Users can now browse with map support, reuse favorite locations as discovery centers, and narrow results with location-aware filtering.”

**Highlight:**
- map view is active
- favorite location is used as the center
- the protected event is discoverable but not directly joinable

---

### 1:55 – 2:40 — Mobile: Participant sends a join request
**Sevde Pekköse and Buğra Keser**

**Action:**
- On the protected event detail page
- Tap **Request to Join**
- Submit the request
- Show the pending/requested state

**What to say:**
“Because this event is protected, the participant cannot join immediately. Instead, the mobile app creates a host-reviewed join request.”

---

### 2:40 – 3:35 — Web: Host approves the join request
**Oğuz Özer and Mehmet Kaan Ünsel**

**Action:**
- Switch to a preloaded host tab already authenticated on web
- Open the event management / pending requests section
- Show Mert’s pending request
- Approve the request

**What to say:**
“This shows the host-side moderation flow. The join request is reviewed on the web interface, and approval updates the participant state through the shared live backend.”

**Highlight:**
- pending count decreases
- approved participant count increases

---

### 3:35 – 4:25 — Mobile: Participant receives and opens the notification
**Sevde Pekköse and Buğra Keser**

**Action:**
- Return to mobile
- Open the **Notifications** screen from the header
- Show the approval notification
- Tap the notification
- Land on the related event detail page
- Show that the participant is now approved

**What to say:**
“This is one of the clearest final-milestone upgrades. Instead of relying only on page-based tracking, the participant now receives an in-app notification and can route directly to the relevant event.”

**Highlight:**
- unread notification is visible
- notification deep-links into the event
- participant state is approved

---

### 4:25 – 5:15 — Web: Admin verifies ticket state in backoffice
**Oğuz Özer and Mehmet Kaan Ünsel**

**Action:**
- Switch to a preloaded **Admin / Backoffice** tab
- Open **Tickets**
- Filter by participant or event if needed
- Show the participant’s ticket row and current status

**What to say:**
“This demonstrates that the final system is not only user-facing. It also includes operational visibility through the admin backoffice, where ticket states can be inspected across events and users.”

**Highlight:**
- admin panel is visible
- ticket row exists for the approved participant
- ticket lifecycle state is visible

---

### 5:15 – 6:05 — Mobile: Show private-event invitation flow
**Sevde Pekköse and Buğra Keser**

**Action:**
- Open the **Invitations** screen on mobile
- Show a pending invitation to a private event
- Accept the invitation

**What to say:**
“This is another feature that moves the project beyond the MVP. Private events do not rely on public discovery; they are handled through invitation-based participation flows.”

**Highlight:**
- invitation is pending before acceptance
- acceptance is performed on mobile
- private-event participation is handled separately from protected/public discovery

---

### 6:05 – 6:45 — Mobile: Show the participant’s personal event area
**Sevde Pekköse and Buğra Keser**

**Action:**
- Open the participant’s relevant personal page such as **My Events**, **History**, or participation-related section
- Briefly show the participant’s updated state after the protected approval and private invitation acceptance

**What to say:**
“This confirms that the user’s personal area stays consistent with the live actions we performed across discovery, approval, and invitation flows.”

---

### 6:45 – 8:00 — Closing
**Cansu Er**

**What to say:**
“In this final milestone demo, we showed how Social Event Mapper has grown from a basic MVP into a more complete event platform. The final system now supports richer discovery, approval-driven participation, in-app communication, ticket visibility, private invitations, and admin-side operational support across mobile and web.”

## Demo-data Strategy

### User Roles
We will use pre-created realistic demo accounts:

- **Host account:** Zeynep Kaya
- **Participant account:** Mert Demir
- **Admin account:** Elif Yılmaz

### Pre-populated State
The live deployment should already contain:

- one **protected active event** owned by Zeynep
- one **pending private-event invitation** for Mert
- one saved **favorite location** for Mert
- several nearby and non-nearby events for map/radius contrast
- realistic event images, categories, times, and Istanbul-based addresses
- complete profile fields for demo users to avoid validation blockers
- an admin account with access to the backoffice pages

### Data Needed for the Main Story
- the protected event must be discoverable from the selected favorite location
- the participant must **not** already be approved for the protected event
- the private invitation must already exist and remain pending before the demo
- the host and admin web tabs must already be open and authenticated
- the mobile notification inbox should be working so the approval event can be shown live

### Realism Rules
- Use realistic event names, not placeholder data
- Use Istanbul-based locations and believable categories
- Avoid empty states unless deliberately shown
- Keep the dataset clean enough that the audience can immediately understand the story

## Role Assignment (8 people)

### Active Speaking Roles

| # | Role | Responsibility | Person |
|---|------|---------------|--------|
| 1 | Moderator / Opener | Opens the demo, introduces the story, handles transitions | Cansu Er |
| 2 | Web Driver | Performs host-side and admin-side actions on web: request approval and backoffice verification | Oğuz Özer |
| 3 | Web-side Narrator / Business Logic Explainer | Explains approval logic, ticket visibility, and admin significance during web actions | Mehmet Kaan Ünsel |
| 4 | Mobile Driver | Performs map discovery, favorite-location selection, join request, notification, and invitation actions | Sevde Pekköse |
| 5 | Mobile-side Narrator | Explains discovery, event-detail behavior, notifications, and participant-side flows | Buğra Keser |

### Support Roles

| # | Role | Responsibility | Person |
|---|------|---------------|--------|
| 6 | Timekeeper | Gives silent cues and tracks pacing | Utku Yiğit Demir |
| 7 | Backup Support / Technical Fallback | Handles backup tabs, login fallback, hotspot/device issues, and live recovery if a step fails | Mehmet Akif Yıldırım |
| 8 | Observer / Note Taker | Watches instructor reactions and takes notes for post-demo follow-up | Emine Türk |


## Backup Plan

| If this fails... | Do this instead |
|---|---|
| Map view is slow or unstable | Switch to list view while keeping the same favorite-location and radius story |
| Location search is slow | Use the already saved favorite location without live typing |
| Join request does not appear immediately on web | Refresh the preloaded host tab |
| Notification does not appear immediately | Refresh the mobile inbox once, then open the event detail page directly if needed |
| Ticket filter is slow in backoffice | Use a prefiltered admin tab already focused on the target event/user |
| Private invitation acceptance fails | Show the invitation card and explain the flow without executing the final acceptance |
| Main protected-event flow fails | Use a backup participant account that is already approved and continue from notification/ticket verification |
| Time runs short | Skip the private invitation section and go directly to closing after backoffice verification |
