<div align="center">

# DAgreement

### Digital Consent & Agreement Tracker

**Create. Send. Sign. Track.**

A full-stack web application for managing digital agreements, collecting electronic signatures, and tracking the complete agreement lifecycle.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Visit_Application-4F46E5?style=for-the-badge&logo=vercel&logoColor=white)](https://d-aagreement.vercel.app)
[![GitHub](https://img.shields.io/badge/GitHub-Source_Code-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/MohitronAI/DAgreement)

![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=flat-square&logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?style=flat-square&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Brevo](https://img.shields.io/badge/Brevo-Email-0B996E?style=flat-square)
![PDFKit](https://img.shields.io/badge/PDFKit-PDF_Generation-DC2626?style=flat-square)

[Overview](#overview) · [Features](#key-features) · [Architecture](#system-architecture) · [Setup](#getting-started) · [API](#api-reference) · [Deployment](#deployment)

</div>

---

## Overview

Traditional agreement workflows often involve manually preparing documents, exchanging multiple emails, collecting signatures, and keeping separate records of approvals. DAgreement brings these steps together into one application.

An agreement creator can prepare a document, send it to a recipient, and monitor its status from a dashboard. The recipient can review the agreement through an emailed link and either sign or reject it. The application records the outcome, generates signed PDF documents, and sends notifications.

**Project status:** Functional portfolio/demo application. Use synthetic agreement data only; further security verification and hardening are required before handling confidential or legally consequential documents.

## Key Features

| Feature | Description |
| :--- | :--- |
| **User authentication** | Email/password registration, login, Google OAuth, JWT-based authentication and bcrypt password hashing. |
| **Agreement management** | Create, view, update, delete and send agreements containing terms, dates, jurisdiction, payment amount and recipient details. |
| **Email-based review** | Send an unsigned PDF and a link to the recipient through Brevo transactional email. |
| **Electronic signatures** | Capture typed, drawn or uploaded signatures through the signing workflow. |
| **Agreement tracking** | Monitor draft, pending, signed and rejected states from the application. |
| **PDF generation** | Generate unsigned and signed PDFs with PDFKit; persist their binary contents in PostgreSQL. |
| **Document delivery** | Attempt delivery of the signed PDF to both creator and recipient after signing. |
| **Audit records** | Record send, sign and reject events; capture signer name, signature type, IP address and signing timestamp. |
| **Notifications** | In-app notifications for sent, signed, rejected and PDF-ready events, with read/unread management. |
| **Signed documents** | Retrieve the creator's signed agreements from a dedicated documents view. |

### Application Screens

| Screen | Purpose |
| :--- | :--- |
| Landing / authentication | Registration, login and Google sign-in |
| Dashboard | Review and manage agreements |
| Create agreement | Enter document terms and recipient information |
| Agreement details | Review agreement information and manage its lifecycle |
| Recipient signing | Review, sign or reject a received agreement |
| Documents | Access completed agreement PDFs |
| Notifications | View agreement-related activity |

<!-- Optional: add real application screenshots here after committing image files to the repository. -->

## System Architecture

DAgreement uses a separated React frontend and Express REST API, backed by PostgreSQL. Email delivery and document generation are handled by backend services.

```mermaid
flowchart TD
    Creator["Agreement creator"]
    Recipient["Recipient"]
    Web["React + TypeScript frontend<br/>Vite / Vercel"]
    API["Express + TypeScript REST API<br/>Node.js / Render"]
    Auth["Authentication<br/>JWT + bcryptjs"]
    Google["Google Identity"]
    Agreement["Agreement and notification controllers"]
    PDF["PDFKit<br/>Document generation"]
    Mail["Brevo<br/>Transactional email"]
    DB[("PostgreSQL<br/>Users, agreements, signatures,<br/>audit logs, notifications, PDFs")]

    Creator --> Web
    Recipient --> Web
    Web <-->|REST API| API
    Web <-->|Google sign-in| Google
    API --> Auth
    Auth -->|Verify Google credential| Google
    Auth <--> DB
    API --> Agreement
    Agreement <--> DB
    Agreement --> PDF
    PDF -->|PDF buffers| Agreement
    Agreement --> Mail
    Mail -->|Review link and unsigned PDF| Recipient
    Mail -->|Signed PDF / status email| Creator
    Mail -->|Signed PDF| Recipient
```

## Agreement Workflow

```mermaid
flowchart TD
    A["Creator signs in"] --> B["Create agreement"]
    B --> C["Draft"]
    C --> D["Generate unsigned PDF<br/>and send review email"]
    D --> E["Pending"]
    E --> F["Recipient opens signing page"]
    F --> G{"Recipient decision"}
    G -->|Sign| H["Capture signature and metadata"]
    H --> I["Generate signed PDF"]
    I --> J["Signed"]
    J --> K["Store PDF and record audit event"]
    K --> L["Notify creator and email<br/>signed PDF to both parties"]
    G -->|Reject| M["Rejected"]
    M --> N["Record audit event and notify creator"]
```

### Agreement Status

| Status | Meaning |
| :--- | :--- |
| `draft` | Created but not yet sent |
| `pending` | Review email sent; awaiting recipient decision |
| `signed` | Signature submitted and signed document generated |
| `rejected` | Recipient declined the agreement |

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| Frontend | React 18, TypeScript 5, Vite 5, CSS |
| Navigation & UI | React Router DOM 6, Lucide React |
| HTTP client | Axios, Fetch API |
| Backend | Node.js, Express 4, TypeScript |
| Database | PostgreSQL, node-postgres (`pg`) |
| Authentication | JSON Web Tokens, bcryptjs, Google Auth Library, React OAuth Google |
| Document processing | PDFKit |
| Transactional email | Brevo SDK (`@getbrevo/brevo`) |
| Deployment | Vercel (frontend), Render (backend) |
| Development | npm, Git, ESLint, Prettier |

Major versions reflect the dependency ranges in the repository's package manifests. PostgreSQL and Brevo are the active database and email integrations; other email and SQLite packages present in the backend manifest are not presented as active services.

## Database Design

The database schema is initialized automatically at backend startup. The PostgreSQL adapter uses a connection pool, parameterized queries and a compatibility layer for the existing database helper functions.

```mermaid
erDiagram
    USERS ||--o{ AGREEMENTS : creates
    USERS ||--o{ NOTIFICATIONS : receives
    AGREEMENTS ||--o{ SIGNATURES : records
    AGREEMENTS ||--o{ AUDIT_LOGS : tracks
    AGREEMENTS o|--o{ NOTIFICATIONS : relates_to
```

| Table | Purpose |
| :--- | :--- |
| `users` | Account identity, password hash and Google identity |
| `agreements` | Agreement terms, recipient, state, lifecycle timestamps and PDF data |
| `signatures` | Signer, signature type, signature content, IP address, signing time |
| `audit_logs` | Agreement actions, actor and timestamp |
| `notifications` | User notifications and read state |

Unsigned and signed PDF data are stored in PostgreSQL `BYTEA` columns. This avoids reliance on local filesystem persistence across deployments.

## Project Structure

```text
DAgreement/
├── backend/
│   ├── src/
│   │   ├── controllers/
│   │   │   ├── agreementController.ts
│   │   │   ├── authController.ts
│   │   │   └── notificationController.ts
│   │   ├── middleware/
│   │   ├── models/
│   │   │   └── database.ts
│   │   ├── routes/
│   │   │   ├── agreementRoutes.ts
│   │   │   ├── authRoutes.ts
│   │   │   └── notificationRoutes.ts
│   │   ├── services/
│   │   │   ├── emailService.ts
│   │   │   └── pdfService.ts
│   │   ├── index.ts
│   │   └── server.ts
│   ├── .env.example
│   ├── package.json
│   └── tsconfig.json
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── styles/
│   │   ├── App.tsx
│   │   └── main.tsx
│   ├── .env.example
│   ├── package.json
│   ├── vercel.json
│   └── vite.config.ts
├── API.md
├── README_DEPLOYMENT.md
├── PRODUCTION_AUDIT_REPORT.md
├── PRODUCTION_DEPLOYMENT_CHECKLIST.md
├── DEPLOYMENT_ERROR_SCAN_REPORT.md
├── SCAN_REPORT_FINAL.md
├── start-dev.bat
├── start-dev.sh
└── README.md
```

<sub>Selected files and folders; lockfiles and additional configuration files omitted for readability.</sub>

## Getting Started

### Prerequisites

- Git
- Node.js 20 or a compatible newer LTS release and npm
- A running PostgreSQL server
- Google OAuth web client credentials for Google sign-in
- Brevo API key and a verified sender address for email workflows

### 1. Clone the repository

```bash
git clone https://github.com/MohitronAI/DAgreement.git
cd DAgreement
```

### 2. Create the database

Using PostgreSQL's `psql` client or pgAdmin, create a database:

```sql
CREATE DATABASE agreement_tracker;
```

The configured database user must have permission to create tables and indexes in the database. The backend creates its tables and runs the included schema updates on startup.

### 3. Configure environment variables

Copy the `.env.example` file to `.env` inside both the backend and frontend directories. Replace example credentials with your own values.

**Backend — `backend/.env`**

```dotenv
PORT=5000
NODE_ENV=development

DB_HOST=localhost
DB_PORT=5432
DB_NAME=agreement_tracker
DB_USER=postgres
DB_PASSWORD=your_local_database_password
DB_SSL=disable
DB_POOL_SIZE=20

JWT_SECRET=replace_with_a_random_secret
GOOGLE_CLIENT_ID=your_google_oauth_client_id
GOOGLE_CLIENT_SECRET=your_google_oauth_client_secret

BREVO_API_KEY=your_brevo_api_key
GMAIL_EMAIL=your_verified_brevo_sender@example.com

FRONTEND_URL=http://localhost:3000
```

Generate a random JWT secret with:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

**Frontend — `frontend/.env`**

```dotenv
VITE_API_URL=http://localhost:5000
VITE_GOOGLE_CLIENT_ID=your_google_oauth_client_id
```

Use the same Google client ID on both services and configure the frontend origin in your Google OAuth client. The variable `GMAIL_EMAIL` is the sender address used by Brevo, despite its name.

> [!IMPORTANT]
> Never commit real `.env` files, database passwords, JWT secrets or API keys. Vite's `VITE_` variables are exposed to the browser; do not put secrets there.

### 4. Start the backend

From the repository root, open a terminal:

```bash
cd backend
npm ci
npm run dev
```

Backend: http://localhost:5000

Check that the service is responding:

```bash
curl http://localhost:5000/health
```

### 5. Start the frontend

Open a second terminal from the repository root:

```bash
cd frontend
npm ci
npm run dev -- --port 3000 --strictPort
```

Frontend: http://localhost:3000

The explicit port matches the signing-link URL configured in the backend. If you use another port, update `FRONTEND_URL` and the allowed CORS origins as necessary. Local signing links work on your own machine; shared recipients need a reachable frontend URL.

### Build for production

| Location | Build command | Run / preview command |
| :--- | :--- | :--- |
| `backend/` | `npm run build` | `npm start` |
| `frontend/` | `npm run build` | `npm run preview` |

## API Reference

The Express app mounts its routers at `/api/auth`, `/api/agreements` and `/api/notifications`.

**Local base URL:** `http://localhost:5000`

Authenticated requests use a bearer token:

```http
Authorization: Bearer YOUR_JWT_TOKEN
```

### Authentication

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| POST | `/api/auth/signup` | Register an account |
| POST | `/api/auth/login` | Authenticate with email and password |
| POST | `/api/auth/google-login` | Authenticate using a Google ID token |
| GET | `/api/auth/profile` | Retrieve authenticated account profile |

### Agreements

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| POST | `/api/agreements` | Create an agreement |
| GET | `/api/agreements` | List creator's agreements |
| GET | `/api/agreements/:id` | Retrieve an agreement |
| PUT | `/api/agreements/:id` | Update an agreement |
| DELETE | `/api/agreements/:id` | Delete an agreement |
| POST | `/api/agreements/:id/send` | Send a draft to the recipient |
| GET | `/api/agreements/documents/signed` | List creator's signed agreements |

The frontend also uses recipient-facing endpoints for document review, signing, rejection and PDF retrieval. Access protection for those operations is a priority for future hardening.

### Notifications

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| GET | `/api/notifications` | List user notifications |
| GET | `/api/notifications/unread-count` | Get unread count |
| PATCH | `/api/notifications/:id/read` | Mark a notification as read |
| PATCH | `/api/notifications/read-all` | Mark all notifications as read |

### Service status

- `GET /` — service status
- `GET /api` — API status
- `GET /health` — health response

See [API.md](API.md) for authentication request/response examples. That document predates the current API mounting configuration: use the `/api/auth` prefix shown above for authentication calls.

## Deployment

| Service | Platform | Configuration |
| :--- | :--- | :--- |
| Frontend | Vercel | Root: `frontend`; build: `npm run build`; output: `dist` |
| Backend | Render | Root: `backend`; build: `npm ci && npm run build`; start: `npm start` |
| Database | PostgreSQL | Configure an accessible PostgreSQL instance using the backend database variables |
| Email | Brevo | Supply the API key and verified sender address on the backend |

**Hosted demo:** [d-aagreement.vercel.app](https://d-aagreement.vercel.app)

Configure `VITE_API_URL` to point to the deployed backend, set `FRONTEND_URL` to the deployed frontend URL, and configure OAuth origins, CORS, database SSL settings and secrets for the hosting environment. The repository contains Vercel routing configuration at [frontend/vercel.json](frontend/vercel.json).

The demo is intended for evaluation with sample data. Availability and email delivery depend on the configured hosting and external services.

## Security & Production Readiness

Implemented foundations include JWT authentication, bcrypt password hashing, parameterized database queries, creator-scoped agreement management, and agreement audit records.

These controls do not constitute a complete production security solution. The repository's [production audit](PRODUCTION_AUDIT_REPORT.md) identifies important gaps requiring remediation before real-world use, especially recipient access controls, request validation, abuse prevention and document integrity.

Electronic signature capture is not the same as certificate-based cryptographic PDF signing or verified signer identity. DAgreement does not claim legal compliance, immutable audit records, or production-grade security.

## Roadmap

Potential improvements based on the existing audit and project architecture:

- [ ] Expiring, recipient-bound signing links and stronger recipient verification
- [ ] Authorization checks for document access and atomic signature finalization
- [ ] Rate limiting, stricter validation and security monitoring
- [ ] Improved session and token management
- [ ] PDF integrity verification and stronger audit retention
- [ ] Automated integration tests and deployment health checks
- [ ] Email delivery tracking and database backup/recovery procedures
- [ ] Pagination, role-based access and improved document management

These are proposed improvements, not features represented as complete.

## Documentation

| Document | Description |
| :--- | :--- |
| [API Reference](API.md) | Authentication API examples (older route prefixes) |
| [Deployment Guide](README_DEPLOYMENT.md) | Hosted environment configuration and troubleshooting |
| [Deployment Checklist](PRODUCTION_DEPLOYMENT_CHECKLIST.md) | Deployment setup and verification steps |
| [Deployment Error Scan](DEPLOYMENT_ERROR_SCAN_REPORT.md) | Historical deployment scan findings |
| [Final Scan Report](SCAN_REPORT_FINAL.md) | Historical scan summary |
| [Production Audit](PRODUCTION_AUDIT_REPORT.md) | Security and stability findings and remediation priorities |

## Developer

**Mohit Nagarkar**

Full-stack development · Software engineering · Web applications

[![GitHub](https://img.shields.io/badge/GitHub-MohitronAI-181717?style=flat-square&logo=github)](https://github.com/MohitronAI)

---

<div align="center">

**DAgreement — Simplifying digital agreement management.**

</div>
