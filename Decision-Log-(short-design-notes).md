## Jam Find: Decision Log (Short Design Notes)

### Small Entries ###
**Jan 9, 2026 | Scope & Infrastructure**
* **Decision:** Removed notifications/media from MVP; adopted Firebase and Docker.
* **Reason:** Focus on core connectivity and environment consistency.

**Feb 4, 2026 | User Filters**
* **Decision:** Added **Gender** field to profiles.
* **Reason:** Helps users find specific vocalists or band members.
* **Action:** Update profile schema and search UI.

**Feb 6, 2026 | Security & Access**
* **Decision:** **Hash** user media; **Lock** browsing behind profile completion.
* **Reason:** Prevents data scraping and ensures community participation.
* **Action:** Implement media hashing and profile-check redirects.

**Feb 12, 2026 | Testing**
* **Decision:** Selected **Playwright** for E2E UI testing.
* **Status:** Pending implementation.

**Feb 18, 2026 | UI/UX**
* **Decision:** Added **Interactive Map UI** with a radius slider.
* **Reason:** Visual location-based searching.
* **Action:** Build map component.

**Feb 19, 2026 | Geo-Data & Privacy**
* **Decision:** Switched to **GeoPoint**; Enforced **5-mile** privacy minimum.
* **Reason:** Type safety and protection of exact user addresses.
* **Action:** Refactor coordinates and apply privacy obfuscation.

### Design Strategy & Rationales

**How do we make decisions?**
* **Process:** Team discussions via meetings or asynchronous messages (Discord).
* **Criteria:** Reviewing requirements, project constraints, and prioritizing MVP scope.

**Why have we made the decisions we have made?**
* **Focus:** Preventing scope creep to ensure core "connect" features are polished.
* **Example:** Deferred notifications and media uploads to prioritize search functionality.

**Why this Tech Stack? (FastAPI & React)**
* **FastAPI:** High performance and rapid backend development.
* **React:** Flexibility and robust ecosystem for cross-platform interfaces.

**Why this Database? (Firebase)**
* **Speed/Simplicity:** Integrated Auth and managed services reduce backend overhead for the MVP.

**Why this Development Format? (Docker)**
* **Consistency:** Ensures environment parity across the team ("it works on my machine" prevention).

**Why this Testing Framework? (Manual & Playwright)**
* **Initial:** Manual testing for immediate validation of core flows.
* **Evolution:** Selected Playwright (Feb 12) for automated UI stability.