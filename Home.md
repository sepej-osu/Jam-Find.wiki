Owner: Raul Preciado & Joseph Sepe | Last updated: 2026-05-28 | Status: Active

This wiki is the single source of truth for the Jam Find project.

---

- [Project Overview & Goals](Project-Overview-and-Goals) — The problem musicians face finding collaborators, who Jam Find helps, and the success checklist for core features (accounts, profiles, posts, search, messaging).
- [Team Standards for Development](Team-Standards-for-Development) — Working rules covering Discord communication, React/FastAPI coding standards, pytest testing, feature branch workflow, PR review policy, and our manual CI/CD pipeline.
- [Requirements & Scope](Requirements-&-Scope) — Jam Find's MVP features in condensed form: user accounts, profiles, location-based post discovery, direct messaging, and the architecture behind them.
- [System Design (with diagrams)](System-Design-(with-diagrams)) — How the React frontend, FastAPI backend, Firebase Auth, and Firestore database connect and how data flows through the system.
- [Developer Setup & Project Conventions](Developer-Setup-and-Project-Conventions) — How to clone the repo, run the app with Docker, configure environment variables, and navigate the frontend/backend folder structure.
- [Decision Log (short design notes)](Decision-Log-(short-design-notes)) — Dated entries covering key choices like MVP scope cuts, switching to GeoPoint, adopting Chakra UI theming, and selecting Playwright for E2E testing.
- [Release Plan & Notes (milestones/demos)](Release-Plan-&-Notes-(milestones-demos)) — Sprint-by-sprint breakdown: what was built, how to test it, and known issues from account setup through MVP launch at Jamfind.com.
- [Handoff, Reflection, and Future Work](Handoff,-Reflection,-and-Future-Work) — Current limitations (no real-time messaging, no dark mode), lessons learned, and future work like zipcode search and media uploads.
- [Data, Security, and Ethics](Data,-Security,-and-Ethics) — What Jam Find collects (profiles, location, messages), how Firebase Auth protects it, and what sensitive data we deliberately do not store.
- [API Docs](API-Docs) — OpenAPI spec for all Jam Find endpoints: profiles, posts, messaging, and Firebase Bearer token authentication.
- [Observability](Observability) — Where to find frontend and backend logs, how to trace Firestore queries, and what to check first when something breaks.
- [User Guide](Jam%20Find%20Archive%20-%20User%20Guide-Wiki-Version.pdf) — Step-by-step walkthrough of Jam Find for end users: registration, profile setup, creating posts, discovering musicians, and messaging.

