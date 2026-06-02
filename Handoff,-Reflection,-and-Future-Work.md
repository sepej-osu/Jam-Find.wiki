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
The Final Archive is functional for user discovery, profile management, messaging, user reviews and media uploads/viewing.

---

### **Current Limitations**

Reporting posts and users is not yet implemented. This should be implemented before going live for user safety.

---

### **Lessons Learned**

*Always use the latest version of libraries to avoid refactoring and to benefit from new features and security improvements.*

---

### **If You Had Two More Weeks...**

We would have implemented:
- Admin Dashboard to control reported users and posts
- Advanced search features such as searching by zipcode
- YouTube and Spotify embeds in posts

---

### **Short Term and Long Term Improvements**

**Short term:**
- Add a dark/light mode toggle with auto-detect for device settings
- Zipcode searching for posts in different locations

**Long term:**
- Expand media upload capabilities to show progress
- Enhance search and filtering options to find specific users
- Reporting system/dashboard for posts and profiles

---

### **Final Notes**

> Please review the documentation and environment setup before deploying or extending features.