<div align="center">

<!-- Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6366f1,50:8b5cf6,100:a855f7&height=200&section=header&text=TaskFlow&fontSize=58&fontColor=ffffff&fontAlignY=38&desc=Full-Stack%20Team%20Task%20%26%20Project%20Manager&descAlignY=62&descSize=18&animation=fadeIn" width="100%" alt="TaskFlow Banner" />

# Team Task Manager (TaskFlow)

**A modern, full-stack MERN application to organize projects, manage tasks, monitor status workflows, and visualize team progress through an interactive analytics dashboard.**

<p>
  <a href="https://team-task-manager-frontend-gnye.onrender.com/">
    <img src="https://img.shields.io/badge/Live%20Demo-Frontend-6366f1?style=for-the-badge&logo=render&logoColor=white" alt="Live Frontend Demo" />
  </a>
  <a href="https://team-task-manager-backend-6dra.onrender.com">
    <img src="https://img.shields.io/badge/API-Backend-8b5cf6?style=for-the-badge&logo=render&logoColor=white" alt="Live Backend API" />
  </a>
  <a href="https://github.com/PARTHA-PATTANAYAK-02/team-task-manager">
    <img src="https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repo" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite 8" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4" />
  <img src="https://img.shields.io/badge/Express-5-000000?style=flat-square&logo=express&logoColor=white" alt="Express 5" />
  <img src="https://img.shields.io/badge/MongoDB-Mongoose%209-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB & Mongoose 9" />
  <img src="https://img.shields.io/badge/Auth-JWT-d63aff?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT Auth" />
  <img src="https://img.shields.io/badge/Charts-Recharts%203-22c55e?style=flat-square" alt="Recharts 3" />
</p>

<p>
  <a href="#-live-demo">Live Demo</a> •
  <a href="#-features">Features</a> •
  <a href="#-tech-stack">Tech Stack</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-database-schema">Schema</a> •
  <a href="#-getting-started">Setup</a> •
  <a href="#-api-reference">API</a> •
  <a href="#-roadmap">Roadmap</a>
</p>

</div>

---

## 🌐 Live Demo

| Service | Platform | URL |
| :--- | :--- | :--- |
| **Frontend App** | Render | [team-task-manager-frontend-gnye.onrender.com](https://team-task-manager-frontend-gnye.onrender.com/) |
| **Backend REST API** | Render | [team-task-manager-backend-6dra.onrender.com](https://team-task-manager-backend-6dra.onrender.com) |
| **Source Code** | GitHub | [PARTHA-PATTANAYAK-02/team-task-manager](https://github.com/PARTHA-PATTANAYAK-02/team-task-manager) |

> **Note:** `client/vercel.json` is also included with SPA rewrite rules (`/(.*) → /`) if you prefer deploying the frontend on Vercel.

---

## ✨ Features

### 🔐 Authentication & Security
- User registration with role selection (`member` / `admin`) and duplicate email validation
- Secure login with **bcryptjs** password hashing (10 salt rounds)
- Stateless **JWT authentication** (`7d` token expiry)
- Automatic token injection on every API request via an **Axios interceptor**
- Route protection with `ProtectedRoute` and `PublicRoute` guards in React Router
- One-click logout with session cleanup and toast notifications

### 📊 Interactive Analytics Dashboard
- Real-time **Task Analytics** cards (`Total`, `Completed`, `In Progress`, `Pending`) with animated progress bars
- **Project Analytics** overview (`Total Projects`, `Active Projects`, `Completion Rate`)
- **Recharts Donut Chart** visualizing task distribution by status with custom dark-theme tooltips and legend
- **Completion Progress Tracker** showing overall completion percentage, remaining tasks, and per-status breakdown
- **Recent Tasks Feed** highlighting the latest tasks, linked project, status badge, and due date

### 📁 Project Management
- View all projects in a responsive card grid with creator attribution and status badges
- Summary stat cards for quick workspace overview
- Modal-based project creation workflow with validation and instant UI refresh
- Polished empty-state UI guiding users to create their first project

### ✅ Task Management
- Create tasks linked to projects with optional description and due date picker
- Dynamic task table displaying title, description preview, linked project, status badge, and formatted due date
- **Inline status updates** (`Pending` → `In Progress` → `Completed`) directly from the table
- Instant feedback using **React Hot Toast** notifications

### 🎨 Modern Dark UI & UX
- Sleek slate/indigo/purple dark theme built with **Tailwind CSS v4**
- Glassmorphic Login & Register cards with animated floating gradient orbs
- Collapsible sidebar navigation (**TaskFlow**) with active-route indicators and hover tooltips
- Dynamic time-based greeting (`Good Morning / Afternoon / Evening`), live date header, and profile email tooltip
- Custom CSS keyframe animations (`slideUp`, `fadeIn`, `scaleIn`, `float`) and styled scrollbars

---

## 🛠 Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React `19.2` · Vite `8.0` · Tailwind CSS `4.3` (`@tailwindcss/vite`) · React Router DOM `7.15` |
| **Data & UI** | Axios `1.16` · Recharts `3.8` · React Hot Toast `2.6` · Lucide React `1.16` |
| **Backend** | Node.js (CommonJS) · Express `5.2` · CORS · Dotenv `17.4` |
| **Database** | MongoDB / MongoDB Atlas · Mongoose `9.6` |
| **Auth & Security** | JSON Web Tokens (`jsonwebtoken 9.0`) · `bcryptjs 3.0` |
| **Tooling & Hosting** | ESLint `10.3` · Nodemon `3.1` · Render (live hosting) · Vercel config (`vercel.json`) |

---

## 🏗 Architecture

```mermaid
flowchart LR
    U[User Browser] --> C["React + Vite Client<br/>(TaskFlow UI)"]
    C -->|"Axios + Bearer JWT"| A["Express 5 REST API<br/>(/api/auth, /projects, /tasks)"]
    A --> M["Auth Middleware<br/>(JWT Verify)"]
    M --> CTRL["Controllers<br/>(auth / project / task)"]
    CTRL --> DB[("MongoDB<br/>(Mongoose 9)")]
```

---

## 🗄 Database Schema

```mermaid
erDiagram
    USER ||--o{ PROJECT : "creates (createdBy)"
    USER }o--o{ PROJECT : "joins (teamMembers)"
    PROJECT ||--o{ TASK : "contains (project)"
    USER ||--o{ TASK : "assigned (assignedTo)"

    USER {
        ObjectId _id PK
        String name "required"
        String email "required, unique"
        String password "required (hashed)"
        String role "admin | member (default: member)"
        Date createdAt
        Date updatedAt
    }

    PROJECT {
        ObjectId _id PK
        String title "required"
        String description
        ObjectId createdBy FK "ref: User"
        ObjectId[] teamMembers FK "ref: User"
        Date createdAt
        Date updatedAt
    }

    TASK {
        ObjectId _id PK
        String title "required"
        String description
        ObjectId project FK "ref: Project"
        ObjectId assignedTo FK "ref: User"
        String status "Pending | In Progress | Completed"
        Date dueDate
        Date createdAt
        Date updatedAt
    }
```

---

## 📂 Project Structure

```text
team-task-manager/
├── client/                         # Frontend (React 19 + Vite 8 + Tailwind CSS v4)
│   ├── public/
│   │   ├── favicon.svg
│   │   └── icons.svg
│   ├── src/
│   │   ├── assets/                 # Static assets
│   │   ├── layouts/
│   │   │   └── MainLayout.jsx      # Collapsible sidebar, top greeting header, logout
│   │   ├── pages/
│   │   │   ├── Login.jsx           # Glassmorphic login screen
│   │   │   ├── Register.jsx        # Registration screen with role selector
│   │   │   ├── Dashboard.jsx       # Analytics cards, Recharts donut chart, recent tasks
│   │   │   ├── Projects.jsx        # Project cards grid & create-project modal
│   │   │   └── Tasks.jsx           # Task table, inline status updater & create-task modal
│   │   ├── routes/
│   │   │   ├── ProtectedRoute.jsx  # Redirects unauthenticated users to "/"
│   │   │   └── PublicRoute.jsx     # Redirects authenticated users to "/dashboard"
│   │   ├── services/
│   │   │   └── api.js              # Axios instance + JWT Authorization interceptor
│   │   ├── App.jsx                 # Route definitions & Toaster setup
│   │   ├── index.css               # Tailwind import, animations & scrollbar styling
│   │   └── main.jsx                # React entry point
│   ├── index.html
│   ├── package.json
│   ├── vercel.json                 # SPA rewrite rules for Vercel deployment
│   └── vite.config.js
│
├── server/                         # Backend (Node.js + Express 5 + Mongoose 9)
│   ├── config/
│   │   └── db.js                   # MongoDB connection helper
│   ├── controllers/
│   │   ├── authController.js       # Register & login handlers
│   │   ├── projectController.js    # Create & list projects
│   │   └── taskController.js       # Create, list & update task status
│   ├── middleware/
│   │   └── authMiddleware.js       # Bearer JWT verification guard
│   ├── models/
│   │   ├── User.js
│   │   ├── Project.js
│   │   └── Task.js
│   ├── routes/
│   │   ├── authRoutes.js           # /api/auth/*
│   │   ├── projectRoutes.js        # /api/projects/*
│   │   └── taskRoutes.js           # /api/tasks/*
│   ├── package.json
│   └── server.js                   # Express app entry point
│
├── .gitignore
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- **Node.js** `v18+` recommended
- **npm** `v9+`
- **MongoDB** local instance or **MongoDB Atlas** cluster URI

### 1. Clone the Repository

```bash
git clone https://github.com/PARTHA-PATTANAYAK-02/team-task-manager.git
cd team-task-manager
```

### 2. Configure & Start the Backend

```bash
cd server
npm install
```

Create a `.env` file inside `server/`:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_super_secret_jwt_key
PORT=5000
```

Start the backend server (runs with `nodemon`):

```bash
npm start
```

The API will be available at `http://localhost:5000` (`GET /` returns `API is running...`).

### 3. Configure & Start the Frontend

Open a new terminal window:

```bash
cd client
npm install
npm run dev
```

> **Local API Tip:** `client/src/services/api.js` currently points to the deployed Render backend by default. To test against your local server, uncomment the localhost `baseURL`:
>
> ```js
> const API = axios.create({
>   // baseURL: "https://team-task-manager-backend-6dra.onrender.com/api",
>   baseURL: "http://localhost:5000/api",
> });
> ```

### Available Scripts

| Directory | Command | Description |
| :--- | :--- | :--- |
| `server/` | `npm start` | Starts the Express server via `nodemon server.js` |
| `client/` | `npm run dev` | Starts the Vite development server |
| `client/` | `npm run build` | Builds the production bundle into `client/dist` |
| `client/` | `npm run preview` | Previews the production build locally |
| `client/` | `npm run lint` | Runs ESLint across the client codebase |

---

## 📡 API Reference

Base URL (Production): `https://team-task-manager-backend-6dra.onrender.com`  
Protected routes require header: `Authorization: Bearer <JWT_TOKEN>`

### Health Check

| Method | Endpoint | Auth | Description |
| :---: | :--- | :---: | :--- |
| `GET` | `/` | Public | Returns `"API is running..."` |

### Authentication (`/api/auth`)

| Method | Endpoint | Auth | Description |
| :---: | :--- | :---: | :--- |
| `POST` | `/api/auth/register` | Public | Register a new user (`name`, `email`, `password`, optional `role`) |
| `POST` | `/api/auth/login` | Public | Authenticate user & return JWT token + user object |
| `GET` | `/api/auth/profile` | Protected | Fetch currently authenticated user profile (password excluded) |

### Projects (`/api/projects`)

| Method | Endpoint | Auth | Description |
| :---: | :--- | :---: | :--- |
| `GET` | `/api/projects` | Protected | Fetch all projects with populated `createdBy` & `teamMembers` |
| `POST` | `/api/projects` | Protected | Create a new project (`title`, `description`, optional `teamMembers`) |

### Tasks (`/api/tasks`)

| Method | Endpoint | Auth | Description |
| :---: | :--- | :---: | :--- |
| `GET` | `/api/tasks` | Protected | Fetch all tasks with populated `project` title & `assignedTo` user |
| `POST` | `/api/tasks` | Protected | Create a new task (`title`, `description`, `project`, `assignedTo`, `dueDate`) |
| `PUT` | `/api/tasks/:id` | Protected | Update a task's status (`Pending` \| `In Progress` \| `Completed`) |

<details>
<summary><b>Sample Request Payloads</b></summary>

#### Register User (`POST /api/auth/register`)
```json
{
  "name": "Partha Pattanayak",
  "email": "partha@example.com",
  "password": "yourStrongPassword",
  "role": "member"
}
```

#### Create Project (`POST /api/projects`)
```json
{
  "title": "TaskFlow v2",
  "description": "Upgrade UI, add team assignment, and improve analytics.",
  "teamMembers": []
}
```

#### Create Task (`POST /api/tasks`)
```json
{
  "title": "Implement task filtering",
  "description": "Add search and status filters on the Tasks page.",
  "project": "<projectObjectId>",
  "assignedTo": "<userObjectId>",
  "dueDate": "2026-12-31"
}
```

#### Update Task Status (`PUT /api/tasks/:id`)
```json
{
  "status": "In Progress"
}
```

</details>

---

## 🗺 Roadmap & Planned Improvements

- [ ] **Environment-based API URL** (`import.meta.env.VITE_API_URL`) instead of hardcoded URL in `api.js`
- [ ] **Exclude password hash** from `/api/auth/register` and `/api/auth/login` JSON responses
- [ ] **Full CRUD operations** — edit & delete projects and tasks (`PATCH` / `DELETE` endpoints)
- [ ] **Project status & real task counts** — add `status` field on `Project` and aggregate task counts in `GET /api/projects`
- [ ] **Team member assignment UI** — assign tasks and projects to registered team members
- [ ] **Search, filtering & sorting** on Tasks and Projects views
- [ ] **Project details page** with scoped task board (Kanban view)
- [ ] **Role-based access control (RBAC)** UI & API enforcement for `admin` vs `member`
- [ ] **User-scoped queries** & pagination for multi-team workspaces
- [ ] **Production script cleanup** (`node server.js` for `start`, `nodemon` under `dev`)

---

## 👨‍💻 Author

**Partha Pattanayak**

<p>
  <a href="https://github.com/PARTHA-PATTANAYAK-02">
    <img src="https://img.shields.io/badge/GitHub-PARTHA--PATTANAYAK--02-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Profile" />
  </a>
</p>

---

<div align="center">
  <sub>If you found this project useful, consider giving it a ⭐ on <a href="https://github.com/PARTHA-PATTANAYAK-02/team-task-manager">GitHub</a>!</sub>
</div>
