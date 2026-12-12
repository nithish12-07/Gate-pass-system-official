# Smart Gate Pass Frontend

React + Vite frontend for the Smart Gate Pass Django REST API in the repository root.

## Run locally

```powershell
cd frontend
Copy-Item .env.example .env
npm install
npm run dev
```

Open the Vite URL printed in the terminal (normally `http://localhost:5173/`). The API URL is configured by `VITE_API_BASE_URL` in `.env` and defaults to `http://127.0.0.1:8000/api/v1`.

## Backend connection

Start the Django API from the repository root and configure MongoDB and JWT secrets as described in the root README. Set the backend `.env` CORS origins to include the frontend origin, for example:

```dotenv
CORS_ALLOWED_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
```

Public student registration remains disabled by default; HOD provisions student accounts. Sign in with an account created by the backend.

## Current frontend scope

The frontend currently includes the responsive sign-in screen and role-aware dashboard shell. API client configuration matches the backend response envelope and supports refresh-token rotation. Application submission, approval queues, QR pass display, and security event workflows still need their UI screens wired to the documented endpoints.
