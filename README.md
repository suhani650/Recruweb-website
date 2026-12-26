<div align="center">

# Recruweb

### Recruitment • Staffing • HR Technology

**A recruitment and workforce operations platform by Recruweb Resources Pvt. Ltd.**

[![Repository](https://img.shields.io/badge/GitHub-Recruweb--website-181717?logo=github)](https://github.com/suhani650/Recruweb-website)
[![Frontend](https://img.shields.io/badge/Frontend-React%2019-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Build Tool](https://img.shields.io/badge/Build-Vite-646CFF?logo=vite&logoColor=white)](https://vite.dev/)
[![Backend](https://img.shields.io/badge/Backend-Node.js-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)

</div>

---

## About Recruweb

Recruweb is a web-based recruitment and staffing platform built to support hiring workflows and workforce operations. The application brings together public recruitment pages and role-based workspaces for administrators, clients, candidates, and HR partners.

The project contains a React frontend and a Node.js/Express backend, with API and real-time communication capabilities.

## Platform Areas

The codebase includes the following application areas:

| Area | What it covers |
|---|---|
| **Recruitment & Jobs** | Job listings, job details, job posting, applications and candidate submissions |
| **Candidate Workspace** | Candidate registration and login, profile, applications, onboarding, interviews, joining tracker and support |
| **Client Workspace** | Client access, hiring requirements, candidate submissions, interviews, hiring tracker, analytics, invoices and chat |
| **Admin Workspace** | Dashboards, users, jobs, candidates, clients, HR partners, leads, CRM, tasks, finance, invoices, audit logs, settings and support |
| **HR Partner Workspace** | HR partner dashboard, vacancies, submissions, hiring tracker, profile, wallet and chat |
| **Career Tools** | CV/resume builder, resume checker, JD maker, cover-letter builder and proposal builder |
| **Operations & Communication** | SOP centre, resource centre, support tickets, chat, notifications and Socket.IO-based communication |
| **Integrations & Services** | Email, payment, AI-related services, document processing and HRMS bridge components |

> The availability of a feature in the source code does not by itself guarantee that its external service, credentials, or production configuration is enabled.

## Technology Stack

### Frontend
- React 19
- Vite 7
- React Router
- Axios
- Framer Motion
- Recharts
- Three.js and React Three Fiber
- Socket.IO Client
- Capacitor (Android support)

### Backend
- Node.js
- Express 5
- MySQL
- Sequelize and mysql2
- Socket.IO
- JSON Web Tokens (JWT)
- Nodemailer
- Multer
- OpenAI SDK
- Razorpay SDK
- PDF and document-processing libraries
- Tesseract.js

Exact dependency versions are maintained in the respective `package.json` and lock files.

## Repository Structure

```text
Recruweb-website/
├── frontend/
│   ├── public/
│   ├── src/
│   ├── images/
│   ├── package.json
│   └── vite.config.js
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── modules/
│   ├── routes/
│   ├── scripts/
│   ├── utils/
│   ├── index.js
│   ├── start.cjs
│   └── package.json
│
├── .gitignore
├── README.md
├── DEPLOY_LIVE_CHAT.md
└── FIX_NOTES_HINDI.txt
```

## Getting Started

### Prerequisites

Install the following before running the project:

- Node.js (use a version supported by your deployment environment)
- npm
- MySQL server and a configured database
- Git

### 1. Clone the repository

```bash
git clone https://github.com/suhani650/Recruweb-website.git
cd Recruweb-website
```

### 2. Install frontend dependencies

```bash
cd frontend
npm install
```

Create a local `.env` file only if your local setup requires frontend environment variables. Do not commit this file.

Start the frontend development server:

```bash
npm run dev
```

Create a production build:

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

### 3. Install backend dependencies

Open a second terminal from the repository root:

```bash
cd backend
npm install
```

Create and configure the backend `.env` file for your environment. Set the database, authentication, email, integrations and frontend-origin values required by the backend configuration.

Start the backend in development mode:

```bash
npm run dev
```

Start the backend using the production script:

```bash
npm start
```

The backend package also includes a `seed` script:

```bash
npm run seed
```

Run database seeding only when you understand the seed script and have confirmed that the target database is correct.

## Environment Configuration

Environment values differ between local development, staging and production. Configure them in your hosting provider or local environment; never put real secrets in source control.

The deployment notes in `backend/README-FIRST.md` and `backend/SETUP_GUIDE.md` should be reviewed before deploying this package.

For the Hostinger deployment configuration described in the included backend deployment notes, pay particular attention to:

- MySQL connection values: `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`
- HRMS bridge configuration: `HRMS_BRIDGE_URL`, `WB_BRIDGE_KEY`
- SMTP configuration for email workflows
- `FRONTEND_URL`

For the same-origin frontend deployment described in the backend notes, the frontend API and Socket.IO URLs are intended to use the same origin; review the Vite configuration and deployment notes before adding `VITE_API_URL` or `VITE_SOCKET_URL`.

**Never commit `.env` files, API keys, passwords, private keys, database dumps, employee documents, uploaded identity documents or production credentials.**

## Deployment Notes

The supplied backend deployment guide describes a single Node.js application serving the built frontend together with `/api` and Socket.IO on the same domain.

Before deploying:

1. Read `backend/README-FIRST.md` and `backend/SETUP_GUIDE.md`.
2. Configure production environment variables in the hosting control panel.
3. Confirm that the production MySQL database and required integrations are configured.
4. Build the frontend using the instructions above and confirm the expected build output location for the backend deployment.
5. Configure the Node.js startup file as specified by the hosting guide (`start.cjs` is provided).
6. Redeploy and review the hosting runtime logs.
7. Verify the health endpoint after deployment:

```text
https://recruweb.com/api/health
```

A successful health response should indicate that the application is running and the database connection is available. Consult the hosting runtime logs if the endpoint reports a database or startup error.

Deployment steps can vary by hosting configuration. Follow the current project deployment notes rather than assuming that a local development setup is identical to production.

## Development Guidelines

- Keep frontend and backend changes within their respective folders.
- Use the existing project conventions when adding routes, controllers, components or services.
- Test affected workflows after making changes.
- Keep dependency lock files in sync when dependencies change.
- Do not commit generated secrets, private uploads, backups or local environment files.
- Review `git status` before every commit.

## Security & Data Protection

This repository may contain code for workflows involving candidate, client and employee information. Treat all such information as confidential.

- Do not upload real candidate or employee records.
- Do not commit identity documents, resumes, signatures or other private uploads.
- Do not commit database backups or production data exports.
- Store credentials in environment variables or an approved secrets manager.
- Apply appropriate access controls when deploying and operating the platform.

## Project Repository

**GitHub:** [suhani650/Recruweb-website](https://github.com/suhani650/Recruweb-website)

**Organization:** Recruweb Resources Pvt. Ltd.

---

<div align="center">

**Recruweb — Connecting Talent, Opportunities & Workforce Operations.**

</div>
**https://recruweb.com/**
