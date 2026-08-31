# BAB08 — Event & Venue Management Platform

> A full-stack event and venue management platform developed during my internship, featuring a public client experience and a dedicated administration system for managing events, reservations, clients, attendance, availability, and multilingual content.

---

## Overview

**BAB08** is a modern event and venue management platform designed to simplify the management of events, reservations, clients, and venue availability.

The platform is split into two independently deployable applications:

* **Client Frontend** — public-facing website used by visitors and clients.
* **Admin Frontend** — private administration interface used to manage the platform.
* **Backend API** — centralized REST API handling authentication, reservations, events, clients, availability, and other business logic.

```text
                    ┌─────────────────────┐
                    │   Client Frontend   │
                    │    Public Website   │
                    └──────────┬──────────┘
                               │
                               │ HTTPS
                               ▼
                    ┌─────────────────────┐
                    │     Backend API     │
                    │ Authentication      │
                    │ Reservations        │
                    │ Events              │
                    │ Clients             │
                    │ Availability        │
                    └──────────┬──────────┘
                               │
                               ▼
                         PostgreSQL

                    ┌─────────────────────┐
                    │   Admin Frontend    │
                    │   Private Dashboard │
                    └──────────┬──────────┘
                               │
                               │ HTTPS
                               ▼
                         Backend API
```

---

## Key Features

### Client Platform

* Event discovery
* Event details
* Reservation submission
* Contact form
* Multilingual interface
* Responsive design
* Dynamic event content
* Venue and meeting-room presentation

### Administration Dashboard

* Event management
* Reservation management
* Client management
* Attendance management
* Calendar and availability management
* Reservation confirmation workflow
* Cancelled reservation handling
* Client contact messages
* Event filtering
* Category-based management
* Multilingual content management
* Responsive admin interface

### Availability Management

Administrators can manage daily availability directly from the dashboard calendar.

Each day can be configured as:

* **Full Day**
* **Morning**
* **Afternoon**

Cancelled reservation periods can also be reopened directly from the administration calendar.

The system preserves existing reservation records rather than creating duplicate data.

---

## Reservation Workflow

The platform follows an administrator-controlled reservation process:

```text
Client submits reservation
          ↓
       PENDING
          ↓
   Admin reviews request
          ↓
Contract + payment process
          ↓
   Admin confirms
          ↓
      CONFIRMED
          ↓
      ATTENDANCE
```

This keeps reservation approval under administrative control rather than automatically confirming client submissions.

---

## Multilingual Content

The application supports multilingual content and interface translation.

The system is designed to handle:

* English
* French
* Arabic

Dynamic content such as events, descriptions, locations, categories, and meeting-room information is integrated with the application's translation system rather than relying exclusively on manually duplicated UI text.

---

## Architecture

### Frontend

* React
* TypeScript
* Vite
* Tailwind CSS
* React Router
* i18n
* Responsive UI

### Admin Frontend

The administration interface is maintained as a separate frontend application.

This allows the public website and administration dashboard to be deployed independently:

```text
Public Website
    ↓
client-frontend/

Admin Dashboard
    ↓
admin-frontend/
```

The two applications communicate with the same backend API and therefore remain synchronized through a single source of truth.

### Backend

* Node.js
* TypeScript
* Express
* Prisma ORM
* PostgreSQL
* Zod validation
* Session-based authentication
* CSRF protection
* Role-based authorization

---

## Production Architecture

The intended production deployment separates the public and administrative interfaces:

```text
www.example.com
        │
        ▼
 Client Frontend
        │
        │
        ▼
 api.example.com
        ▲
        │
        │
 Admin Frontend
        ▲
        │
admin.example.com
```

The public frontend does not contain the administration application.

The admin API is independently protected by backend authentication and authorization.

Frontend applications only receive public configuration such as the API base URL. Sensitive backend credentials remain server-side.

---

## Project Structure

```text
BAB08/
│
├── client-frontend/
│   ├── src/
│   ├── public/
│   └── ...
│
├── admin-frontend/
│   ├── src/
│   ├── public/
│   └── ...
│
├── backend/
│   ├── src/
│   ├── prisma/
│   └── ...
│
├── README.md
└── DEPLOYMENT.md
```

---

## Security

Security considerations were incorporated into the application architecture, including:

* Session-based authentication
* Protected administrative routes
* Role-based authorization
* CSRF protection
* Backend-side validation
* Environment-based configuration
* Separation of frontend and backend secrets
* Production HTTPS configuration
* Restricted CORS origins

**No production credentials or private environment variables should be committed to this repository.**

---

## Development

### Client Frontend

```bash
cd client-frontend
npm install
npm run dev
```

### Admin Frontend

```bash
cd admin-frontend
npm install
npm run dev
```

### Backend

```bash
cd backend
npm install
npm run dev
```

Each frontend uses the backend API through its environment configuration.

Example:

```env
VITE_API_URL=http://localhost:4000/api
```

Never commit real production secrets.

---

## Environment Configuration

Production deployments require environment variables to be configured separately for each application.

### Client

```env
VITE_API_URL=https://your-api-domain.com/api
```

### Admin

```env
VITE_API_URL=https://your-api-domain.com/api
```

### Backend

```env
DATABASE_URL=your-production-database-url
FRONTEND_ORIGIN=https://your-public-domain.com,https://your-admin-domain.com
```

Additional backend secrets should remain server-side and should be configured through the hosting provider's environment-variable system.

---

## What I Worked On

This project was developed and improved as part of my internship experience, with a focus on full-stack web development and the evolution of the BAB08 platform.

My work included areas such as:

* Frontend development
* React and TypeScript implementation
* Admin dashboard development
* REST API integration
* Reservation management
* Event management
* Client management
* Attendance management
* Calendar availability management
* Multilingual interfaces
* Responsive UI implementation
* Authentication integration
* Backend/API integration
* Database interaction through Prisma
* Production architecture
* Separation of public and administrative applications
* Debugging and production-readiness improvements

The project provided practical experience working across both the frontend and backend layers of a real-world application.

---

## Engineering Highlights

Some of the main engineering challenges addressed in the project included:

### Separate Public and Administrative Applications

The administration interface was separated from the public frontend so that both applications can be deployed and updated independently while continuing to communicate with the same backend.

### Controlled Reservation Lifecycle

Reservation confirmation is controlled by administrators rather than being implicitly triggered by client submission.

### Calendar-Based Availability

Administrators can manage availability directly from the dashboard calendar without manually modifying database records.

### Dynamic Multilingual Content

The application integrates dynamic content with the existing internationalization system so multilingual content remains consistent across the platform.

### Production Configuration

The application was structured around environment-based configuration so development and production API/database endpoints can be changed without modifying application source code.

---

## Status

**Production-oriented full-stack application**

The repository contains the separated client frontend, admin frontend, and backend architecture used to prepare the application for independent deployment.

---

## Author

**Slim Selmani**

Computer Science Student — USTHB

Full-Stack Development · React · TypeScript · Node.js · PostgreSQL

---

## Note

This repository is intended as a **technical showcase** of the work and engineering experience involved in developing the BAB08 platform.

Production credentials, private configuration, and sensitive business data are intentionally excluded.
