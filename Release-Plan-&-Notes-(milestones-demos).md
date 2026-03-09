# Release Plan & Notes (milestones/demos)

Owner: TBD | Last updated: 2026-03-09 | Status: Active

## Overview

Jam Find is being developed in structured sprints. Each sprint builds toward our Final Alpha (MVP) release. The main focus of this term is delivering a stable and fully functional core application. The UI may still be improving, but the backend and main features must be stable and reliable.


## Release Timeline

---

### Sprint 1 - Core Accounts & Profile System

**Focus:**
Set up the foundation of the application.

**Goals:**
- Environment setup
- Authentication and security
- Profile management system

**Implemented:**
- Firebase Authentication configured
- User registration API
- User login system
- Profile CRUD API (bio, instruments, genres, experience, location)
- Frontend registration and login pages
- Location API endpoints
- Basic profile editing UI

**How to Test:**
1. Register a new user
2. Log in
3. Edit profile information
4. Save and reload profile

**Known Issues (Resolved or Improved Later):**
- Some frontend/backend integration issues
- Tasks were initially too large and needed to be broken down


---

### Sprint 2 - Location & Community Posts

**Focus:**
Improve usability and allow musicians to discover posts near them.

**Goals:**
- Finish Location API
- Connect location UI to backend
- Start Community Posts API
- Add basic location-based filtering

**Implemented:**
- Location saving and editing
- React component for location feature
- Profile view UI connected to backend
- Posts API
- Basic location filtering (users see posts near them)
- Improved frontend layout and navigation

**How to Test:**
1. Log in
2. Set your location
3. Create a post
4. View posts filtered by location in feed

**Known Issues:**
- Advanced filtering delayed
- Messaging postponed to Sprint 3
- Team size reduced, so scope kept smaller


---

### Sprint 3 - Final Integration & MVP Launch

**Focus:**
Complete integration of all major features, finalize UI, and launch the MVP for grading.

**Goals:**
- Complete Location API and frontend location searching (moved from Sprint 2 due to setbacks)
- Connect all components with a navigation bar
- Implement advanced searching and display posts nearby
- Introduce basic messaging feature
- Finalize layout and theme
- Build and publish the project at our purchased domain

**Implemented:**
- Navigation bar connecting all components
- Location API and frontend UI for showing posts nearby
- Advanced search features
- Basic messaging feature
- Finalized layout and theme
- Project built and published for grading at Jamfind.com

**How to Test the MVP:**
1. Go to [Jamfind.com](https://jamfind.com)
2. Log in with the user: `test@oregonstate.edu` / password: `Test123!`
3. To test user messaging, open a second instance in a private browser window and log in with `test2@oregonstate.edu` / password: `Test123!`
4. On one user's window, create a post with zipcode `97404`. On the other window, find that post in the discovery feed by refreshing.
5. Click the message button on the newly created post and send a message to each other.

**Known Issues:**
- Users are not notified of new messages unless they refresh the page.
- Dark mode is not fully implemented.