# Library Management System

A comprehensive Django-based library management system demonstrating web application concepts including CRUD operations, authentication, middleware, and session handling.

## Features

- **Book Management**: Create, read, update, and delete books
- **Category System**: Organize books by categories
- **User Authentication**: Registration, login, and logout functionality
- **Borrow/Return System**: Track book borrowing and returns
- **Search Functionality**: Search books by title, author, or category
- **Activity Logging**: Middleware-based request/response logging
- **Security Middleware**: Custom security headers and request filtering
- **Session Management**: Visit counter and session-based features
- **API Endpoint**: JSON API for books

## Technologies Used

- **Framework**: Django >= 4.2
- **Database**: SQLite (Relational DB)
- **Authentication**: Django Auth System
- **Frontend**: HTML, CSS (Bootstrap-ready templates)

## Installation

1. Clone the repository:
```bash
git clone https://github.com/Abhaya-Shresthaa/library-management-system.git
cd library-management-system
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Run migrations:
```bash
python manage.py migrate
```

4. (Optional) Seed sample data:
```bash
python manage.py seed_data
```

5. Create a superuser:
```bash
python manage.py createsuperuser
```

6. Run the development server:
```bash
python manage.py runserver
```

7. Access the application at `http://127.0.0.1:8000/`

## Project Structure

```
library-management-system/
├── library/                    # Main application
│   ├── models.py              # Database models (Book, Category, BorrowRecord, ActivityLog)
│   ├── views.py               # View functions (CRUD, auth, API)
│   ├── urls.py                # URL routing
│   ├── forms.py               # Form definitions
│   ├── admin.py               # Admin configuration
│   ├── middleware.py          # Custom middleware
│   ├── templates/library/     # HTML templates
│   └── management/commands/   # Custom management commands
├── library_project/           # Project settings
│   ├── settings.py           # Django settings
│   ├── urls.py               # Root URL configuration
│   └── wsgi.py               # WSGI configuration
├── manage.py                  # Django management script
└── requirements.txt           # Project dependencies
```

## Key Concepts Demonstrated

### Request & Response Handling
- GET/POST request processing
- Query parameters and form handling
- JSON responses (API endpoint)
- Template rendering

### CRUD Operations
- Create: Add new books and categories
- Read: List and detail views
- Update: Edit existing books
- Delete: Remove books with confirmation

### Authentication & Authorization
- User registration and login
- Session management
- `@login_required` decorator
- Cookie handling (remember me)

### Middleware
- Request/response logging
- Security headers
- Error handling
- Visit counter (session-based)

### Database & ORM
- Model definitions with relationships
- ForeignKey relationships
- Query optimization (select_related)
- Model managers and custom methods

## API Endpoints

- `GET /api/books/` - Returns JSON list of all books

## Admin Panel

Access the admin panel at `/admin/` with superuser credentials to manage:
- Books
- Categories
- Borrow Records
- Activity Logs

## License

This project is for educational purposes.

## Author

Abhaya Shrestha
- GitHub: [@Abhaya-Shresthaa](https://github.com/Abhaya-Shresthaa)
