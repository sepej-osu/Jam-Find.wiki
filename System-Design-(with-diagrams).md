# System Design (with diagrams)

Owner: TBD | Last updated: 2026-03-09 | Status: Active

## System Design

- Backend: FastAPI - Handles API requests, core business logic, and coordination between the core services.
- Frontend: React with Vite, Chakra UI - Responsible for UI/UX and client-side state/context handling. Communicates with backend services and Firebase Auth    via SDKs and custom API calls.
- Database: Google Firestore DB - Stores application data such as user profiles, posts, and messages using NOSQL collections, documents, and fields
- Data Storage: Google Firebase Storage - Stores user uploaded media such as photos, videos, and audio files. Controlled using authentication, firebase rules, and backend logic.
- Authentication: Google Firebase Authentication - Facilitates safe user registration, login and token management for authenticating requests.

