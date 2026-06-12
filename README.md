# Technical Assessment Submission

Bug Report Document:
https://docs.google.com/document/d/1ZN-vWRppyNoMCXiZQ84-w9Il_q8sJm5xhaIhy3lQBzI/edit?usp=sharing

# IMDb Clone - Full Stack Technical Assessment

## Project Overview

This project is an IMDb-style movie management application built using React, Node.js, Express, SQLite, and Knex.js. The application allows users to manage movies, actors, and producers through a simple and user-friendly interface.

The application includes authentication, CRUD operations, search functionality, image uploads, and database management features.

---

## Development Notes

While setting up and testing the application, I encountered several issues that affected both the initial setup process and some application features. I reviewed the codebase, reproduced the issues locally, and applied the necessary fixes to ensure the application could run and function correctly.

The main issues identified during testing included:

- Missing dependencies that prevented the backend from starting successfully.
- Seed execution configuration issues that affected database initialization.
- Environment variable configuration problems impacting frontend-backend communication.
- Authentication token generation issues related to JWT configuration.
- API routing and integration issues that resulted in failed authentication requests.
- Minor data handling and validation inconsistencies discovered during CRUD testing.
- Movie and producer module issues identified while testing create, update, search, and image upload functionality.

After resolving these issues, I performed end-to-end testing to verify that the core application workflows were functioning correctly.

The following functionality was tested and verified:

- User Registration
- User Login
- Actor Management (Create, Read, Update, Delete)
- Producer Management (Create, Read, Update, Delete)
- Movie Management (Create, Read, Update, Delete)
- Search and Filtering
- Image Upload Functionality
- Database Migrations and Seed Data
- Frontend and Backend API Integration

The application was tested locally using the provided migration and seed files to ensure a consistent and reproducible development environment.

---

## Tech Stack

### Frontend

- React
- Vite
- Axios
- React Router

### Backend

- Node.js
- Express.js
- SQLite
- Knex.js
- JWT Authentication

---

## Project Structure

tech-assessment/

├── client/

├── src/

├── database/

│ ├── migrations/

│ └── seeds/

├── uploads/

├── server.js

├── package.json

└── README.md

---

## Environment Configuration

### Backend (.env)

```env
JWT_SECRET=imdb_clone_secret
PORT=3000
```

### Frontend (client/.env)

```env
VITE_APP_API_URL=http://localhost:3000/api/
```

---

## Installation

### Clone Repository

```bash
git clone <repository-url>
cd tech-assessment
```

### Install Backend Dependencies

```bash
npm install
```

### Install Frontend Dependencies

```bash
cd client
npm install
cd ..
```

---

## Database Setup

Run migrations:

```bash
npx knex migrate:latest
```

Seed the database:

```bash
npx knex seed:run
```

---

## Running the Application

Start frontend and backend together:

```bash
npm run dev
```

Frontend:

```text
http://localhost:5173
```

Backend:

```text
http://localhost:3000
```

---

## Features

### Authentication

- User Registration
- User Login
- JWT-based Authentication

### Actors

- Create Actor
- View Actors
- Update Actor
- Delete Actor
- Search Actor

### Producers

- Create Producer
- View Producers
- Update Producer
- Delete Producer
- Search Producer

### Movies

- Create Movie
- View Movies
- Update Movie
- Delete Movie
- Search Movies
- Upload Movie Poster

---

## Assumptions

- SQLite is used as the local development database.
- Seed data is provided through the existing seed files.
- Environment variables are configured before running the application.
- The project is intended to run in a local development environment.

---

## Final Notes

The project was successfully set up, debugged, and tested locally. All major modules and user workflows were reviewed to ensure the application functions as expected. The application was verified by testing authentication, CRUD operations, search functionality, image uploads, and database integration.
