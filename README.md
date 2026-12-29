# Full-Stack Assignment Tracker

A full-stack web application for tracking coursework assignments, built with a **React + Vite** frontend and a **Flask + SQLite** REST API backend.

## Features

- Full CRUD support for assignments (`title`, `dueDate`, `status`)
- Parameterized SQLite queries with schema `CHECK` constraints (`Not Started`, `In Progress`, `Completed`)
- Server-side input validation (non-empty title, `YYYY-MM-DD` due date, allowed status values) and structured JSON error responses
- Modular React frontend with status filtering, due-date sorting, create/edit forms, and loading/error state handling

## Tech Stack

- **Frontend:** React 19, Vite, JavaScript, CSS (`client/`)
- **Backend:** Python, Flask, Flask-CORS, SQLite (`server/`)

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/health` | Health check |
| `GET` | `/api/assignments` | List all assignments |
| `GET` | `/api/assignments/:id` | Get a single assignment |
| `POST` | `/api/assignments` | Create a new assignment |
| `PUT` | `/api/assignments/:id` | Update an existing assignment |
| `DELETE` | `/api/assignments/:id` | Delete an assignment |

## Getting Started

### Backend (`server/`)

```bash
cd server
pip install -r requirements.txt
# Initialize the SQLite database if needed:
sqlite3 instance/app.db < schema.sql
python app.py
```

### Frontend (`client/`)

```bash
cd client
npm install
npm run dev
```

## Project Structure

```text
.
├── client/          # React + Vite frontend
│   └── src/
│       ├── API/     # API fetch helpers
│       └── components/
└── server/          # Flask REST API & SQLite schema
    ├── app.py
    ├── requirements.txt
    └── schema.sql
```
