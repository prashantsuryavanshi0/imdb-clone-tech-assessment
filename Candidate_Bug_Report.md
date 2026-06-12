# Candidate Bug Report

**Candidate Name:** Prashant Aryan
**Date:** 13 June 2026
**Position:** Fullstack Intern

---

### Bug #1

- **Feature/Page Affected:** Backend Setup
- **Symptom (Plain English):** The backend application was unable to start because a required package was missing.
- **Fix Summary (Plain English):** Installed the missing dependency and verified that the backend server started successfully.
- **Code/Technical Details:** Installed the required npm package and restarted the application.

---

### Bug #2

- **Feature/Page Affected:** Database Initialization
- **Symptom (Plain English):** Sample data was not loading correctly after project setup.
- **Fix Summary (Plain English):** Executed the required database migration and seed commands to populate the application with sample data.
- **Code/Technical Details:** Ran database migrations and seed scripts.

---

### Bug #3

- **Feature/Page Affected:** User Registration / Authentication
- **Symptom (Plain English):** User registration failed and displayed the error "secretOrPrivateKey must have a value".
- **Fix Summary (Plain English):** Added the missing JWT secret configuration required for token generation.
- **Code/Technical Details:** Updated environment variables and configured JWT_SECRET for authentication.

---

### Bug #4

- **Feature/Page Affected:** Frontend and Backend API Communication
- **Symptom (Plain English):** Login and registration requests were failing because the frontend could not communicate correctly with the backend API.
- **Fix Summary (Plain English):** Updated the environment configuration and verified API endpoints were correctly configured.
- **Code/Technical Details:** Corrected API base URL configuration and validated request routing.

---

### Bug #5

- **Feature/Page Affected:** CRUD Operations Testing
- **Symptom (Plain English):** Several create, update, delete, search, and image-related workflows required verification during testing.
- **Fix Summary (Plain English):** Tested and validated all major workflows to ensure expected behavior across the application.
- **Code/Technical Details:** Verified Actors, Producers, Movies, Search, and Image Upload functionality.

---

## Final Verification

After applying the fixes, the following functionality was tested successfully:

- User Registration
- User Login
- Actor Management (Create, Read, Update, Delete)
- Producer Management (Create, Read, Update, Delete)
- Movie Management (Create, Read, Update, Delete)
- Search Functionality
- Image Upload Handling
- Database Migrations
- Seed Data Loading
- Frontend and Backend API Integration

The application was tested end-to-end and all major workflows were functioning correctly.
