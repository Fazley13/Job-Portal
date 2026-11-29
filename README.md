# Job Portal System

A full-stack web application that connects **Students, Alumni, Employers and Admins** in one place — job search and applications, company profiles, mentorship programs, events, career roadmaps and a social feed, with real-time notifications.

🌐 **Live website:** [https://jobportalsystem01.netlify.app/](https://jobportalsystem01.netlify.app/)

---

## Table of Contents
1. [Features](#features)
2. [Tech Stack](#tech-stack)
3. [Project Structure](#project-structure)
4. [Running Locally](#running-locally)
5. [Accounts and Login](#accounts-and-login)
6. [API Overview](#api-overview)
7. [Deployment Notes](#deployment-notes)
8. [Troubleshooting](#troubleshooting)

---

## Features

| Role | What they can do |
|------|------------------|
| **Student** | Search and apply for jobs, track applications in real time, browse companies and send company requests, follow career roadmaps, join mentorship programs, upload a CV, use the social feed, build a network, find people, view events |
| **Alumni** | Create and manage mentorship programs (content and sessions), browse jobs and companies, follow roadmaps, take part in the feed, network and events |
| **Employer** | Create companies, post and manage jobs, review and update applicants, create and manage events, find talent |
| **Admin** | Manage users (activate / deactivate), jobs, companies, events, mentorship programs and career roadmaps; platform-wide dashboard |

Common to everyone: role-based dashboards, profile pages (skills, bio, links, profile picture), social feed with posts and follow system, and live updates through Socket.IO.

---

## Tech Stack

### Frontend
| Purpose | Technology |
|---------|------------|
| UI library | React 18 |
| Language | TypeScript (with some JavaScript files) |
| Build tool / dev server | Vite 5 |
| Styling | Tailwind CSS 3, PostCSS, Autoprefixer |
| Routing | React Router DOM 6 |
| State management | Redux Toolkit, React Redux, Redux Persist |
| HTTP client | Axios |
| Real-time | Socket.IO Client |
| Animation | Framer Motion |
| Icons | Lucide React |
| Notifications | React Hot Toast |
| Linting | ESLint 9, typescript-eslint |

### Backend
| Purpose | Technology |
|---------|------------|
| Runtime | Node.js (ES Modules) |
| Framework | Express |
| Database | MongoDB with Mongoose 7 |
| Authentication | JSON Web Tokens (jsonwebtoken) |
| Password hashing | bcryptjs |
| Real-time | Socket.IO |
| File upload (CVs, mentorship files) | Multer |
| Validation | validator |
| Config | dotenv |
| Cross-origin requests | cors |
| Dev auto-reload | nodemon |

### Hosting
- **Frontend:** Netlify (https://jobportalsystem01.netlify.app/)
- **Database:** MongoDB (local or MongoDB Atlas)

---

## Project Structure

```
Job-Portal/
├── backend/
│   ├── controllers/      # Business logic (auth, jobs, mentorship, admin, ...)
│   ├── middleware/       # JWT auth + role-based access control
│   ├── models/           # Mongoose schemas (User, Job, Company, Event, ...)
│   ├── routes/           # Express routers mounted under /api/*
│   ├── scripts/
│   │   └── seedAdmin.js  # Creates / repairs the admin account
│   ├── utils/
│   ├── uploads/          # Uploaded CVs and mentorship files (auto-created)
│   └── server.js         # Entry point (Express + Socket.IO + MongoDB)
├── frontend/
│   ├── src/
│   │   ├── components/   # Layout, auth, social, dashboard and UI components
│   │   ├── pages/        # admin, employer, student/alumni, auth, jobs, events, ...
│   │   ├── redux/        # Store, auth and application slices
│   │   ├── contexts/     # Auth and Socket contexts
│   │   └── services/     # Axios instance and Socket client
│   └── .env.example
└── README.md
```

---

## Running Locally

### 1. Prerequisites
- **Node.js 18 or newer** and npm
- **MongoDB** — either
  - a local MongoDB server (`mongodb://localhost:27017/jobportal`), or
  - a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster
- Git

### 2. Clone the repository
```bash
git clone <your-repository-url>
cd Job-Portal
```

### 3. Set up the backend
```bash
cd backend
npm install
```

Create a file named `.env` inside `backend/`:

```env
PORT=8080
MONGO_URI=mongodb://localhost:27017/jobportal
JWT_SECRET=replace_this_with_a_long_random_string
JWT_EXPIRE=7d
FRONTEND_URL=http://localhost:5173
```

| Variable | Meaning |
|----------|---------|
| `PORT` | Port the API runs on (default `8080`) |
| `MONGO_URI` | MongoDB connection string (local or Atlas) |
| `JWT_SECRET` | Secret used to sign login tokens — use a long random value |
| `JWT_EXPIRE` | Token lifetime, e.g. `7d` |
| `FRONTEND_URL` | Allowed frontend origin(s) for CORS, comma-separated. Not needed for `localhost` (always allowed) but required for a deployed frontend |

> ⚠️ Never commit `backend/.env` to GitHub.

Start the backend:
```bash
npm run dev      # auto-reload with nodemon
# or
npm start        # plain node
```
You should see the MongoDB connection message and the server listening on `http://localhost:8080`.

### 4. Set up the frontend
Open a **second terminal**:
```bash
cd frontend
npm install
```

Create `frontend/.env` (only needed if the backend is **not** on `http://localhost:8080`):
```env
VITE_API_URL=http://localhost:8080
```
Use the base URL only — no trailing slash and no `/api`.

Start the frontend:
```bash
npm run dev
```
Open **http://localhost:5173** in your browser.

### 5. Create your first accounts
Continue with the next section to create the admin and the other roles.

### Useful scripts

| Where | Command | What it does |
|-------|---------|--------------|
| `backend` | `npm run dev` | Start API with nodemon |
| `backend` | `npm start` | Start API with node |
| `backend` | `npm run seed:admin` | Create or repair the admin account |
| `frontend` | `npm run dev` | Start Vite dev server |
| `frontend` | `npm run build` | Production build into `dist/` |
| `frontend` | `npm run preview` | Preview the production build |
| `frontend` | `npm run lint` | Run ESLint |

---

## Accounts and Login

There are four roles: **student, alumni, employer, admin**.

### Student, Alumni and Employer — register from the website
1. Open the site (local: `http://localhost:5173`, live: https://jobportalsystem01.netlify.app/) and click **Register**.
2. Choose a role: **Student**, **Alumni** or **Employer**.
3. Fill in first name, last name, email and password (minimum 6 characters), confirm the password and submit.
4. Go to **Login**, enter your email and password. You are taken to the dashboard for your role.

### Admin — created with a script (cannot be registered from the website)
For security, the Register page never creates admin accounts. Create the admin from the backend folder:

**Windows (PowerShell)**
```powershell
cd backend
$env:ADMIN_EMAIL="admin@example.com"; $env:ADMIN_PASSWORD="StrongPass1"; npm run seed:admin
```

**Mac / Linux**
```bash
cd backend
ADMIN_EMAIL=admin@example.com ADMIN_PASSWORD=StrongPass1 npm run seed:admin
```

- If you do not set the variables, the defaults are `admin@jobportal.local` / `Admin@12345`.
- The script uses the `MONGO_URI` from `backend/.env`.
- If the email already exists, that user is **promoted to admin and the password is reset** — so the script also works for recovering a lost admin login.
- A successful run prints `Stored role: admin | active: true | password check: OK`.
- Then log in on the **Login** page with that email and password.

### Admin on the live website
The live site and your local project can use different databases. To create an admin for the live site, run the seed script with `MONGO_URI` in `backend/.env` pointing to the **same database the live backend uses** (for example the MongoDB Atlas URI).

### Recommended accounts for testing / demo
Create one account per role so every feature can be seen from each point of view:

| Role | How to create |
|------|---------------|
| Student | Register → choose *Student* |
| Alumni | Register → choose *Alumni* |
| Employer | Register → choose *Employer* |
| Admin | `npm run seed:admin` |

Suggested order for a demo: log in as **Employer** (create a company, post a job, create an event) → **Alumni** (create a mentorship program) → **Student** (apply for the job, enroll in the program, follow a roadmap) → **Admin** (review users, jobs, companies, events and roadmaps).

### Role-based access
- Every page after login is protected; unauthenticated users are redirected to Login.
- Each role sees only its own navigation and can only call its own API endpoints (enforced on the backend by role middleware).
- A deactivated account cannot log in (admins can activate/deactivate users).

---

## API Overview

All endpoints are under `/api` and, except login/register, need the header `Authorization: Bearer <token>`.

| Prefix | Purpose |
|--------|---------|
| `/api/auth` | Register, login, logout, profile |
| `/api/users` | User profiles, search, profile picture |
| `/api/jobs` | Create, list, search and manage jobs |
| `/api/applications` | Apply to jobs, track and update applications |
| `/api/companies` | Company profiles |
| `/api/company-applications` | Requests to companies |
| `/api/events` | Create, list and join events |
| `/api/mentorship` | Programs, enrollment, content, sessions |
| `/api/alumni` | Alumni dashboard data |
| `/api/roadmaps` | Career roadmaps and progress |
| `/api/posts`, `/api/follow` | Social feed and follow system |
| `/api/cv` | CV upload |
| `/api/dashboard` | Dashboard summaries |
| `/api/admin` | Admin management |

Uploaded files are served from `/uploads`.

---

## Deployment Notes
- **Frontend (Netlify):** build command `npm run build`, publish directory `dist`, base directory `frontend`. Set the environment variable `VITE_API_URL` to your deployed backend URL.
- **Backend:** deploy the `backend` folder to any Node.js host (Render, Railway, a VPS, etc.) with the environment variables from the `.env` section above. Set `FRONTEND_URL` to `https://jobportalsystem01.netlify.app` so CORS and Socket.IO accept the live site.
- **Database:** use MongoDB Atlas for a hosted database.
- If the site is a single-page app on Netlify, add a `_redirects` file (`/* /index.html 200`) so page refreshes on routes such as `/dashboard` do not show a 404.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `MongoDB connection error` | Check `MONGO_URI`; make sure MongoDB is running (local) or your IP is allowed (Atlas) |
| Frontend cannot reach the API | Make sure the backend is running and `VITE_API_URL` matches its address and port |
| CORS error on the deployed site | Add the frontend URL to `FRONTEND_URL` in the backend environment |
| Cannot log in as admin | Run `npm run seed:admin` again — it resets the password |
| "Admin" option missing on Register | By design; admins are created only with the seed script |
| Uploads fail | Check the `backend/uploads` folder exists and is writable (it is auto-created on start) |
