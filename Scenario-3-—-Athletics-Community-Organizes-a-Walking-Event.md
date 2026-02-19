# Scenario 3 — Athletics Community Organizes a Walking Event

## 👤 User Profile
* **Organization:** Boğaziçi University Athletics Club is a student-led athletics community organization.
* **Activities:** Regularly plans group activities (walking, running, and conditioning sessions) for members of different experience levels.
* **App Usage:** The club uses the Social Event Mapper app to:

   -Publish events with clear route and timing details.

---

## User Goals
- Create a walking event with a **route-based location** including **starting point** and **ending point** (and optional waypoints).
- Define a clear **time interval** (start time and **approximate finishing time** represented as end time).
- Set **visibility** Public.

---

## Pre-condition
- The club organization account is already registered and logged in via **phone verification**.
- The club has an organization profile including a **profile picture** and access to **participation history**.
- The system supports event categories (predefined) and **map-based route creation**.
- Notifications are enabled for users who have defined **favorite locations**.

---

## Main Flow (Steps)

- User (Boğaziçi University Athletism Club) opens the application.
- System displays the **Map View** with options for **List View**, search, and filters.
- User taps **Create Event**.
- System displays the event creation form and highlights mandatory fields.
- User enters basic event information:
  - Title: *"Weekend Community Walk — Moderate Pace"*
  - Category: *Outdoor/Sports* (predefined)
  - Host: *Boğaziçi University Athletism Club* (auto-filled from profile)
  - Cover image: uploads a club/event image
  - Description includes:
    - Pace: ~5–5.5 km/h (moderate)
    - **Age constraint:** 16+
    - **Fitness suitability:** beginner-to-intermediate (comfortable walking for ~2 hours)
    - **Suitable outfit & shoes:** walking/running shoes, weather-appropriate layers, water bottle
    - Safety: warm-up note, hydration reminder, do not join with acute injury
- User selects **Location Type = Route**.
- System opens the interactive route editor on the map.
- User sets:
  - **Starting place (Start Point):** meeting marker on the map (e.g., main gate/entrance area)
  - **Ending place (End Point):** finish marker on the map (e.g., viewpoint/exit area)
  - Optional waypoints to follow a safe path (parks, sidewalks)
- System previews the route on the map and stores it as the event location.
- User sets the time interval:
  - **Starting time:** Saturday 09:00
  - **Approx. finishing time:** Saturday 11:15 (entered as the event end time)
- System validates the time interval (start–end) and required fields.
- User adds **custom tags** for discoverability:
  - `16+`, `moderate-pace`, `walking-shoes`, `bring-water`, `beginner-friendly`
- User sets privacy and access:
  - Visibility: **Public**
- User taps **Publish**.

---

## Criteria

**1.1** Phone verification–based authentication shall be supported.  
**1.2** Users shall have profiles including a profile picture and participation history.  
**1.3** Users shall be able to view past events they joined or created.  

**2.1** Events shall include mandatory fields: location (point or route), time interval, category, description, host, and image.  
**2.2** An event location shall support either a single point or a route.  
**2.3** Event time shall be defined as a start–end interval.  
**2.4** Events shall use predefined categories (concert, exhibition, workshop, party, etc.).  
**2.5** Users shall be able to add additional tags to events.  

**3.1** Events shall support three visibility tiers: Public, Private (invitation-only), and Protected.  

**6.2** Number of participants and saves shall be visible on event pages.  

**8.1** Past events shall be archived.  
**8.2** Archived events shall remain searchable.  
**8.3** Historical event data shall be retained for analytics and recommendation purposes.   

**10.1** Event updates, cancellations, and version history shall maintain consistency.  
**10.2** The system shall support simultaneous multi-user access.  
**10.3** The system shall remain operational with minimal downtime.  

**11.1** User authentication shall be securely implemented.  

---

## Mock-up



---

