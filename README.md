# Django To-Do List Backend API

Build a clean, modern, and professional full-stack To-Do List web application using **Python Django only for the backend**.

The frontend will already exist separately, so this project focuses entirely on creating a powerful, production-ready backend API and database system.

## Requirements

### Core Technologies

- **Django + Django REST Framework**
- **SQLite** for development
- Clean architecture and professional folder structure
- Secure REST API backend
- Proper serializers, models, views, URL routing, and settings organization
- Environment variables with `.env`
- CORS enabled for frontend integration
- **JWT authentication** using `djangorestframework-simplejwt`

### Authentication Features

- User registration
- User login
- User logout
- Token refresh
- Protected routes
- Users can only access their own tasks

### To-Do System Features

- Create task
- Edit/update task
- Delete task
- Mark task as completed/incomplete
- Task fields: title, description, due date, priority, and timestamps

### Advanced Filtering & Search

- Filter by completion status (completed/pending)
- Filter by priority level
- Filter by due date
- Search tasks by title
- Sort by newest, oldest, due date, and priority
- Pagination support
- Full input validation

## Technical Stack

- **Backend Framework**: Django + Django REST Framework
- **Database**: SQLite (development)
- **Authentication**: JWT (djangorestframework-simplejwt)
- **API Structure**: Class-based views or ViewSets with DRF routers
- **Architecture**: Clean, modular, and scalable for production use

## Project Structure

```
todo_api/
├── manage.py
├── requirements.txt
├── .env.example
├── README.md
├── todo_api/
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── __init__.py
├── tasks/
│   ├── models.py
│   ├── serializers.py
│   ├── views.py
│   ├── urls.py
│   ├── permissions.py
│   ├── filters.py
│   ├── pagination.py
│   └── __init__.py
├── users/
│   ├── models.py
│   ├── serializers.py
│   ├── views.py
│   ├── urls.py
│   └── __init__.py
└── utils/
    ├── response.py
    ├── validators.py
    └── __init__.py
```

## Setup Instructions

### 1. Create and Activate Virtual Environment

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Create Environment File

```bash
cp .env.example .env
```

Configure your `.env` file with:
```
DEBUG=True
SECRET_KEY=your-secret-key-here
ALLOWED_HOSTS=localhost,127.0.0.1
DATABASE_URL=sqlite:///db.sqlite3
CORS_ALLOWED_ORIGINS=http://localhost:3000,http://localhost:8000
```

### 4. Apply Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 5. Create Superuser (Optional)

```bash
python manage.py createsuperuser
```

### 6. Run Development Server

```bash
python manage.py runserver
```

The API will be available at `http://localhost:8000/api/`

## API Documentation

### Authentication Endpoints

```
POST   /api/auth/register/         - Register new user
POST   /api/auth/login/            - User login (returns access & refresh tokens)
POST   /api/auth/logout/           - User logout
POST   /api/auth/token/refresh/    - Refresh access token
GET    /api/auth/user/             - Get current user profile
```

### Task Management Endpoints

```
GET    /api/tasks/                 - List all user tasks (with filtering, searching, sorting)
POST   /api/tasks/                 - Create new task
GET    /api/tasks/{id}/            - Retrieve specific task
PUT    /api/tasks/{id}/            - Update task (full update)
PATCH  /api/tasks/{id}/            - Partial update task
DELETE /api/tasks/{id}/            - Delete task
```

### Query Parameters

**Filtering:**
```
/api/tasks/?status=completed
/api/tasks/?status=pending
/api/tasks/?priority=high
/api/tasks/?priority=medium
/api/tasks/?priority=low
/api/tasks/?due_date=2024-12-31
```

**Searching:**
```
/api/tasks/?search=buy%20groceries
```

**Sorting:**
```
/api/tasks/?ordering=-created_at        # Newest first
/api/tasks/?ordering=created_at         # Oldest first
/api/tasks/?ordering=due_date
/api/tasks/?ordering=-priority
```

**Pagination:**
```
/api/tasks/?page=1&page_size=10
```

## Example API Requests & Responses

### Register User

**Request:**
```bash
POST /api/auth/register/
Content-Type: application/json

{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "SecurePassword123!",
  "password_confirm": "SecurePassword123!"
}
```

**Response:**
```json
{
  "id": 1,
  "username": "john_doe",
  "email": "john@example.com",
  "message": "User registered successfully"
}
```

### Login User

**Request:**
```bash
POST /api/auth/login/
Content-Type: application/json

{
  "username": "john_doe",
  "password": "SecurePassword123!"
}
```

**Response:**
```json
{
  "access": "eyJ0eXAiOiJKV1QiLCJhbGc...",
  "refresh": "eyJ0eXAiOiJKV1QiLCJhbGc...",
  "user": {
    "id": 1,
    "username": "john_doe",
    "email": "john@example.com"
  }
}
```

### Create Task

**Request:**
```bash
POST /api/tasks/
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "title": "Buy groceries",
  "description": "Milk, eggs, bread, butter",
  "priority": "high",
  "due_date": "2024-06-30",
  "completed": false
}
```

**Response:**
```json
{
  "id": 1,
  "title": "Buy groceries",
  "description": "Milk, eggs, bread, butter",
  "priority": "high",
  "due_date": "2024-06-30",
  "completed": false,
  "created_at": "2024-05-20T10:30:00Z",
  "updated_at": "2024-05-20T10:30:00Z"
}
```

### Update Task

**Request:**
```bash
PATCH /api/tasks/1/
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "completed": true
}
```

**Response:**
```json
{
  "id": 1,
  "title": "Buy groceries",
  "description": "Milk, eggs, bread, butter",
  "priority": "high",
  "due_date": "2024-06-30",
  "completed": true,
  "created_at": "2024-05-20T10:30:00Z",
  "updated_at": "2024-05-20T11:45:00Z"
}
```

### List Tasks with Filters

**Request:**
```bash
GET /api/tasks/?status=pending&priority=high&ordering=-due_date&page=1
Authorization: Bearer <access_token>
```

**Response:**
```json
{
  "count": 25,
  "next": "http://localhost:8000/api/tasks/?page=2",
  "previous": null,
  "results": [
    {
      "id": 5,
      "title": "Complete project",
      "description": "Finish the Django backend",
      "priority": "high",
      "due_date": "2024-06-15",
      "completed": false,
      "created_at": "2024-05-20T09:00:00Z",
      "updated_at": "2024-05-20T09:00:00Z"
    }
  ]
}
```

## Key Implementation Details

### Permissions & Authentication

- All endpoints require JWT authentication except `/auth/register/` and `/auth/login/`
- Users can only access and modify their own tasks
- Custom permission classes for task ownership validation

### API Response Consistency

- Standardized JSON response format for all endpoints
- Consistent HTTP status codes:
  - `200 OK` — Successful GET/PUT/PATCH
  - `201 Created` — Successful POST
  - `204 No Content` — Successful DELETE
  - `400 Bad Request` — Validation errors
  - `401 Unauthorized` — Missing or invalid token
  - `403 Forbidden` — User doesn't own resource
  - `404 Not Found` — Resource doesn't exist
  - `500 Internal Server Error` — Server errors

### Input Validation

- Required fields: title (min 1, max 255 characters)
- Optional fields: description (max 2000 characters)
- Priority: must be one of [low, medium, high]
- Due date: must be ISO 8601 format (YYYY-MM-DD)
- Email validation on user registration
- Password strength requirements (min 8 characters)

### Code Quality Standards

- **Modular design**: Separate concerns (models, serializers, views, permissions)
- **Reusable utilities**: Common functions extracted to utils
- **Clean code practices**: PEP 8 compliant, meaningful naming
- **Scalability**: Ready for production environment
- **Maintainability**: Well-documented, easy to extend
- **Security**: Input validation, secure authentication, CORS configuration

## Postman Collection

A Postman collection is available for easy API testing. Import `postman_collection.json` into Postman to test all endpoints.

## Environment Configuration

### Required Environment Variables

```
DEBUG=True
SECRET_KEY=django-insecure-your-secret-key-here
ALLOWED_HOSTS=localhost,127.0.0.1
DATABASE_URL=sqlite:///db.sqlite3
CORS_ALLOWED_ORIGINS=http://localhost:3000,http://localhost:8000
JWT_ALGORITHM=HS256
```

## Development Best Practices

- Always use virtual environment
- Keep `.env` file out of version control
- Run tests before committing
- Use meaningful commit messages
- Follow DRY (Don't Repeat Yourself) principle
- Keep models focused on business logic
- Use serializers for data validation and transformation
- Implement proper error handling

## Frontend Integration

This backend is designed to work seamlessly with any frontend framework (React, Vue, Angular, etc.). The frontend should:

- Store JWT tokens securely (HttpOnly cookies recommended)
- Include `Authorization: Bearer <token>` header in requests
- Handle CORS preflight requests
- Implement proper error handling for API responses
- Use the provided API endpoints for all task operations

## Deployment Considerations

- Use environment-specific settings
- Configure proper ALLOWED_HOSTS for production
- Enable DEBUG=False in production
- Use a production database (PostgreSQL recommended)
- Implement proper logging and monitoring
- Use Django security middleware
- Enable HTTPS in production
- Set secure cookies and CSRF protection

## Dependencies

See `requirements.txt` for the complete list of dependencies including:
- Django
- Django REST Framework
- djangorestframework-simplejwt
- django-cors-headers
- python-decouple (for .env support)
- And others as needed

## License

MIT License
