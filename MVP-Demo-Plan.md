  # Social Event Mapper — MVP Demo Plan                                                                                                        
                                                            
  ## Demo Goal

  Show the core value of the MVP in a short, coherent story covering event creation, discovery, participation, and management across both web
  and mobile platforms.

  The demo should feel like **one connected product story**, not separate feature clips.

  ## Personas

  | Persona | Name | Role |
  |---------|------|------|
  | Persona 1 — Host | Zeynep Kaya | Creates/manages events, owns one protected and one public event, reviews join requests |
  | Persona 2 — Participant | Mert Demir | Registers, browses/searches events, joins public event, requests to join protected event, favorites
  events |
  | Persona 3 — Existing User (optional) | Elif Yilmaz | Pre-populated attendance history and favorites for quick profile/history demo |

  ## Platform Division

  - **Web:** Login, event creation, host management, request approval/rejection, lifecycle states
  - **Mobile:** Discovery, search/filter, event detail, join/request, favorite, profile/history

  ## 8-Minute Demo Timeline

  ### 0:00 – 0:35 — Opening
  **Speaker 1: Moderator**

  Introduces the demo and the story arc. Shows opening slide with 4 keywords: **Create, Discover, Join/Request, Manage**.

  ### 0:35 – 2:05 — Web: Host creates a protected event
  **Speaker 2: Web Driver | Speaker 3: Narrator**

  - Host is already authenticated
  - Open Create Event, fill key fields (title, category, location, time, privacy = protected, capacity, tags)
  - Submit → event appears in My Events
  - Highlight: status = Active, pending request count = 0, approved participant count = 0

  ### 2:05 – 3:35 — Mobile: User discovers the event and sends join request
  **Speaker 4: Mobile Driver | Speaker 5: Mobile Narrator**

  - Participant already logged in on mobile
  - Show discovery list, search by keyword, filters (category, location/radius)
  - Open the protected event → show event details
  - Tap **Request to Join** → show pending/requested state

  ### 3:35 – 4:35 — Web: Host approves request
  **Speaker 2: Web Driver | Speaker 3: Narrator**

  - Switch to preloaded host management page
  - Open pending requests, approve the participant
  - Highlight: pending count decreases, approved participant count increases

  ### 4:35 – 5:25 — Mobile: User joins a public event directly
  **Speaker 4: Mobile Driver | Speaker 5: Mobile Narrator**

  - Return to discovery, open a pre-populated public event
  - Tap **Join Event** → immediate success state
  - Contrasts the protected flow with direct participation

  ### 5:25 – 6:35 — Mobile: Favorite event and show profile/history
  **Speaker 4**

  - Open an event detail page → tap **Save / Favorite**
  - Go to profile page → show profile info, favorites list, attended events / participation history

  ### 6:35 – 8:00 — Web: Show canceled and completed event states
  **Speaker 2**

  - Open a pre-created canceled event → show status = Canceled
  - Open a pre-populated event with past end time → show status = Completed
  - Briefly show lifecycle statuses reflected in host event management pages

  ## Role Assignment (8 people)

  ### Active Speaking Roles
  | # | Role | Responsibility |
  |---|------|---------------|
  | 1 | Moderator / Opener | Opens demo, introduces story, handles transitions |
  | 2 | Web Driver | Performs host-side actions on web (event creation, request approval, lifecycle) |
  | 3 | Web-side Narrator | Explains protected/public logic, request management, lifecycle behavior |
  | 4 | Mobile Driver | Performs discovery, request, join, favorite, profile/history actions |
  | 5 | Mobile Narrator | Explains discovery, search/filter, event details, user-side flows |

  ### Support Roles
  | # | Role | Responsibility |
  |---|------|---------------|
  | 6 | Timekeeper | Gives silent cues, tracks presentation pacing |
  | 7–8 | Observer / Note Taker (2 people) | Watches instructor reactions, takes notes |

  ## Practical Tips

  - **Pre-load tabs/screens:** host web dashboard, host my events page, mobile discovery page, mobile profile page, backup completed/canceled
  event pages
  - **Avoid risky live typing:** use autofilled credentials, prepared images, predictable event titles, short search keywords
  - **Keep one live creation only:** create only one event live, everything else pre-populated
  - **Use one clean storyline:** host creates → user discovers → user participates → host manages → user sees result

  ## Backup Plan

  | If this fails... | Do this instead |
  |---|---|
  | Event creation fails | Switch to pre-created protected event |
  | Join request fails | Show already pending request |
  | Approval update doesn't reflect | Refresh pre-loaded tab |
  | Mobile filtering is slow | Use pre-filtered result screen |
  | Time runs short | Skip cancellation live, only show canceled/completed states briefly |