 Test Plan & Coverage  

This document defines the complete testing strategy and coverage for the MVP.  
The primary goal is to ensure that the system delivers the **intended user experience**, not only technical correctness.

---

# 1. Testing Philosophy

Testing in this project is **user-centered**.

Instead of focusing only on isolated correctness, we validate:

- Can a user complete the main journey?
- Are flows understandable and reliable?
- Do privacy and participation rules behave correctly?

👉 Success = **working product experience**, not just passing tests.

---

# 2. Testing Strategy

We use multiple complementary testing approaches:

| Approach | Purpose |
|--------|--------|
| **Unit Testing** | Validate backend logic (auth, validation, rules) |
| **Integration Testing** | Validate DB consistency and API correctness |
| **API Testing (Swagger)** | Verify endpoints manually |
| **Mock Testing** | Enable frontend progress without backend |
| **Manual Testing** | Validate real user flows (frontend + mobile) |

---

# 3. Coverage Overview

### Backend (Correctness)
- Authentication (OTP, login, tokens)
- Event creation (validation + persistence)
- Authorization (JWT)
- Partial coverage for discovery & participation (planned)

### Frontend (Usability)
- Auth UI flows
- Event creation UI
- Partial discovery and participation UI

### Mobile (Real Usage)
- Auth flows
- Event creation
- Basic navigation
- Discovery & participation (planned)

---

# 4. Core User Scenarios (MVP)

The MVP MUST support these flows end-to-end:

### 4.1 Authentication
- Register with OTP  
- Login with username/password  
- Handle invalid credentials  

### 4.2 Event Creation
- Create event with required fields  
- Validate incorrect inputs  
- Cancel event  

### 4.3 Event Discovery
- Browse events (list view)  
- Search (title, tags, location)  
- Filter (location, radius, time, category)  

### 4.4 Participation
- Public → direct join  
- Protected → request + approval  
- Invitations handled via pages  

### 4.5 Event Interaction
- View event details  
- Save / favorite events  
- View favorites  

### 4.6 Mobile Usage
- Complete flows on device without crash  

---

# 5. Acceptance Criteria (User Perspective)

The MVP is acceptable only if:

### Authentication
- [ ] User can register with OTP  
- [ ] User can log in successfully  
- [ ] Invalid credentials are handled  

### Event Management
- [ ] Host can create event  
- [ ] Host can cancel event  
- [ ] Event validation works correctly  

### Discovery
- [ ] Users can browse events  
- [ ] Search and filters work  
- [ ] Private events are hidden  

### Participation
- [ ] Public join works  
- [ ] Protected request flow works  
- [ ] Hosts can manage requests  

### Engagement
- [ ] Users can save events  
- [ ] Favorites list works  

### Consistency
- [ ] Event lifecycle works (Active → Completed)  
- [ ] Access control rules are enforced  

### Mobile
- [ ] No crashes in core flows  
- [ ] Navigation is stable  

---

# 6. Platform-Specific Testing

## 6.1 Backend

**Focus:** correctness, data integrity, security  

- Unit tests → auth, validation, handlers  
- Integration tests → PostgreSQL consistency  
- API tests → Swagger  

**Status:**  
- Auth & event creation → In Progress  
- Discovery & participation → Planned  

---

## 6.2 Frontend

**Focus:** usability and interaction  

- UI validation  
- API integration  
- Manual testing  

**Key checks:**
- Clear form validation  
- Correct API feedback  
- Navigation clarity  

---

## 6.3 Mobile

**Focus:** real-world usability  

- Device testing (Expo)  
- End-to-end flows  
- Stability checks  

**Key checks:**
- No crashes  
- Smooth navigation  
- Usable forms  

---

# 7. MVP Evaluation Criteria

The MVP is accepted ONLY if:

- A new user can complete the full journey:
  → register → login → create/discover → participate  

- No critical bug blocks usage  

- System behaves consistently across:
  - backend
  - frontend
  - mobile  

- Privacy and participation rules are correct  

---

# 8. Conclusion

This test plan ensures that the MVP is validated as a **usable product**, not only a technically correct system.

The focus is on:
- real user journeys  
- correct system behavior  
- stable cross-platform experience  

👉 The MVP is considered successful only when users can **complete the intended experience without friction**.