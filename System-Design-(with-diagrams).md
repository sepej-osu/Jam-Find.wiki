Owner: TBD | Last updated: 2026-03-09 | Status: Active

## Big Picture

> System Architecture Diagram

![jam find system](https://github.com/user-attachments/assets/4dd9a890-4dd5-49d9-9a3f-17c137c979b5)

Jam Find has three main parts:

- **Frontend (React/Vite/Chakra UI)**: what users interact with (feed, profile, posts, messages).
- **Backend API (FastAPI)**: handles app logic, validation, auth checks, and database access.
- **Firebase Services**:
  - **Firebase Auth** for login + identity tokens
  - **Firestore** for app data (profiles, posts, conversations/messages)
  - **Storage** for media files (post photos, post audio samples, and profile media)

## How They Talk
- Frontend sends HTTP requests to FastAPI (`/api/v1/...`).
- Frontend includes Firebase ID token in `Authorization: Bearer <token>`.
- Backend verifies token with Firebase Admin before protected actions.
- Backend reads/writes to Firestore and returns JSON responses to frontend.

## Main Data Flow

1. User does stuff in the frontend (create post, open feed, send message).
2. Frontend service calls backend endpoint.
3. Backend validates request + user access.
4. Backend queries/updates Firestore.
5. Backend responds with normalized data.
6. Frontend updates its UI States

## Key Assumptions

- All routes require authenticated users except for registration and login pages.
- Ownership rules are enforced server-side for sensitive actions (like editing/deleting your own profile/post).
- Firestore is the source of truth for core app data.
- Location lookups are cache-first (resolve ZIP -> store/reuse location data).

## Important Resources (Design Doc Links)
- **Design Doc:** https://docs.google.com/document/d/1T3eddKEBdf7z_gapZrL8JypLxvf6mmUQ8l19qYOlgXY/edit?usp=sharing
- **Main repo README:** `README.md`
- **Backend setup/docs:** `backend/README.md`
