Add logging, metrics, tracing; what to check first when things break.

What kind of logs were used?

What kind of metrics were tracked?

Is there any tracking of error rates?

What kind of things do you trace? APIs? DB Queries?

Do you have any logging standards?

Do you have any kind of alerts?

Do you have any debugging standards?

---

## Observability Practices

### Frontend

- Monitor the console and network tabs when running and testing the frontend. Pay attention to HTTP requests, responses, and any failed network calls.
- Watch for error messages from Vite in the browser window. These messages often indicate build or hot-reload issues; resolving them quickly can prevent larger problems.
- Use browser developer tools to inspect component state, performance bottlenecks, and rendering issues.

### Backend
### Backend

- Error messages are logged in the `backend.log` file located in the root of the project folder. Review this file regularly for exceptions, warnings, and failed operations.
- Basic log files were used for backend operations. Consider expanding logging to include request/response cycles, authentication events, and database errors for better traceability.
- Implement log rotation and archival to prevent log files from growing too large and to maintain historical records.

### Metrics & Tracing
### Metrics & Tracing

- No metrics are currently tracked other than passing/failed tests. In the future, consider tracking response times, error rates, and resource usage to gain deeper insights into system health.
- Database queries are traced manually, and data input is confirmed through the Firebase console. Automating query tracing and integrating with monitoring tools can help identify performance issues and data anomalies faster.

### Logging Standards
### Logging Standards

- No formal logging standards are in place at the moment. Establishing standards for log levels (info, warning, error), log formatting, and log destinations will improve consistency and make debugging easier.

### Alerts
### Alerts

- No alerts have been set up currently. Setting up automated alerts for critical errors, failed deployments, or abnormal activity can help catch issues early and reduce downtime.

### Debugging Standards
### Debugging Standards

- Debugging includes reading error messages, searching online for possible causes, and consulting AI for potential issues.
- Use version control to track changes and roll back problematic updates.
- Document common issues and their resolutions to build a knowledge base for future debugging.

