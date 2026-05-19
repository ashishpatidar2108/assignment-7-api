# Task Management API

A robust RESTful API for managing tasks, built with Express and TypeScript.

## API Specification

All endpoints are prefixed with `/api`.

### Endpoints

 Method  Endpoint                Description 
 GET     `/tasks`               Retrieve all tasks 
 POST    `/tasks`               Create a new task 
 PATCH   `/tasks/:id`           Update an existing task 
 DELETE  `/tasks/:id`           Remove a task 

### Data Model

Each task object contains:
- `id`: unique identifier
- `title`: task description
- `completed`: task status
- `createdAt`: ISO timestamp

## Development

1. Install dependencies: `npm install`
2. Start dev server: `npm run dev`

The server runs on port 3000.
