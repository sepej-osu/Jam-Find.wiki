### Jam Find: Decision Log (Short Design Notes)

**Feb 4, 2026 | User Filters**
* **Decision:** Added **Gender** field to profiles.
* **Reason:** Helps users find specific vocalists (male/female) or band members.
* **Action:** Update profile schema and search UI.

**Feb 6, 2026 | Security & Access**
* **Decision 1:** **Hash** all user media to prevent automated scraping.
* **Decision 2:** **Lock** browsing; users must have a completed profile to view posts.
* **Action:** Implement media hashing and "Profile Required" redirects.

**Feb 12, 2026 | Testing**
* **Decision:** Selected **Playwright** for E2E UI testing.
* **Status:** Pending implementation.

**Feb 18, 2026 | UI/UX**
* **Decision:** Added **Interactive Map UI** for posts with a radius slider.
* **Reason:** Allows users to visually adjust their search area.
* **Action:** Build the map component.

**Feb 19, 2026 | Geo-Data & Privacy**
* **Decision 1:** Switched from floats to **GeoPoint** for type safety and indexing.
* **Decision 2:** Enforced **5-mile** privacy minimum for user locations.
* **Reason:** Protects exact home addresses of musicians.
* **Action:** Refactor coordinates and obfuscate precise locations.