# Django Implementation Project

A Django learning project for Python development and web application building.

## Project Overview

This is a Django 4.2 project set up with best practices for development, testing, and deployment. It includes essential packages for building robust web applications.

## Prerequisites

- Python 3.8+
- pip (Python package manager)
- Virtual environment support

## Installation

### 1. Clone the Repository
```bash
git clone <repository-url>
cd Django-implementation
```

### 2. Create Virtual Environment
```bash
python3 -m venv venv
```

### 3. Activate Virtual Environment

**On Linux/macOS:**
```bash
source venv/bin/activate
```

**On Windows:**
```bash
venv\Scripts\activate
```

### 4. Install Dependencies
```bash
pip install -r requirements.txt
```

## Project Setup

### 1. Apply Migrations
```bash
python manage.py migrate
```

### 2. Create Superuser (Admin Account)
```bash
python manage.py createsuperuser
```

Follow the prompts to create your admin account:
- Username
- Email
- Password (enter twice)

### 3. Run Development Server
```bash
python manage.py runserver
```

The server will start at `http://127.0.0.1:8000/`

## Accessing the Application

- **Home Page:** http://127.0.0.1:8000/
- **Admin Panel:** http://127.0.0.1:8000/admin/

## Project Structure

```
Django-implementation/
├── config/                 # Project configuration
│   ├── settings.py        # Django settings
│   ├── urls.py            # URL routing
│   ├── asgi.py            # ASGI configuration
│   └── wsgi.py            # WSGI configuration
├── manage.py              # Django management script
├── requirements.txt       # Project dependencies
├── db.sqlite3             # SQLite database (local development)
├── .gitignore             # Git ignore rules
└── venv/                  # Virtual environment
```

## Dependencies

### Core Framework
- **Django 4.2.0** - Web framework
- **Django REST Framework 3.14.0** - REST API development
- **django-cors-headers 4.0.0** - CORS handling

### Utilities
- **python-dotenv 1.0.0** - Environment variable management
- **Pillow 10.0.0** - Image processing
- **requests 2.31.0** - HTTP library

### Development Tools
- **pytest 7.3.1** - Testing framework
- **pytest-django 4.5.2** - Django testing utilities
- **black 23.3.0** - Code formatter
- **flake8 6.0.0** - Linting tool

## Common Commands

### Create a New App
```bash
python manage.py startapp <app_name>
```

### Make Migrations
```bash
python manage.py makemigrations
```

### Apply Migrations
```bash
python manage.py migrate
```

### Run Tests
```bash
pytest
```

### Format Code with Black
```bash
black .
```

### Check Code Style with Flake8
```bash
flake8 .
```

### Create Superuser
```bash
python manage.py createsuperuser
```

### Access Django Shell
```bash
python manage.py shell
```

To switch to PostgreSQL or another database, update the `DATABASES` configuration in `config/settings.py`.

## Environment Variables

Create a `.env` file in the project root for environment-specific settings:

```
DEBUG=True
SECRET_KEY=your-secret-key-here
ALLOWED_HOSTS=localhost,127.0.0.1
```

**Note:** The `.env` file is in `.gitignore` and won't be pushed to GitHub.

## Development Workflow

1. **Create a new app:**
   ```bash
   python manage.py startapp myapp
   ```

2. **Create models** in `myapp/models.py`

3. **Create migrations:**
   ```bash
   python manage.py makemigrations
   ```

4. **Apply migrations:**
   ```bash
   python manage.py migrate
   ```

5. **Register models in admin** (`myapp/admin.py`)

6. **Create views and URLs**

7. **Test your code:**
   ```bash
   pytest
   ```

## Useful Resources

- [Django Documentation](https://docs.djangoproject.com/)
- [Django REST Framework](https://www.django-rest-framework.org/)
- [Django Best Practices](https://docs.djangoproject.com/en/4.2/intro/overview/)

## Troubleshooting

### Virtual Environment Not Activating
Make sure you're in the project directory and run the activation command for your OS.

### Database Errors
Run migrations: `python manage.py migrate`

### Port Already in Use
Run on a different port: `python manage.py runserver 8001`

## License

This project is for learning purposes.

## Author

Created for Django and Python learning.
