# Task Manager

A full-stack task management web application with a Django REST API backend and a React frontend. Users can create, view, update, and delete tasks with a clean multi-page UI.

---

## Tech Stack

### Backend
| Technology | Version |
|---|---|
| Python | 3.10 |
| Django | 5.2.11 |
| Django REST Framework | 3.16.1 |
| django-cors-headers | 4.9.0 |
| Database | SQLite |

### Frontend
| Technology | Version |
|---|---|
| Node.js | 24.x |
| React | 19.2 |
| React Router | 7.13 |
| Vite | 7.3 |

---

## Project Structure

```
wayne1/
├── backend/                    # Django project
│   ├── manage.py
│   ├── db.sqlite3              # SQLite database (auto-created on migrate)
│   ├── venv/                   # Python virtual environment
│   ├── project/                # Django app
│   │   ├── models.py           # Task model
│   │   ├── serializers.py      # Input validation + JSON shape
│   │   ├── views.py            # APIView classes for each endpoint
│   │   ├── urls.py             # App-level URL patterns
│   │   └── migrations/         # Database migrations
│   └── taskmanager/            # Django project config
│       ├── settings.py         # Settings (DB, DRF, CORS)
│       └── urls.py             # Root URL config
└── frontend/                   # React + Vite app
    └── src/
        ├── api/
        │   └── tasks.js        # All fetch() API calls
        ├── components/
        │   ├── Navbar.jsx      # Sticky navigation bar
        │   ├── TaskForm.jsx    # Shared create / edit form
        │   ├── TaskItem.jsx    # Single task card (clickable link)
        │   └── TaskList.jsx    # Task list wrapper
        └── pages/
            ├── HomePage.jsx        # Lists all tasks
            ├── CreateTaskPage.jsx  # Create task form
            └── TaskDetailPage.jsx  # Task detail + edit + delete
```

---

## Setup Instructions

### Prerequisites

- Python 3.10+
- Node.js 18+ and npm 9+

### Backend Setup

```bash
cd backend

# Create and activate a virtual environment
python3 -m venv venv
source venv/bin/activate          # On Windows: venv\Scripts\activate

# Install Python dependencies
pip install -r requirements.txt

# Apply database migrations
python manage.py migrate
```

### Frontend Setup

```bash
cd frontend

# Install Node dependencies
npm install
```

---

## Running the Application

Both servers must run simultaneously in **separate terminals**.

### Terminal 1 — Backend

```bash
cd backend
source venv/bin/activate          # On Windows: venv\Scripts\activate
python manage.py runserver
```

Runs at: **http://localhost:8000**

### Terminal 2 — Frontend

```bash
cd frontend
npm run dev
```

Runs at: **http://localhost:5173**

Open **http://localhost:5173** in your browser to use the app.

---

## API Reference

Base URL: `http://localhost:8000/api`

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/tasks/` | List all tasks |
| `POST` | `/tasks/` | Create a new task |
| `GET` | `/tasks/{id}/` | Get a single task |
| `PUT` | `/tasks/{id}/` | Update a task (full replace) |
| `DELETE` | `/tasks/{id}/` | Delete a task |

### Task object

```json
{
  "id": 1,
  "title": "Buy milk",
  "description": "From the corner shop",
  "status": "pending",
  "create_date": "2026-02-27T10:00:00Z",
  "due_date": "2026-03-01T09:00:00Z"
}
```

**Status values:** `pending` · `in_progress` · `completed`

### HTTP status codes

| Scenario | Code |
|---|---|
| Successful read / update / delete | `200 OK` |
| Task created | `201 Created` |
| Validation failed | `400 Bad Request` |
| Task not found | `404 Not Found` |

---

## Database

SQLite is used — no database server setup required. The file `backend/db.sqlite3` is created automatically when you run `python manage.py migrate`.

### Task table schema

| Column | Type | Notes |
|---|---|---|
| `id` | INTEGER (PK) | Auto-incremented |
| `title` | VARCHAR(255) | Required |
| `description` | TEXT | Optional, defaults to `""` |
| `status` | VARCHAR(20) | `pending` / `in_progress` / `completed`, indexed |
| `create_date` | DATETIME | Set automatically on creation, not editable |
| `due_date` | DATETIME | Optional |

An index is applied to `status` for efficient filtering by task state.

---

## Frontend Pages

| Route | Page | Description |
|---|---|---|
| `/` | Home | Lists all tasks; each card links to the detail page |
| `/tasks/new` | Create Task | Create-only form; no edit or delete controls |
| `/tasks/:id` | Task Detail | Full task view with Edit (auto-fills form) and Delete (confirmation prompt) |

---

## Admin Panel

Django's built-in admin is available at **http://localhost:8000/admin**.

Create a superuser to access it:

```bash
cd backend
source venv/bin/activate
python manage.py createsuperuser
```

---

## Notes

- All API responses are JSON — the browsable HTML renderer is disabled.
- CORS is configured to allow requests from `http://localhost:5173` (the Vite dev server).
- Tasks are ordered newest-first by default.
- `create_date` is read-only and set automatically by the server.
