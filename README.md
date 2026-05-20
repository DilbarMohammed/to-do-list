# Django To-Do List API

A backend-only Django REST Framework API for managing tasks.

## Features

- `Task` model with `title`, `description`, `completed`, `created_at`, and `updated_at`
- CRUD API using Django REST Framework `ViewSet` and `DefaultRouter`
- SQLite database

## Project structure

- `manage.py` — project entrypoint
- `todo_api/` — Django project settings and URL config
- `tasks/` — app containing models, serializers, views, and router

## Setup

1. Create and activate a Python virtual environment:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

2. Install dependencies:

   ```powershell
   pip install -r requirements.txt
   ```

3. Apply migrations:

   ```powershell
   python manage.py migrate
   ```

4. Run the development server:

   ```powershell
   python manage.py runserver
   ```

## API Endpoints

- `GET /api/tasks/` — list tasks
- `POST /api/tasks/` — create task
- `GET /api/tasks/{id}/` — retrieve task
- `PUT /api/tasks/{id}/` — update task
- `PATCH /api/tasks/{id}/` — partial update
- `DELETE /api/tasks/{id}/` — delete task

## Example payload

```json
{
  "title": "Buy groceries",
  "description": "Milk, eggs, bread",
  "completed": false
}
```
