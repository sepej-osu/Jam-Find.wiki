# Handoff, Reflection, and Future Work

Owner: TBD | Last updated: 2026-03-09 | Status: Active

---

### **Repository Structure**

> The repository is organized with the frontend code in the `frontend` folder and backend code in the `backend` folder. Each has its own `.env` variables for configuration. The `Dockerfile` and a `docker-compose` example are located in the root directory.

---

### **Environment Requirements**

> The software can run on any device with **Node.js** and **Python** installed, or on any device with **Docker**. Environment variables are included for `dev_mode`, file paths for Firebase credentials, and host/port settings to prevent CORS issues.

---

### **Handoff Tips**

1. Check and update environment variables for your setup.
2. Review Docker and docker-compose files for deployment.
3. Make sure Firebase credentials are correctly referenced in the locations file paths.

---

### **What Works Well?**

Core connectivity and search features are stable.
The MVP is functional for user discovery and profile management.

---

### **Current Limitations**

Messaging requires a page refresh to see new messages.
Advanced search features (e.g., searching by zipcode) and media uploading are not included in the MVP.

---

### **Lessons Learned**

*Always use the latest version of libraries to avoid refactoring and to benefit from new features and security improvements.*

---

### **If You Had Two More Weeks...**

We would have implemented:
- Instant messaging (real-time updates)
- Advanced search features such as searching by zipcode
- Media uploading for posts and profiles

---

### **Short Term and Long Term Improvements**

**Short term:**
- Add a dark/light mode toggle with auto-detect for device settings
- Zipcode searching for posts in different locations

**Long term:**
- Expand media upload capabilities
- Improve real-time features
- Enhance search and filtering options
- Reporting system/dashboard for posts and profiles

---

### **Final Notes**

> Please review the documentation and environment setup before deploying or extending features.