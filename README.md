# Assignment 7 - Identifying APIs for To-Do List App

## Overview
This assignment focuses on planning and documenting the RESTful APIs needed for a To-Do List application built with React.js. The goal is to identify all necessary endpoints before actual backend implementation begins.

##  Main Deliverable
The complete API documentation is in the Google Doc linked below. It covers all endpoints with full request/response examples, error handling, ID generation strategy, and workflow explanation.

 **[View Full API Documentation](https://docs.google.com/document/d/1HvZzCqj5tPngNIufyRZcO8j1CNA3RP3k41ceMH19i9Q/edit?usp=sharing)**

---

##  APIs Identified
 Method         Endpoint                Description 
  POST        /api/v1/tasks        Create a new task 
  GET        /api/v1/tasks        Fetch all tasks 
  GET        /api/v1/tasks/:id    Fetch a single task 
  PATCH      /api/v1/tasks/:id      Update a task 
  DELETE     /api/v1/tasks/:id      Delete a task 


##  How These APIs Cover CRUD

- **Create** → `POST /api/v1/tasks` — user submits the task form, server saves it and returns the created task with a unique ID

- **Read** → `GET /api/v1/tasks` and `GET /api/v1/tasks/:id` — app loads all tasks on startup, and fetches individual task details when needed

- **Update** → `PATCH /api/v1/tasks/:id` — user marks a task complete or edits its fields; only changed fields are sent

- **Delete** → `DELETE /api/v1/tasks/:id` — user clicks the trash button, server removes the task permanently


##  Key Design Decisions

- **UUID v4 for IDs** — server generates unique IDs for every task to avoid collisions and prevent ID guessing

- **PATCH over PUT** — only the changed fields are sent in update requests, not the full task object

- **Consistent error format** — all errors return `{ error, statusCode, message, details }` so the frontend can handle them uniformly

- **Query parameters for filtering** — `GET /api/v1/tasks` supports `?isCompleted=`, `?priority=`, `?page=`, and `?search=` for flexible data fetching


### Data Model

Each task object contains:
- `id`: unique identifier
- `title`: task description
- `completed`: task status
- `createdAt`: ISO timestamp


##  Potential Challenges

- Keeping UI and server state in sync (solved with optimistic updates)
- Preventing duplicate requests from fast button clicks
- Input validation to block empty or malicious data
- Pagination for large task lists
- Authentication to ensure users only access their own tasks



##  Tech Stack
- Frontend: React.js
- API Style: RESTful
- Data Format: JSON
- ID Strategy: UUID v4

## Development

1. Install dependencies: `npm install`
2. Start dev server: `npm run dev`

The server runs on port 3000.
