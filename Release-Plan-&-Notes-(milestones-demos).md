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

---

### Sprint 4 - Media, Reviews, & Account Management
*(CS 463 - Spring 2026 | Sprint 1)*

**Team Roles:**
- Scrum Master: Raul Preciado
- Product Owner: Joseph Sepe
- Development Team: Preciado and Sepe

**Prior Sprint Retrospective:**
- *Went well:* All sprint goals from last term were met.
- *Did not go well:* Some technical debt was taken on to finish sprint goals.
- *Lessons learned:* Allow more wiggle room on tasks; avoid squeezing too much into one sprint. From a technical perspective, page load costs from Firestore reads can be high if a feature is not implemented efficiently.

**Focus:**
Extend the platform with rich media on posts, a user rating/review system, and full account/conversation lifecycle management. Also modernize messaging to be real-time and establish a Playwright frontend testing foundation.

**Sprint Goals:**
- Fix the bug causing duplicate posts when loading more posts (Sepe)
- Implement photo uploads for user profile pictures (Sepe)
- Implement audio uploads for posts (Sepe)
- Modernize the messaging feature to be real-time instead of refresh-based (Preciado)
- Set up Playwright and establish a proof-of-concept for frontend testing (Preciado)
- Write frontend Playwright tests after proof of concept is established (Sepe)

**Task Assignments:**
- *Raul Preciado:* Research more efficient messaging solutions; migrate existing refresh-based messaging to real-time; set up and write frontend Playwright tests as a proof of concept.
- *Joseph Sepe:* Fix duplicate posts bug; implement profile picture photo uploads; implement audio uploads for posts; write additional Playwright tests after proof of concept is established.

**Implemented:**

*Post Media Uploads (PRs #85, #90)*
- Users can attach a single photo and a single audio sample when creating a post
- Photo thumbnails are automatically generated and shown in the feed
- Full photo can be viewed by clicking the thumbnail on the post detail page
- Post deletion removes associated media from Firebase Storage

*User Ratings & Reviews (PR #87)*
- Users can leave a star rating (1–5) and optional text review on another user's profile
- Self-reviews and duplicate reviews are blocked
- Profile pages display average rating and review count, updated in real time
- Reviewers can delete their own reviews
- Comprehensive backend test suite added for the review system

*Account Deletion (PR #89)*
- Users can delete their account from the profile menu
- Confirmation dialog prevents accidental deletions
- Cascade on deletion: reviews left by the user are marked as "Deleted User"; reviews targeting the user are removed; all media files are deleted from Firebase Storage
- Backend tests and Playwright E2E test added for the full delete-account flow

*Conversation Deletion (PR #91)*
- Users can delete conversations via an action menu on each conversation card
- Confirmation dialog prevents accidental deletions
- Cascade on deletion: all associated message sub-collections are deleted
- Authorization enforced: only active participants can delete a conversation

**How to Test:**
1. Log in and create a post — attach a photo and an audio file
2. View the post in the feed and verify the thumbnail and audio player appear
3. Navigate to another user's profile and leave a star rating and review
4. Verify average rating and review count update on their profile
5. Open the messages view, delete a conversation, and confirm it is removed
6. Go to profile settings, delete the account, and confirm redirection to the login page

---

### Sprint 5 - Polish, Deletions, Media & Reviews
*(CS 463 - Spring 2026 | Sprint 2 | Planning meeting: 5/3/2026)*

**Team Roles:**
- Scrum Master: Joseph Sepe
- Product Owner: Raul Preciado
- Development Team: Preciado and Sepe

**Prior Sprint Retrospective:**
- *Went well:* Most sprint goals were met given how ambitious they were.
- *Did not go well:* Media uploads for posts were not finished, and frontend test coverage fell short of the target.
- *Lessons learned:* Setting ambitious goals is still worthwhile — even falling short leaves the project in a good position overall.

**Focus:**
Polish the messaging feature, fix known bugs, complete post media uploads, implement the user review system, and add delete functionality across accounts, posts, messages, and conversations.

**Sprint Goals:**
- Polish the messaging feature UI
- Fix all known bugs (profile picture on posts, name changes on messages)
- Update documentation
- Implement media uploads to posts
- Implement user review system
- Implement delete functionality for accounts, posts, messages, and conversations

**Task Assignments:**
- *Raul Preciado:*
  - Make the message thread box scrollable with autoscroll
  - Implement frontend for delete account
  - Implement frontend for delete posts
  - Implement delete message API route
  - Implement delete conversation API route
  - Implement frontend for delete message
  - Implement frontend for delete conversation
  - Update conversation snapshots when profile is updated
  - Update post name and profile picture when profile is updated
- *Joseph Sepe:*
  - Add media fields to post database to allow media uploads
  - Add frontend UI for uploading media to posts
  - Implement backend API for user reviews
  - Implement frontend for user reviews
  - Add posts created by a user to their own profile page

