Owner: Raul Preciado & Joseph Sepe | Last updated: 2026-05-28 | Status: Active

> CS 463 - Spring 2026 | Oregon State University

## Overview

This page documents the testing strategy for Jam Find, covering areas of concern, testing methods, tooling, and task assignments. Tests currently live in one of two locations in the repository:

- `backend/tests/` — backend unit tests (pytest)
- `playwright/tests/` — frontend end-to-end tests (Playwright)

---

## Areas of Concern

### User Authentication & Profile Management
- Validate all CRUD operations for user profiles, posts, reviews, and messages
- Ensure media uploads (profile pictures and audio) are handled without data loss or corruption
- Enforce that no user can access or modify another user's data

### Real-Time Messaging
- Test efficiency, synchronization, and reliability of the real-time messaging system
- Verify correct behavior of pagination and autoscroll
- Confirm that deleting conversations or accounts leaves no orphaned data in the database

### Discovery Feed & Posts
- Ensure discovery feed filters (instruments, genres, location) return accurate and consistent results
- Verify post media uploads are stable and correctly displayed across the application

### User Interface & Usability
- Validate that the UI is intuitive and accessible for a broad range of users across age groups and demographics
- Assess user reception of the chosen color theme through usability sessions

### Cross-Platform Compatibility
- Confirm responsiveness and functionality across mobile, tablet, and desktop screen sizes
- Verify consistent behavior across major web browsers

### Backend Data Integrity
- Validate data validation and field constraints for new fields on the `Post` and `Profile` models
- Prevent malformed data from entering Firestore

### Performance & Reliability
- Determine how the backend handles concurrent user load (targets: 50, 100, 500 simulated users)
- Identify any features with egregiously inefficient database read/write patterns under stress

---

## Testing Methods & Strategy

### Usability Testing (Manual — Black Box)
- Conduct usability testing sessions with diverse user groups (varied ages, genders, technical backgrounds)
- Perform a Heuristics Evaluation using [Jakob Nielsen's 10 Usability Heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/) to identify design friction and usability issues

### Automated Frontend Testing — Playwright (White Box / E2E)
- Automate critical user workflows: registration, creating posts, updating profile, sending messages, account deletion, etc.
- Tests run against actual infrastructure for repeatable, end-to-end regression coverage
- Playwright is configured to run across 3 different browsers

### Cross-Platform & Browser Testing (Black Box / Manual)
- Run Playwright tests across multiple browsers (configured in the Playwright project)
- Manually verify responsive layout on mobile, tablet, and desktop viewports

### Backend Unit Testing (White Box)
- Comprehensive unit tests for backend models and API routes using pytest
- Verify data validation, field integrity, and business logic (especially for newer Post and Profile fields)
- Backend tests are integrated into the CI/CD pipeline and run automatically on Pull Requests to catch regressions early

### Security Testing — OWASP ZAP
- Use [OWASP ZAP](https://www.zaproxy.org/) to scan for vulnerabilities in the API and HTTP request handling
- Prioritized before full production hosting to proactively identify security holes

### Performance & Stress Testing
- Use [Locust](https://locust.io/) or [Artillery](https://www.artillery.io/) to simulate concurrent user load against the backend
- Goal: identify inefficient routes before they become a scalability problem
- Note: simulated user count will be kept reasonable to avoid exceeding the Firebase Blaze free tier limits

---

## Task Assignments

| Team Member | Testing Responsibilities |
|---|---|
| **Raul Preciado** | Functional testing of UI for account/post/message/conversation deletion and message thread behavior; live usability testing sessions with friends and relatives; performance (stress) testing |
| **Joseph Sepe** | White box testing of database fields for post media; frontend UI testing for media uploads; backend and frontend testing for the user review system |

---

## Tools & Locations

| Tool | Purpose | Location |
|---|---|---|
| pytest | Backend unit tests | `backend/tests/` |
| Playwright | Frontend E2E tests | `playwright/tests/` |
| OWASP ZAP | Security scanning | Run against deployed API |
| Locust / Artillery | Performance / stress testing | TBD |
| Manual / Usability sessions | UX evaluation | Conducted with external participants |
