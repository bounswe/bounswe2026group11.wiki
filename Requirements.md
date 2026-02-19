Aşağıda içerik aynen korunarak, her bir gereksinim numaralandırılmış ve referans verilebilir hale getirilmiştir.

---

# ✅ Functional Requirements

## 1. 👤 User Management & Profiles

**1.1** User Registration & Login
Phone verification–based authentication shall be supported.

**1.2** User Profiles
Users shall have profiles including a profile picture and participation history.

**1.3** Participation History
Users shall be able to view past events they joined or created.

---

## 2. 📅 Event Creation & Structure

**2.1** Event Creation
Events shall include mandatory fields: location (point or route), time interval, category, description, host, and image.

**2.2** Location Model
An event location shall support either a single point or a route (e.g., cycling event).

**2.3** Time Model
Event time shall be defined as a start–end interval.

**2.4** Categorization
Events shall use predefined categories (concert, exhibition, workshop, party, etc.).

**2.5** Custom Tags
Users shall be able to add additional tags to events.

---

## 3. 🔒 Privacy & Access Control

**3.1** Privacy Levels
Events shall support three visibility tiers: Public, Private (invitation-only), and Protected.

**3.2** Join Request Logic
Organizers shall optionally enable a pending request approval mechanism.

**3.3** Access Control
Private and protected events shall be accessible only to authorized users.

---

## 4. 🔄 Event Lifecycle Management

**4.1** Event Updates
Organizers shall be able to update event details.

**4.2** Versioning
Previous versions of updated events shall be preserved and viewable.

**4.3** Cancellation Handling
Cancelled events shall remain in the system with a visible “Cancelled” status.

**4.4** Re-approval on Major Changes
Significant updates shall require renewed participant approval.

---

## 5. 🗺️ Discovery & Search

**5.1** List & Map View
Events shall be discoverable via both list view and interactive map view.

**5.2** Geospatial Filtering
Users shall filter events by distance and location.

**5.3** Time Filtering
Users shall filter events by time window.

**5.4** Category Filtering
Users shall filter events by category and tags.

**5.5** Search Functionality
Keyword-based search across event attributes shall be supported.

**5.6** Favorite Locations
Users shall define preferred locations for personalized discovery.

**5.7** Custom Priority Logic
The map shall support a priority-based ordering mechanism.

---

## 6. ⭐ Interaction & Engagement

**6.1** Favorites
Users shall save events to favorites.

**6.2** Visibility Metrics
Number of participants and saves shall be visible on event pages.

**6.3** Feedback System
Users shall provide feedback for events.

**6.4** Organizer Rating
Organizers shall have a reliability metric (e.g., cancellation rate).

---

## 7. 🔔 Notifications

**7.1** Real-Time Updates
Users shall receive notifications for new events in favorite locations.

**7.2** Event Changes
Notifications shall be sent for updates and cancellations.

**7.3** Join Requests
Users shall be notified about join request approvals or rejections.

---

## 8. 📚 Archiving & History

**8.1** Past Events Archive
Past events shall be archived.

**8.2** Searchable History
Archived events shall remain searchable.

**8.3** Historical Data Retention
Historical event data shall be retained for analytics and recommendation purposes.

---

# ⚙️ Non-Functional Requirements

## 9. 🚀 Performance

**9.1** Query Performance
Geospatial and time-based queries shall respond within acceptable latency under normal load.

**9.2** Scalability
The system shall scale with increasing users, events, and notification traffic.

---

## 10. 🛡️ Reliability & Integrity

**10.1** Data Integrity
Event updates, cancellations, and version history shall maintain consistency.

**10.2** Concurrent Access
The system shall support simultaneous multi-user access.

**10.3** High Availability
The system shall remain operational with minimal downtime.

---

## 11. 🔐 Security

**11.1** Secure Authentication
User authentication shall be securely implemented.

**11.2** Access Isolation
Private and protected events shall enforce strict access control.
