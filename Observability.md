# Observability

Owner: TBD | Last updated: 2026-03-09 | Status: Active

## Observability Practices

### Frontend

- Monitor the console and network tabs when running and testing the frontend. Pay attention to HTTP requests, responses, and any failed network calls.
- Watch for error messages from Vite in the browser window. These messages often indicate build or hot-reload issues; resolving them quickly can prevent larger problems.
- Use browser developer tools to inspect component state, performance bottlenecks, and rendering issues.

### Backend

- Error messages are logged in the `backend.log` file located in the root of the project folder. Review this file regularly for exceptions, warnings, and failed operations.
- Basic log files were used for backend operations.

### Metrics & Tracing

- No metrics are currently tracked other than passing/failed tests. In the future, we are considering tracking response times, error rates, and resource usage to gain deeper insights into system health.
- Database queries are traced manually, and data input is confirmed through the Firebase console. In the future, we will automate query tracing and integrating with monitoring tools that can help identify performance issues and data anomalies faster.

### Logging Standards

- No formal logging standards are in place at the moment. We plan to introduce standards for log levels (info, warning, error), log formatting, and log destinations to improve consistency and make debugging easier.

### Alerts

- No alerts have been set up currently. We deploy manually at the moment so we can see when they are failed. We plan to introduce alerts for failed deployments, or abnormal activity in the future to catch issues early and reduce downtime.

### Debugging Standards

- Debugging includes reading error messages, searching online for possible causes, and consulting AI for potential issues.
- Use version control to track changes and roll back problematic updates.
- Document common issues and their resolutions to build a knowledge base for future debugging.

