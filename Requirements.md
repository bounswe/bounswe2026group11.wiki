# ✅ Functional Requirements

## 👤 User Management & Profiles

* [ ] **User Registration & Login:** Phone verification–based authentication shall be supported.
* [ ] **User Profiles:** Users shall have profiles including a profile picture and participation history.
* [ ] **Participation History:** Users shall be able to view past events they joined or created.

---

## 📅 Event Creation & Structure

* [ ] **Event Creation:** Events shall include mandatory fields: location (point or route), time interval, category, description, host, and image.
* [ ] **Location Model:** An event location shall support either a single point or a route (e.g., cycling event).
* [ ] **Time Model:** Event time shall be defined as a start–end interval.
* [ ] **Categorization:** Events shall use predefined categories (concert, exhibition, workshop, party, etc.).
* [ ] **Custom Tags:** Users shall be able to add additional tags to events.

---

## 🔒 Privacy & Access Control

* [ ] **Privacy Levels:** Events shall support three visibility tiers: Public, Private (invitation-only), and Protected.
* [ ] **Join Request Logic:** Organizers shall optionally enable a pending request approval mechanism.
* [ ] **Access Control:** Private and protected events shall be accessible only to authorized users.

---

## 🔄 Event Lifecycle Management

* [ ] **Event Updates:** Organizers shall be able to update event details.
* [ ] **Versioning:** Previous versions of updated events shall be preserved and viewable.
* [ ] **Cancellation Handling:** Cancelled events shall remain in the system with a visible “Cancelled” status.
* [ ] **Re-approval on Major Changes:** Significant updates shall require renewed participant approval.

---

## 🗺️ Discovery & Search

* [ ] **List & Map View:** Events shall be discoverable via both list view and interactive map view.
* [ ] **Geospatial Filtering:** Users shall filter events by distance and location.
* [ ] **Time Filtering:** Users shall filter events by time window.
* [ ] **Category Filtering:** Users shall filter events by category and tags.
* [ ] **Search Functionality:** Keyword-based search across event attributes shall be supported.
* [ ] **Favorite Locations:** Users shall define preferred locations for personalized discovery.
* [ ] **Custom Priority Logic:** The map shall support a priority-based ordering mechanism.

---

## ⭐ Interaction & Engagement

* [ ] **Favorites:** Users shall save events to favorites.
* [ ] **Visibility Metrics:** Number of participants and saves shall be visible on event pages.
* [ ] **Feedback System:** Users shall provide feedback for events.
* [ ] **Organizer Rating:** Organizers shall have a reliability metric (e.g., cancellation rate).

---

## 🔔 Notifications

* [ ] **Real-Time Updates:** Users shall receive notifications for new events in favorite locations.
* [ ] **Event Changes:** Notifications shall be sent for updates and cancellations.
* [ ] **Join Requests:** Users shall be notified about join request approvals or rejections.

---

## 📚 Archiving & History

* [ ] **Past Events Archive:** Past events shall be archived.
* [ ] **Searchable History:** Archived events shall remain searchable.
* [ ] **Historical Data Retention:** Historical event data shall be retained for analytics and recommendation purposes.

---

# ⚙️ Non-Functional Requirements

## 🚀 Performance

* [ ] **Query Performance:** Geospatial and time-based queries shall respond within acceptable latency under normal load.
* [ ] **Scalability:** The system shall scale with increasing users, events, and notification traffic.

---

## 🛡️ Reliability & Integrity

* [ ] **Data Integrity:** Event updates, cancellations, and version history shall maintain consistency.
* [ ] **Concurrent Access:** The system shall support simultaneous multi-user access.
* [ ] **High Availability:** The system shall remain operational with minimal downtime.

---

## 🔐 Security

* [ ] **Secure Authentication:** User authentication shall be securely implemented.
* [ ] **Access Isolation:** Private and protected events shall enforce strict access control.
