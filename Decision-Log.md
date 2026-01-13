# Overview

This page records important decisions made during the JamFind project and explains why those decisions were made.

## How We Make Decisions

* Decisions are discussed as a team during meetings or async messages
* Requirements and project constraints are reviewed before deciding
* MVP scope and timeline are prioritized
* Final decisions are documented to avoid repeating discussions

## Decision 1 Reduce MVP Scope

* Date: 2026-01-09
* Decision: Remove notifications, moderation tools, and audio and video uploads from the MVP
* Reason: These features are not required for users to find and connect with musicians. Removing them helps the team focus on core functionality and avoid scope creep.

## Decision 2 Use Firebase for MVP

* Date: 2026-01-09
* Decision: Use Firebase as the database and authentication solution for the MVP
* Reason: Firebase provides built in authentication, a managed database, and faster setup for the MVP timeline. It reduces backend complexity and allows the team to focus on core features.

## Decision 3 Use Docker for Development

* Date: 2026-01-09
* Decision: Use Docker for local development
* Reason: Docker provides consistent environments for all team members.

## Decision 4 Choose Tech Stack

* Date: 2026-01-09
* Decision: Use FastAPI for the backend and React for the frontend
* Reason: FastAPI is fast and easy to develop with, and React is flexible and widely used for building user interfaces.

## Decision 5 Choose Testing Approach

* Date: 2026-01-09
* Decision: Use manual testing for the MVP
* Reason: Manual testing is faster to implement and sufficient for validating core user flows.
