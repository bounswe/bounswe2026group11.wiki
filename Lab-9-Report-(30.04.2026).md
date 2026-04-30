# Lab 9 Report

## Requirements Review
### Current Status Assessment
Our project has successfully established its core foundation across the Backend, Web Frontend, and Mobile platforms. While the MVP focused on essential CRUD operations and basic event listing, we are now aggressively expanding the system to meet the comprehensive set of requirements defined for the final delivery.

*   **Core Systems:** Authentication, user profile management, and basic event creation (Public/Protected) are fully operational.
*   **Discovery:** Text-based search and distance filtering are active.
*   **Participation:** Basic join request and approval flows are functional on both web and mobile.
*   **Infrastructure:** The backend API is mature, supporting most business logic, while the mobile and web clients are synchronized for core event lifecycles.

### Requirements for Final Delivery
The final delivery will introduce a wide array of advanced features that transition the platform from a basic event tool to a comprehensive social event management ecosystem:

#### Advanced Discovery & Location
*   **Map Integration:** Full Map View integration on the Discovery pages (Mobile & Web) and mini-maps within Event Details with direct links to Google/Apple Maps for navigation.
*   **Smart Filtering:** Discovery results will automatically filter events based on the user's age and gender restrictions. Advanced filters (e.g., child-friendly events) will also be added.
*   **Location Enhancements:** Switching to a more robust location search provider, implementing Route Location support, and showing approximate locations for Protected events.

#### Security, Entry & Communication
*   **Digital Ticketing & QR:** A complete end-to-end ticketing flow, including ticket generation and a mobile QR scanning mechanism for secure event entry.
*   **Private & Invited Events:** Implementation of the `PRIVATE` privacy level, supported by a full Invitation system.
*   **Join Request Enhancements:** Ability to cancel join requests and support for attaching proof (Images/PDFs) to requests to satisfy specific event constraints.
*   **Reporting & Moderation:** A reporting system for events and a dedicated Admin Panel to manage reported content and platform safety.

#### Social & User Experience
*   **Event Discussions:** A two-phase discussion section (Pre-event Q&A and Post-event Comments) allowing reviews to be enriched with event photos.
*   **Enhanced Profiles:** Publicly viewable profiles featuring a "blog-like" section for equipment and photo galleries, plus achievement badges.
*   **Notifications:** Full implementation of In-app and Push notifications with user-controllable toggles for event updates and invitations.
*   **UI/UX Improvements:** Dark Mode support, multi-language support (EN/TR), in-app SMS verification, and event draft support so users can save progress during creation.

#### System Integrity & Backend
*   **Monitoring & Validation:** Integration with Sentry for real-time monitoring and implementation of missing constraint validations on the backend.
*   **Event Lifecycle:** Implementation of event versioning (info change history), event deletion rules, and a reconfirmation flow for participants.

### Plan for Uncompleted Requirements
To ensure the successful delivery of these extensive features, our team is following a prioritized roadmap:

1.  **Entry & Privacy (High Priority):** We are prioritizing the Ticketing/QR system and the Invitation logic for Private events as these are critical for the platform's unique value proposition.
2.  **Visual Discovery (Medium Priority):** Map integrations and advanced filtering are being developed in parallel to enhance the core search experience.
3.  **Social & Polish (Ongoing):** Discussion sections, profile enhancements, and Dark Mode are being integrated as we refine the frontend and mobile UI components.
4.  **Backend Hardening:** Final constraint validations and monitoring setups are being scheduled for the final integration phase to ensure system stability.

## Acceptance Testing Strategy
Structure                              
  Each acceptance test follows a structured format with a unique ID (TC_<MODULE>_<N>), title, priority, module name,    
  pre-conditions, ordered test steps with input data, expected result, actual result, post-condition, and a linked      
  requirement ID.                                                                                                       
                                            
  Strategy                     
  We use black-box, requirements-based acceptance testing. Tests are derived directly from functional requirements and
  executed manually on the shared dev server with synthetic test data. The goal is validation — confirming that the     
  system behaves correctly from the user's perspective.
                                                                                                                        
  Process                                
  1. Define acceptance criteria                                                                        
  2. Assign tests to team members by area of contribution
  3. Derive and document concrete test cases                                                                            
  4. Execute on the shared dev server       
  5. Record Pass/Fail with actual results   
  6. Accept or reject the feature for final delivery
                                                    
  Acceptance Criteria                                                                                                   
  A feature is accepted when:
  - A user can complete the primary flow without error                                                                  
  - Invalid inputs return the correct error response  
  - Performance targets are met (≤300ms for geospatial queries, ≤200ms for search)
  - Behaviour is consistent across web and mobile surfaces     
## Data Strategy


## Example Acceptance Tests

* [Acceptance Test - Cansu Er](https://github.com/bounswe/bounswe2026group11/wiki/Acceptance-Test-%E2%80%90-Cansu-Er)
* [Acceptance Test - Buğra Keser](https://github.com/bounswe/bounswe2026group11/wiki/Acceptance-Test-%E2%80%90-Bu%C4%9Fra-Keser)

## Individual Contributions

### Cansu Er
*
### Buğra Keser
* Wrote a concrete [acceptance test](https://github.com/bounswe/bounswe2026group11/wiki/Acceptance-Test-%E2%80%90-Bu%C4%9Fra-Keser).
### Oğuz Özer
*
### Sevde Pekköse
*
### Emine Türk
*
### Mehmet Kaan Ünsel
*
### Mehmet Akif Yıldırım
*
### Utku Yiğit Demir
*