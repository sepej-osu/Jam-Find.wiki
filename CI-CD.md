## Pipeline Overview
Currently, Jam Find utilizes a **Manual Pipeline** approach for the MVP. The team prioritizes manual validation and local test execution to maintain development speed while ensuring core features (Profiles, Posts) work as expected.

### How the "Pipeline" Works
Until a fully automated CI system (like GitHub Actions) is implemented, the "Pipeline" refers to the mandatory set of commands every developer **must** run locally before merging a Pull Request.

## Stages of the Pipeline

| Stage | Responsibility | Tool | Environment |
| :--- | :--- | :--- | :--- |
| **Linting** | Enforce code style & catch syntax errors | ESLint / Pydantic | Local |
| **Testing** | Verify API logic & data integrity | Pytest | Local (Test DB) |
| **Build** | Compile frontend assets for production | Vite | Local / Prod |
| **Deploy** | Host the application | Firebase / GCP | Production |

## Frontend Standards
The frontend pipeline ensures the React application is error-free and optimizes assets for the browser.

* **Lint Check:** `cd frontend && npm run lint`
* **Production Build Check:** `cd frontend && npm run build`
* **Success Criteria:** Zero ESLint errors and successful `/dist` folder generation.

## Backend Standards
The backend pipeline focuses on data validation and API security via FastAPI and Pydantic.

* **Unit Tests:** `cd backend && pytest`
* **Health Check:** Verify `GET http://localhost:8000/health`
* **Mocking:** Set `DEV_MODE=True` in your `.env` to bypass Firebase Auth during local integration tests.

## Reproducing Issues Locally
If a feature works on your machine but fails for another developer, follow these steps:

1.  **Check Environment Variables:** Ensure `.env` files match the `.env.example` templates in both `frontend/` and `backend/`.
2.  **Check Logs:** * Frontend: `frontend.log`
    * Backend: Console output from `uvicorn`
3.  **Dependency Alignment:** Run `npm install` (frontend) or `pip install -r requirements.txt` (backend) to sync packages.

## Best Practices
* **The "Clean Build" Rule:** Never merge a PR if `npm run build` fails locally.
* **Test Before Push:** Run Python tests in `backend/tests/` whenever modifying models or routers.
* **Sync Often:** Always `git pull` before starting a session to test against the latest shared logic.