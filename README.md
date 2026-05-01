# ⚡ TaskFlow — Team Task Management App

A full-stack **MERN** (MongoDB, Express, React, Node.js) collaborative task management web application. Think of it as a simplified Trello / Asana — with projects, Kanban boards, role-based access, and a real-time dashboard.

![Tech Stack](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

---

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Environment Variables](#-environment-variables)
- [API Reference](#-api-reference)
- [Role-Based Access](#-role-based-access)
- [Screenshots](#-screenshots)

---

## ✨ Features

### Authentication
- ✅ Signup with Name, Email, Password
- ✅ Secure login with **JWT** (JSON Web Tokens)
- ✅ Auto-logout on token expiry
- ✅ First user to register with `admin@gmail.com` becomes **Admin**

### Project Management
- ✅ Create projects (creator becomes Project Admin)
- ✅ Add / remove members from a project
- ✅ Assign member roles: `admin` or `member`
- ✅ Delete projects (cascades to all tasks)

### Task Management
- ✅ Create tasks with **Title, Description, Due Date, Priority**
- ✅ Assign tasks to project members
- ✅ **Kanban board** — drag-free status update (To Do → In Progress → Done)
- ✅ Priority levels: Low / Medium / High
- ✅ Overdue task detection

### Dashboard
- ✅ Total tasks, by status, overdue count
- ✅ Doughnut chart — task status distribution
- ✅ My open tasks (assigned to me)
- ✅ Overdue tasks list
- ✅ Recent projects
- ✅ **Admin only**: Tasks per user with progress bars

### Role-Based Access Control
| Action | Global Admin | Project Admin | Member |
|--------|:---:|:---:|:---:|
| View all projects | ✅ | — | — |
| Create project | ✅ | ✅ | ✅ |
| Create / delete tasks | ✅ | ✅ | ❌ |
| Update task status | ✅ | ✅ | ✅ (own tasks) |
| Add / remove members | ✅ | ✅ | ❌ |
| Manage global users | ✅ | ❌ | ❌ |

---

## 🛠 Tech Stack

### Backend
| Package | Purpose |
|---------|---------|
| **Express.js** | REST API framework |
| **Mongoose** | MongoDB ODM |
| **jsonwebtoken** | JWT auth tokens |
| **bcryptjs** | Password hashing |
| **express-validator** | Request validation |
| **cors** | Cross-origin support |
| **morgan** | HTTP request logging |
| **dotenv** | Environment config |
| **nodemon** | Dev auto-reload |

### Frontend
| Package | Purpose |
|---------|---------|
| **React 18** | UI framework |
| **Vite** | Build tool / dev server |
| **React Router v6** | Client-side routing |
| **Axios** | HTTP client with JWT interceptor |
| **Chart.js + react-chartjs-2** | Dashboard charts |

---

## 📁 Project Structure

```
assign/
├── backend/
│   ├── middleware/
│   │   └── auth.js            # JWT protect, ensureAdmin, ensureProjectMember
│   ├── models/
│   │   ├── User.js            # User schema (bcrypt, role auto-assign)
│   │   ├── Project.js         # Project schema with members[]
│   │   └── Task.js            # Task schema with isOverdue virtual
│   ├── routes/
│   │   ├── auth.routes.js     # POST /register, /login  GET /me
│   │   ├── project.routes.js  # CRUD + member management
│   │   ├── task.routes.js     # CRUD + status PATCH
│   │   ├── dashboard.routes.js# Aggregated stats
│   │   └── admin.routes.js    # User list, role change, delete
│   ├── utils/
│   │   └── constants.js       # roles, taskStatus, taskPriority
│   ├── .env                   # Environment variables
│   ├── app.js                 # Express entry point
│   └── package.json
│
└── frontend/
    ├── src/
    │   ├── api/               # Axios API wrappers
    │   │   ├── axios.js       # Axios instance + JWT interceptor
    │   │   ├── auth.api.js
    │   │   ├── projects.api.js
    │   │   ├── tasks.api.js
    │   │   ├── dashboard.api.js
    │   │   └── admin.api.js
    │   ├── components/
    │   │   ├── Sidebar.jsx    # Navigation sidebar
    │   │   ├── ProtectedRoute.jsx
    │   │   ├── AdminRoute.jsx
    │   │   └── Toast.jsx      # Toast notifications
    │   ├── context/
    │   │   └── AuthContext.jsx # JWT + user state
    │   ├── pages/
    │   │   ├── Login.jsx
    │   │   ├── Register.jsx
    │   │   ├── Dashboard.jsx
    │   │   ├── Projects.jsx
    │   │   ├── ProjectBoard.jsx   # Kanban board
    │   │   ├── ProjectSettings.jsx
    │   │   ├── NewProject.jsx
    │   │   ├── NewTask.jsx
    │   │   ├── EditTask.jsx
    │   │   ├── AdminUsers.jsx
    │   │   └── NotFound.jsx
    │   ├── App.jsx            # Router setup
    │   ├── main.jsx           # React entry point
    │   └── index.css          # Premium dark-mode design system
    ├── index.html
    ├── vite.config.js
    └── package.json
```

---

## 🚀 Getting Started

### Prerequisites
- **Node.js** v18+ — [Download](https://nodejs.org)
- **MongoDB** running locally on port `27017` — [Download](https://www.mongodb.com/try/download/community)
- **Git** (optional)

### 1. Clone / Download the project

```bash
# If using git
git clone <repo-url>
cd assign

# Or just open the assign/ folder
```

### 2. Setup & Start the Backend

```bash
cd backend
npm install
npm run dev
```

> Backend starts at **http://localhost:5000**  
> You should see: `💾 MongoDB connected... 🚀 Server running @ http://localhost:5000`

### 3. Setup & Start the Frontend

Open a **new terminal**:

```bash
cd frontend
npm install
npm run dev
```

> Frontend starts at **http://localhost:5173**

### 4. Open the App

Go to **http://localhost:5173** in your browser.

---

## 🔐 Default Admin Account

Register with this email to automatically get **Admin** role:

```
Email:    admin@gmail.com
Password: (choose any, min 6 chars)
```

> This is configured in `backend/.env` via `ADMIN_EMAIL=admin@gmail.com`

---

## ⚙️ Environment Variables

The backend uses `backend/.env`:

```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017
DB_NAME=task_manager_mern
JWT_SECRET=super_secret_jwt_key_taskflow_2024_change_in_prod
JWT_EXPIRES_IN=7d
ADMIN_EMAIL=admin@gmail.com
```

> ⚠️ **Change `JWT_SECRET` before deploying to production!**

---

## 📡 API Reference

### Auth — `/api/auth`
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/register` | — | Register new user |
| POST | `/login` | — | Login, returns JWT |
| GET | `/me` | ✅ | Get current user |

### Projects — `/api/projects`
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/` | ✅ | List user's projects |
| POST | `/` | ✅ | Create project |
| GET | `/:id` | ✅ Member | Get project + tasks |
| PUT | `/:id` | ✅ Admin | Update project |
| DELETE | `/:id` | ✅ Admin | Delete project + tasks |
| POST | `/:id/members` | ✅ Admin | Add member |
| DELETE | `/:id/members/:userId` | ✅ Admin | Remove member |

### Tasks — `/api/projects/:projectId/tasks`
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/` | ✅ Member | List tasks |
| POST | `/` | ✅ Admin | Create task |
| PUT | `/:id` | ✅ Member* | Update task |
| PATCH | `/:id/status` | ✅ Member* | Quick status update |
| DELETE | `/:id` | ✅ Admin | Delete task |

> *Members can only update tasks assigned to them

### Dashboard — `/api/dashboard`
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/` | ✅ | Get stats, tasks, projects |

### Admin — `/api/admin`
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/users` | ✅ Admin | List all users |
| PUT | `/users/:id/role` | ✅ Admin | Change user role |
| DELETE | `/users/:id` | ✅ Admin | Delete user |

---

## 🔑 Role-Based Access

### Global Roles (User model)
- **`ADMIN`** — Full access to everything, sees all projects, manages users
- **`MEMBER`** — Can create projects, sees only their own projects

### Project Roles (per-project)
- **`admin`** — Can create/delete tasks, add/remove members, edit project
- **`member`** — Can view board, update status of assigned tasks

> When you create a project, you automatically become its Project Admin.

---

## 🗄️ Database Schema

### User
```js
{ name, email, password (hashed), role: 'ADMIN'|'MEMBER', createdAt, updatedAt }
```

### Project
```js
{
  name, description,
  createdBy: ObjectId(User),
  members: [{ user: ObjectId(User), role: 'admin'|'member' }],
  createdAt, updatedAt
}
```

### Task
```js
{
  title, description,
  project: ObjectId(Project),
  assignedTo: ObjectId(User),
  createdBy: ObjectId(User),
  status: 'todo'|'in-progress'|'done',
  priority: 'low'|'medium'|'high',
  dueDate: Date,
  isOverdue: Virtual Boolean,
  createdAt, updatedAt
}
```

---

## 🖥️ Available Scripts

### Backend
```bash
npm run dev     # Start with nodemon (auto-reload)
npm start       # Start without nodemon
```

### Frontend
```bash
npm run dev     # Start Vite dev server (http://localhost:5173)
npm run build   # Build for production
npm run preview # Preview production build
```

---

## 🌐 Deployment Notes

1. **Backend** — Deploy to Railway, Render, or any Node.js host
2. **Frontend** — Deploy to Vercel, Netlify, or serve the `dist/` folder
3. Update `.env` with your **MongoDB Atlas** URI and a strong `JWT_SECRET`
4. Update the Vite proxy or set `VITE_API_URL` for production API endpoint

---

## 👤 Author

Built as a full-stack MERN assignment demonstrating:
- RESTful API design
- JWT authentication & authorization
- MongoDB schema design with relationships
- React SPA with protected routing
- Role-based access control (RBAC)
- Responsive Kanban UI with real-time status updates
