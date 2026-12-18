# Employee Management REST API with JWT Authentication

A production-ready RESTful API for managing employee records with secure JWT-based authentication. Built with Django and Django REST Framework.

## 🚀 Features

- **JWT Authentication** — Secure login with access & refresh tokens
- **Employee CRUD** — Create, Read, Update, Delete employee records
- **Token Refresh** — Automatic access token renewal using refresh token
- **Protected Endpoints** — Bearer token required for all employee operations
- **Input Validation** — Proper validation for employee data
- **Clean Error Handling** — Consistent API error responses
- **Pagination** — (if implemented) Page-wise employee listing
- **Search & Filter** — (if implemented) Search employees by name/department

## 🛠️ Tech Stack / Skills

| Category | Technology |
|---|---|
| Language | Python 3.x |
| Framework | Django, Django REST Framework |
| Authentication | Simple JWT (djangorestframework-simplejwt) |
| Database | SQLite (Development) |
| API Testing | Postman |
| Version Control | Git & GitHub |

## 📋 API Endpoints

### Authentication
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/token/` | Login — returns access & refresh token |
| POST | `/api/token/refresh/` | Refresh — returns new access token |

### Employee Management
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/employee/` | List all employees |
| POST | `/api/employee/` | Create a new employee |
| GET | `/api/employee/<id>/` | Get single employee detail |
| PUT | `/api/employee/<id>/` | Update employee (full) |
| PATCH | `/api/employee/<id>/` | Update employee (partial) |
| DELETE | `/api/employee/<id>/` | Delete employee |

## ⚙️ Setup & Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/anissaini-dev/employee-management-api.git
   cd employee-management-api
