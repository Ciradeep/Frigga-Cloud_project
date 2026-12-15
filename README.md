# TaskFlow – Task Management System

TaskFlow is a full-stack MERN (MongoDB, Express.js, React, Node.js) task management application designed to help you organize, prioritize, and track your daily work from a clean, responsive dashboard.

---

## Features

- **Dashboard Overview**: Real-time summary of Total Tasks, Completed Tasks, Pending Tasks, and Task Completion Percentage with a visual progress bar.
- **Full Task Management (CRUD)**:
  - Create new tasks with a title, description, priority (`Low`, `Medium`, `High`), and due date.
  - Edit existing task details and status.
  - Toggle tasks between `Pending` and `Completed` with one click.
  - Delete tasks with a confirmation dialog to prevent accidental removal.
- **Search & Filtering**:
  - Search tasks by title in real time.
  - Filter by status (`All`, `Pending`, `Completed`).
  - Filter by priority (`All`, `Low`, `Medium`, `High`).
- **Responsive UI**: Clean sidebar navigation, mobile-friendly drawer, priority badges, overdue date indicators, and loading/error states.
- **Persistent Storage**: All tasks are stored in MongoDB Atlas using Mongoose with schema validation.

---

## Technology Stack

- **Frontend**: React, Vite, Axios, CSS3
- **Backend**: Node.js, Express.js
- **Database**: MongoDB Atlas, Mongoose
- **Environment & Security**: `dotenv`, `cors`, `.gitignore`

---

## Architecture

TaskFlow follows a clean client-server architecture:

1. **Frontend (`TaskFlow/frontend`)**: A React + Vite single-page application that manages UI state and communicates with the backend REST API via Axios (`src/api/taskApi.js`).
2. **Backend (`TaskFlow/backend`)**: An Express.js REST API server (`server.js`) that handles routing (`routes/taskRoutes.js`), business logic and validation (`controllers/taskController.js`), and database modeling (`models/Task.js`).
3. **Database**: MongoDB Atlas stores the `tasks` collection, connected via Mongoose (`config/db.js`) using the `MONGO_URI` environment variable.

---

## Folder Structure

```text
TaskFlow/
├── .env.example
├── .gitignore
├── README.md
├── backend/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   │   └── taskController.js
│   ├── models/
│   │   └── Task.js
│   ├── routes/
│   │   └── taskRoutes.js
│   ├── package.json
│   └── server.js
└── frontend/
    ├── index.html
    ├── package.json
    └── src/
        ├── api/
        │   └── taskApi.js
        ├── components/
        │   ├── ConfirmDialog.jsx
        │   ├── DashboardStats.jsx
        │   ├── FilterBar.jsx
        │   ├── Sidebar.jsx
        │   ├── TaskCard.jsx
        │   └── TaskModal.jsx
        ├── App.jsx
        ├── index.css
        └── main.jsx
```

---

## Installation Instructions

### 1. Clone or open the project
Navigate to the `TaskFlow` directory:
```bash
cd TaskFlow
```

### 2. Install Backend Dependencies
```bash
cd backend
npm install
```

### 3. Install Frontend Dependencies
```bash
cd ../frontend
npm install
```

### 4. Configure Environment Variables
Copy `.env.example` to `.env` inside `TaskFlow/` (or `TaskFlow/backend/`):
```bash
cp .env.example .env
```
Update `.env` with your MongoDB Atlas connection string:
```env
PORT=5000
CLIENT_URL=http://localhost:5173
MONGO_URI=mongodb+srv://<username>:<password>@<cluster-url>/taskflow?retryWrites=true&w=majority
```

> **Security Note:** Never commit your `.env` file or hardcode database credentials. `.env` is already listed in `.gitignore`.

---

## MongoDB Atlas Setup

1. Create a free account at [MongoDB Atlas](https://www.mongodb.com/atlas).
2. Create a new **Cluster** (the free M0 tier works great).
3. Under **Database Access**, create a database user with read/write permissions.
4. Under **Network Access**, add your current IP address (or `0.0.0.0/0` for development).
5. Click **Connect** → **Drivers**, copy the connection string, and paste it into your `.env` file as `MONGO_URI` (replacing `<username>` and `<password>`).

---

## How to Run Frontend and Backend

Open **two terminal windows**:

### Terminal 1 – Start the Backend Server
```bash
cd TaskFlow/backend
npm run dev
```
The API server will run at `http://localhost:5000`.

### Terminal 2 – Start the Frontend Dev Server
```bash
cd TaskFlow/frontend
npm run dev
```
The React app will run at `http://localhost:5173`.

---

## API Endpoint Documentation

Base URL: `http://localhost:5000/api`

| Method | Endpoint | Description | Request Body / Query |
| :--- | :--- | :--- | :--- |
| `GET` | `/health` | Health check | None |
| `GET` | `/tasks` | Get all tasks | Optional query: `?search=...&status=Pending\|Completed&priority=Low\|Medium\|High` |
| `GET` | `/tasks/:id` | Get a single task by ID | None |
| `POST` | `/tasks` | Create a new task | `{ "title": "string", "description": "string", "priority": "Low\|Medium\|High", "dueDate": "YYYY-MM-DD" }` |
| `PUT` | `/tasks/:id` | Update an existing task | Any of `{ title, description, priority, status, dueDate }` |
| `DELETE` | `/tasks/:id` | Delete a task | None |

---

## Screenshots

> Add screenshots of your running application here:
- **Dashboard & Task List**: `![Dashboard](./screenshots/dashboard.png)` *(placeholder)*
- **Create/Edit Task Modal**: `![Task Modal](./screenshots/task-modal.png)` *(placeholder)*
- **Mobile Responsive View**: `![Mobile View](./screenshots/mobile.png)` *(placeholder)*

---

## Testing Instructions

1. **Verify Backend Health**:
   Open `http://localhost:5000/api/health` in your browser or run:
   ```bash
   curl http://localhost:5000/api/health
   ```
2. **Verify Frontend Build**:
   ```bash
   cd TaskFlow/frontend
   npm run build
   ```
3. **Verify CRUD Operations in the UI**:
   - Click **+ New Task**, fill in a title, description, priority, and due date, and save.
   - Confirm the task appears in the grid and the **Total Tasks** / **Pending** counters update.
   - Click the circle button on a task card to toggle it to **Completed** and verify the **Completion Rate** updates.
   - Click the edit (✏️) button to modify a task, and the delete (🗑️) button to remove it.
   - Test the search bar and status/priority dropdowns.

---

## AI-Assisted Development Experience

*(Reflect on your experience using AI coding tools during this project—what worked well, what you learned, and how you verified the generated code.)*

### Examples of How Code0 Assisted Development

1. **Project Scaffolding & Architecture**:
   - *Placeholder:* Describe how Code0 helped structure the `TaskFlow/backend` and `TaskFlow/frontend` folders and set up Express + Vite.
2. **Mongoose Schema & REST API**:
   - *Placeholder:* Describe how Code0 assisted in writing `models/Task.js` and `controllers/taskController.js` with proper validation and error handling.
3. **Frontend Components & State Management**:
   - *Placeholder:* Describe how Code0 helped build reusable React components (`TaskCard`, `TaskModal`, `DashboardStats`) and connect them to Axios.
4. **Debugging & Verification**:
   - *Placeholder:* Describe a specific bug or configuration issue Code0 helped you diagnose or fix.
