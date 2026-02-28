# ✅ Functional Requirements

---

# 1. User Management & Profiles

## 1.1 User Registration & Login

* **1.1.1** The system shall allow users to register using phone number–based authentication.
* **1.1.2** The system shall send a verification code via SMS during registration.
* **1.1.3** Users shall be able to log in using phone number or email or username + password.
* **1.1.4** The system shall prevent login with invalid credentials and display an error message.

## 1.2 User Profiles

* **1.2.1** A user profile shall contain a profile photo, name, and bio.
* **1.2.2** Users shall be able to edit their profile information.
* **1.2.3** Users shall view their participation history, organized events, and ratings.

## 1.3 Participation History

* **1.3.1** The system shall record all events a user created or attended.
* **1.3.2** Users shall filter participation history by keyword, date, category, or location.

---

# 2. Event Creation & Structure

## 2.1 Event Creation

* **2.1.1** Users shall create events via a **“Create a New Event”** button.
* **2.1.2** The following fields shall be mandatory during event creation:

  * Location
  * Time interval (start & optional end time)
  * Category
  * Description
  * Event image
  * Host (auto-filled as the logged-in user)
* **2.1.3** The system shall validate that all mandatory fields are filled.
* **2.1.4** Users shall upload an image or choose from predefined icons.
* **2.1.5** Host shall create optional participation constraints like age-limit or required equipments.

## 2.2 Location Model

* **2.2.1** The location shall support a single point or a multi-point route.
* **2.2.2** The system shall validate map coordinates before saving.

## 2.3 Categorization

* **2.3.1** Users shall select a category from a predefined list.
* **2.3.2** The system shall allow category filtering.

## 2.4 Custom Tags

* **2.4.1** Users shall be able to add up to **N custom tags** (e.g., 5).

---

# 3. Privacy & Access Control

## 3.1 Privacy Levels

* **3.1.1** The system shall support three privacy types:

  * Public
  * Protected (join request + approval)
  * Private (invitation only)
* **3.1.2** Private events shall not appear in search or map views.
* **3.1.3** Only invited users shall be able to view private events.

## 3.2 Join Request Logic

* **3.2.1** Public events may allow open join requests.
* **3.2.2** Protected events shall require host approval.
* **3.2.3** Hosts shall accept or reject join requests.

## 3.3 Access Control

* **3.3.1** Only hosts shall be able to edit the events.
* **3.3.2** Unauthorized users shall see an “Access Denied” view.

## 3.4 Guest Invitations & Management
* **3.4.1** The system shall allow hosts to invite multiple users simultaneously by uploading a list of usernames for private events.

* **3.4.2** When inviting guests, the system should provide an auto-complete search function to find registered users by username.

* **3.4.3** Hosts shall be able to view a real-time guest list showing who has _Accepted_, _Declined_, or _Not Responded_.

---

# 4. Event Lifecycle Management

## 4.1 Event Updates

* **4.1.1** Hosts shall update events through an **“Edit Event”** button.
* **4.1.2** Participants shall be notified of updates.

## 4.2 Versioning

* **4.2.1** Each change shall create a new version.
* **4.2.2** Users shall view a changelog of all event updates.

## 4.3 Cancellation Handling

* **4.3.1** Hosts shall mark events as canceled.
* **4.3.2** Canceled events shall remain visible with a **“Canceled”** badge.

## 4.4 Re-approval on Major Changes

* **4.4.1** Changes to time, location, or privacy shall require participants to reconfirm attendance.

---

# 5. Discovery & Search

## 5.1 List & Map View

* **5.1.1** Public and protected events shall appear on the map.
* **5.1.2** Private events appear only for invited users.

## 5.2 Geospatial Filtering

* **5.2.1** Users shall filter events by chosen distance radius.

## 5.3 Time Filtering

* **5.3.1** Users shall filter events using time ranges.

## 5.4 Category Filtering

* **5.4.1** Category filters shall be available in list and map views.

## 5.5 Search Functionality

* **5.5.1** Search shall match across:

  * Description
  * Tags
  * Location name
  * Host name

## 5.6 Favorite Locations

* **5.6.1** Users shall store frequently used areas (e.g., “Home”, “Campus”).

## 5.7 Custom Priority Logic

* **5.7.1** The system shall sort events by relevance ranking.

---

# 6. Interaction & Engagement

## 6.1 Favorites

* **6.1.1** Users shall save events to favorites.
* **6.1.2** Favorite events shall appear in a separate list.

## 6.2 Visibility Metrics

* **6.2.1** Each event shall display:

  * Number of participants
  * Number of favorites

## 6.3 Feedback System

* **6.3.1** Users shall leave ratings after the event ends.
* **6.3.2** Feedback may include optional text and images.

## 6.4 Organizer Rating

* **6.4.1** Hosts shall have a rating score calculated from feedback.
* **6.4.2** Frequent cancellations shall negatively affect reliability metrics.

---

# 7. Notifications

## 7.1 Real-Time Updates

* **7.1.1** The system shall support notifications via Push (Mobile/Web) and Email.
* **7.1.2** Users should have the ability to toggle specific notification types.
* **7.1.3** The application shall include an in-app "Inbox" or "Activity Feed" where all past notifications are stored for at least 7 days.


## 7.2 Event Changes

* **7.2.1** Notifications shall be triggered for the following changes to events:

  * Time changes
  * Location changes
  * Event cancellations

## 7.3 Join Requests

* **7.3.1** Hosts shall receive notifications when users request to join their events.
* **7.3.2** Users shall receive notifications when their join requests are accepted or rejected.

## 7.4 Private Event Invitations

* **7.4.1** Invited users shall receive both email and in-app invitations.
* **7.4.2** Notifications shall include:
    * Event name
    * Host name
    * Event time
    * Options to accept or decline the invitation

---

# 8. Archiving & History

## 8.1 Past Events Archive

* **8.1.1** Events shall automatically move from "Active "to the “Past” status once they have ended.

## 8.2 Searchable History

* **8.2.1** Archived events shall be searchable by users.
* **8.2.2** To comply with privacy standards, the system shall provide an option for users to "Clear History," which anonymizes their participation data while retaining aggregate stats for platform analytics.

## 8.3 Historical Data Retention

* **8.3.1** Historical data shall be retained for analytics purposes.

---

# ⚙️ Non-Functional Requirements

# 9. Performance

## 9.1 Query Performance

* **9.1.1** Geospatial queries should ideally respond within 300ms under moderate load.
* **9.1.2** Search queries should ideally respond within 200ms under moderate load.

## 9.2 Scalability

* **9.2.1** The system shall be able to handle multiple concurrent users.
* **9.2.2** The notification service should support batch notifications efficiently.

---

# 10. Reliability & Integrity

## 10.1 Data Integrity

* **10.1.1** Event versioning shall maintain atomicity.
* **10.1.2** No data loss shall occur during updates.
* **10.1.3** The system shall maintain an audit trail for all critical data modifications.

## 10.2 Concurrent Access

* **10.2.1** The system shall prevent conflicting concurrent edits.

---

# 11. Security

## 11.1 Secure Authentication

* **11.1.1** Passwords shall be hashed using industry-standard procedures and algorithms (e.g., Argon2).
* **11.1.2** Verifications (e.g. SMS, E-Mail) shall be rate-limited.

## 11.2 Access Isolation

* **11.2.1** Private event and user data shall be restricted from unauthorized users.
* **11.2.2** Invitation lists shall be securely stored or encrypted.

## 11.3 Data Protection

* **11.3.1** Backups shall maintain the same security protections as primary data sources.

## 11.4 Application Security 

* **11.4.1** Security-relevant events (login attempts, access violations, deletion approvals) shall be logged for monitoring and auditing.

