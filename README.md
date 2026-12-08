# CampusLoop

**Campus recruitment and resume-processing platform | SuPrathon 2025 project**

CampusLoop is a full-stack campus placement application that brings student profiles, company listings, job applications and resume processing into a single web interface. The repository separates the student-facing React application from the Express API and document-processing services.

## Features

- Student login and profile screens.
- Company browsing and application workflows.
- Applied-job tracking and dashboard.
- Resume upload, text extraction and resume-analysis interface.
- Backend routes for authentication, company records, extraction and applications.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, Vite, Tailwind CSS, React Router, Zustand, Axios |
| Backend | Node.js, Express 5, PostgreSQL |
| Document processing | Multer, PDF parsing, PDF-to-image conversion, Tesseract.js |
| Storage | S3-compatible client configuration |
| NLP dependencies | Hugging Face Transformers and inference libraries, Compromise |

## Architecture

```mermaid
flowchart LR
    UI[React application] --> API[Express API]
    API --> DB[(PostgreSQL)]
    API --> DOC[Resume extraction]
    DOC --> STORAGE[Object storage]
```

## Getting started

Prerequisites: Node.js, PostgreSQL and the storage configuration required by the backend. Some PDF conversion workflows may need platform-specific utilities.

```bash
git clone https://github.com/Jacob8817/SuPrathon2k25.git
cd SuPrathon2k25
```

In the first terminal:

```bash
cd backend
npm ci
npm run dev
```

Review `backend/config/db.js` and `backend/config/s3.js` to provision a compatible database and object storage. Supply local environment settings privately; do not reuse committed credentials. The API listens on port 3000.

In a second terminal, from the repository root:

```bash
cd CampusLoop
npm ci
npm run dev
```

Use the URL printed by Vite. Ensure the client points to the running backend.

## API groups

| Prefix | Responsibility |
| --- | --- |
| `/api` | Authentication and user operations |
| `/api/extractor` | Resume/document extraction |
| `/api/company` | Company workflows |
| `/api/application` | Student application workflows |

## Repository structure

- `CampusLoop/src/` — student UI, routes, state and resume analysis.
- `backend/Controller/` — backend business logic.
- `backend/Routes/` — API routing.
- `backend/config/` — database and object storage.
- `backend/Dockerfile` — backend container configuration.

Run `npm run lint` and `npm run build` in `CampusLoop/` for frontend checks.

## Scope

A hackathon/development prototype. Use synthetic resumes for demonstrations and review privacy, authentication, storage permissions and document-processing security before deploying it with real student data.
