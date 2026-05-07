# Social Event Mapper — Final Milestone Demo Plan

## Demo Goal

Show the final milestone value of Social Event Mapper through a short, realistic cross-platform story:

- the application is live on a secure public deployment
- a participant can discover events with realistic data
- discovery is supported by search, filters, and saved locations
- participation flows differ based on privacy type
- a host can manage protected-event join requests on web
- the participant can immediately see the updated state on mobile
- users can save events and view favorites / history
- lifecycle consistency is visible through active, completed, and canceled events

## Live Demo Requirement

- **Target live URL:** `https://www.socialeventmapper.com`
- **Constraint:** the demo must run from the deployed HTTPS version, not localhost
- **Preparation rule:** all web tabs and mobile screens should be preloaded and authenticated before the presentation starts

## Personas

| Persona | Name | Role |
|---------|------|------|
| Persona 1 — Host | Zeynep Kaya | Manages events on web, owns one protected event, one public event, and pre-created completed/canceled events, reviews incoming join requests, tracks participant metrics |
| Persona 2 — Participant | Mert Demir | Uses the mobile app to discover events, search/filter by keyword and radius, request to join a protected event, join a public event directly, favorite an event, and check participation history |
| Persona 3 — Existing User (optional) | Elif Yılmaz | Has pre-populated favorites and history, and can be used as a backup account if one live transition fails |

## Platform Division

- **Web:** host event management, request approval, event metrics, lifecycle state pages
- **Mobile:** discovery, search/filter, favorite location usage, event detail, join/request, favorite, profile/history

## 8-Minute Demo Timeline

### 0:00 – 0:35 — Opening
**Cansu Er**

**What to say:**
“Hello, we are presenting the final milestone version of Social Event Mapper. In this demo, we will show a realistic cross-platform user journey using the live deployed system. Our focus is discovery, privacy-aware participation, host-side request management, and user engagement across both web and mobile.”

**Action:**
Open the landing page or opening slide with 4 keywords:

- **Discover**
- **Request / Join**
- **Approve**
- **Track**

---

### 0:35 – 1:20 — Web: Host overview of the live event portfolio
**Oğuz Özer and Mehmet Kaan Ünsel**

**Action:**
- Host account is already authenticated
- Open **My Events**
- Show:
  - one **Protected** active event
  - one **Public** active event
  - one **Completed** event
  - one **Canceled** event if visible
- Open the protected event detail page that will be used in the story

**What to say:**
“We begin on the host side with realistic pre-populated events. The main event in this story is protected, which means it is discoverable by users but participation requires host approval.”

**Highlight:**
- status = **Active**
- privacy = **Protected**
- pending request count = **0**
- approved participant count = **0**

---

### 1:20 – 2:45 — Mobile: Participant discovers the protected event and sends a join request
**Sevde Pekköse and Buğra Keser**

**Action:**
- Participant is already logged in on mobile
- Open the discovery page
- Select a saved favorite location or nearby center
- Apply one or two lightweight filters:
  - keyword search
  - radius / location
- Show that multiple realistic events exist
- Open the protected event
- Show event details
- Tap **Request to Join**
- Show pending/requested state

**What to say:**
“On the mobile side, the participant discovers events through browsing, search, and radius-based filtering. The participant can open a protected event, see its details, and submit a join request instead of joining immediately.”

**Highlight:**
- the event is visible in discovery
- direct join is not available
- the request becomes **Pending**

---

### 2:45 – 3:35 — Web: Host approves the join request
**Oğuz Özer and Mehmet Kaan Ünsel**

**Action:**
- Return to the host’s preloaded event management page
- Refresh if needed
- Open pending join requests
- Approve Mert’s request

**What to say:**
“This demonstrates the host-side management flow. Protected-event requests are handled directly from event management pages, and the host can review and approve participation requests in real time.”

**Highlight:**
- pending count decreases
- approved participant count increases

---

### 3:35 – 4:20 — Mobile: Participant sees approved state
**Sevde Pekköse and Buğra Keser**

**Action:**
- Return to the mobile app
- Refresh or reopen the same protected event detail page
- Show that the user is now approved / joined
- If ticket visibility is stable and available, briefly show the participant ticket state

**What to say:**
“This confirms live synchronization across platforms. The participant’s mobile view reflects the host’s approval without needing a separate local setup.”

**Highlight:**
- participant status is no longer pending
- approved/joined state is visible
- ticket visibility can be shown if reliable

---

### 4:20 – 5:00 — Mobile: Participant joins a public event directly
**Sevde Pekköse and Buğra Keser**

**Action:**
- Return to discovery
- Open the pre-populated public event
- Tap **Join Event**
- Show immediate success state

**What to say:**
“To contrast the protected flow, public events support immediate participation without host approval.”

---

### 5:00 – 5:50 — Mobile: Favorite an event and show profile/history
**Sevde Pekköse and Buğra Keser**

**Action:**
- Open an event detail page
- Tap **Save / Favorite**
- Go to profile or favorites/history-related pages
- Show:
  - profile info
  - favorite events
  - participation / event history

**What to say:**
“This part demonstrates user engagement features. Users can save events for later and review their participation history from their account pages.”

---

### 5:50 – 6:40 — Web: Show lifecycle consistency
**Oğuz Özer and Mehmet Kaan Ünsel**

**Action:**
- Open a pre-created completed event
- Show status = **Completed**
- Open or briefly show a canceled event
- Show status = **Canceled**
- If visible, show that these states are reflected consistently in event listings and management pages

**What to say:**
“This demonstrates lifecycle consistency. Event states are not just labels; they remain visible and consistent across the host-side management experience.”

---

### 6:40 – 8:00 — Closing
**Cansu Er**

**What to say:**
“In this final milestone demo, we showed a live cross-platform flow built on realistic data: discovery, protected participation with host approval, direct public joining, saved events, and lifecycle visibility. Together, these demonstrate the main value of Social Event Mapper as a practical social-event coordination platform.”

## Demo-data Strategy

### User Roles
We will use realistic pre-created demo accounts:

- **Host user:** Zeynep Kaya
- **Participant user:** Mert Demir
- **Optional backup user:** Elif Yılmaz

### Pre-populated State
The live system should already include:

- one **Protected** active event owned by Zeynep
- one **Public** active event owned by Zeynep
- one **Completed** event
- one **Canceled** event if possible
- at least one saved favorite location for Mert
- at least one favoritable event that is not already saved by Mert
- complete profile fields for demo users so participation flows do not fail unexpectedly
- realistic titles, categories, times, locations, and event images

### Edge Case / Backup Data
We will also prepare:

- one distant event outside the selected radius, so filtering visibly excludes it
- one backup participant account already approved for the protected event
- one backup mobile session already positioned on a valid event detail page
- one preloaded browser tab for each major web transition

### Data Quality Rules
- Use Istanbul-based locations
- Use believable event names and categories
- Avoid empty or placeholder-looking screens
- Ensure all visible metrics match the story being told

## Role Assignment (8 people)

### Active Speaking Roles

| # | Role | Responsibility | Person |
|---|------|---------------|--------|
| 1 | Moderator / Opener | Opens the demo, introduces the story, handles transitions | Cansu Er |
| 2 | Web Driver | Performs host-side actions on web: event portfolio view, request approval, lifecycle page display | Oğuz Özer |
| 3 | Web-side Narrator / Business Logic Explainer | Explains protected/public logic, request management, lifecycle behavior during web actions | Mehmet Kaan Ünsel |
| 4 | Mobile Driver | Performs discovery, filter, request, join, favorite, profile/history actions | Sevde Pekköse |
| 5 | Mobile-side Narrator | Explains discovery, filter, event details, and participant-side flows | Buğra Keser |

### Support Roles

| # | Role | Responsibility | Person |
|---|------|---------------|--------|
| 6 | Timekeeper | Gives silent cues, tracks presentation pacing | Utku Yiğit Demir |
| 7 | Backup Support / Technical Fallback | Handles backup tabs, login fallback, hotspot/device issues, and recovery if a live step fails | Mehmet Akif Yıldırım |
| 8 | Observer / Note Taker | Watches instructor reactions, takes notes | Emine Türk |


## Backup Plan

| If this fails... | Do this instead |
|---|---|
| HTTPS deployment is slow or temporarily unstable | Use already-open authenticated tabs and reconnect through backup hotspot |
| Protected event request does not appear immediately on web | Refresh the preloaded host tab |
| Approval update does not reflect immediately on mobile | Reopen the event detail page or switch to backup approved participant account |
| Ticket section is unstable | Stop at approved participation state and continue the story without ticket detail |
| Mobile filtering is slow | Use the preselected saved location and a preloaded filtered result screen |
| Time runs short | Skip the lifecycle section and go directly to closing summary |

## Rehearsal Focus

Before the final presentation, the team should rehearse the following transitions carefully:

- web to mobile switch after the host overview
- mobile to web switch for approval
- web back to mobile for approved-state confirmation
- timing of the closing summary

The demo should feel like one connected story, not separate feature fragments.
