# FinTech Dashboard

Full-stack fintech dashboard with React, React Router, Express, MongoDB, and JWT authentication.

## Project structure

- `package.json` — backend dependencies and combined dev scripts
- `server.js` — Express server setup and API routes
- `config/db.js` — MongoDB connection helper
- `models/User.js` — Mongoose user schema
- `routes/auth.js` — authentication endpoints (`/api/auth/register`, `/api/auth/login`, `/api/auth/me`)
- `middleware/auth.js` — JWT protection middleware
- `client/` — React frontend app with React Router and protected dashboard route

## Setup

1. Copy `.env.example` to `.env`.
2. Update `MONGODB_URI` and `JWT_SECRET`.
3. Run `npm run install:all` in the root folder.
4. Start both backend and frontend with:

```bash
npm run dev
```

If MongoDB is not installed locally, the backend now falls back to an in-memory database for development. This allows register/login to work without a local `mongod` process, but data will reset when the server restarts.

## Access

- Frontend: `http://localhost:5173`
- Backend API: `http://localhost:5000`

## Notes

- The app opens to the Login page first.
- `/dashboard` is protected and redirects to `/login` if no valid token exists.
- User credentials are validated against MongoDB.
- The frontend stores the JWT in `localStorage` and clears it on logout.
# fintech
# fintech
