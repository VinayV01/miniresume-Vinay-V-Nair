# Resume API

A Django REST API for managing candidate information and resumes. This application allows you to store, retrieve, filter, and search candidate data including their educational background, work experience, and resume files.

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Project Structure](#project-structure)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Installation &amp; Setup](#installation--setup)
- [Running the Application](#running-the-application)
- [API Endpoints](#api-endpoints)
- [Database Models](#database-models)
- [Filtering &amp; Search](#filtering--search)
- [File Upload](#file-upload)

## 🎯 Project Overview

Resume API is a backend service built with Django and Django REST Framework that provides a complete REST API for managing candidate information. It supports creating, reading, updating, and deleting candidate records, with advanced filtering and search capabilities.

## 📂 Project Structure

```
resume_api/
├── manage.py                 # Django management script
├── db.sqlite3               # SQLite database
├── candidates/              # Main application for candidate management
│   ├── migrations/          # Database migration files
│   ├── __init__.py
│   ├── admin.py            # Django admin configuration
│   ├── apps.py             # App configuration
│   ├── models.py           # Database models
│   ├── serializers.py      # DRF serializers
│   ├── views.py            # API views using ViewSets
│   └── tests.py            # Test cases
├── resume_api/              # Project configuration directory
│   ├── __init__.py
│   ├── settings.py         # Django settings
│   ├── urls.py             # URL routing configuration
│   ├── asgi.py             # ASGI configuration for deployment
│   └── wsgi.py             # WSGI configuration for deployment
└── media/
    └── resumes/            # Directory for uploaded resume files
```

## ✨ Features

- **Candidate Management**: Create, read, update, and delete candidate records
- **Resume Upload**: Upload and store candidate resume files
- **Advanced Filtering**: Filter candidates by:
  - Years of experience
  - Graduation year
- **Search Functionality**: Search candidates by skill set
- **RESTful API**: Full REST API implementation with standard HTTP methods
- **Pagination**: Pagination support for large datasets
- **Database**: SQLite database for data persistence

## 🛠 Technologies Used

- **Python 3.x**: Programming language
- **Django 5.2**: Web framework
- **Django REST Framework**: API framework for building REST APIs
- **django-filter**: Advanced filtering for API views
- **SQLite**: Database engine (default Django database)

## 📦 Installation & Setup

### Prerequisites

- Python 3.8 or higher
- pip (Python package manager)
- Virtual environment tool (venv or virtualenv)

### Step 1: Clone/Download the Project

Navigate to the project directory:

```bash
cd resume_api
```

### Step 2: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment:

**On Windows:**

```bash
venv\Scripts\activate
```

**On macOS/Linux:**

```bash
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install django djangorestframework django-filter
```

### Step 4: Apply Migrations

```bash
python manage.py migrate
```

This will create the SQLite database and apply all migrations.

### Step 5: Create a Superuser (Optional)

To access the Django admin panel:

```bash
python manage.py createsuperuser
```

Follow the prompts to create an admin account.

## 🚀 Running the Application

Start the development server:

```bash
python manage.py runserver
```

The API will be available at: `http://localhost:8000/api/`

Django Admin panel: `http://localhost:8000/admin/`

## 🔌 API Endpoints

### Base URL

```
http://localhost:8000/api/
```

### Candidate Endpoints

| Method | Endpoint              | Description                                   |
| ------ | --------------------- | --------------------------------------------- |
| GET    | `/candidates/`      | List all candidates with filtering and search |
| POST   | `/candidates/`      | Create a new candidate                        |
| GET    | `/candidates/{id}/` | Retrieve a specific candidate                 |
| PUT    | `/candidates/{id}/` | Update a candidate                            |
| PATCH  | `/candidates/{id}/` | Partially update a candidate                  |
| DELETE | `/candidates/{id}/` | Delete a candidate                            |

## 📊 Database Models

### Candidate Model

The `Candidate` model stores information about job candidates:

```python
class Candidate(models.Model):
    full_name              # CharField: Candidate's full name (max 200 chars)
    dob                    # DateField: Date of birth
    contact_number         # CharField: Phone number (max 15 chars)
    contact_address        # TextField: Residential address
    education              # CharField: Educational qualification (max 200 chars)
    graduation_year        # IntegerField: Year of graduation
    years_of_experience    # FloatField: Total years of work experience
    skill_set              # CharField: Comma-separated skills (max 300 chars)
    resume                 # FileField: Uploaded resume file (stored in media/resumes/)
```

## 🔍 Filtering & Search

The API supports advanced filtering and search capabilities:

### Filtering by Years of Experience

```
GET /api/candidates/?years_of_experience=5
```

### Filtering by Graduation Year

```
GET /api/candidates/?graduation_year=2020
```

### Multiple Filters

```
GET /api/candidates/?years_of_experience=3&graduation_year=2021
```

### Search by Skill Set

```
GET /api/candidates/?search=python
```

Combine filtering and search:

```
GET /api/candidates/?years_of_experience=2&search=javascript
```

## 📁 File Upload

### Resume Upload

Resume files are uploaded as part of the POST or PUT request. The files are stored in the `media/resumes/` directory.

**Example:**

```bash
curl -F "full_name=John Doe" \
     -F "dob=1995-05-15" \
     -F "contact_number=9876543210" \
     -F "contact_address=123 Main St" \
     -F "education=B.Tech in Computer Science" \
     -F "graduation_year=2018" \
     -F "years_of_experience=3.5" \
     -F "skill_set=Python,Django,JavaScript" \
     -F "resume=@/path/to/resume.pdf" \
     http://localhost:8000/api/candidates/
```

### Accessing Uploaded Resumes

```
http://localhost:8000/media/resumes/<filename>
```

## 📝 Example API Requests

### Create a Candidate

**Request:**

```bash
POST /api/candidates/

{
    "full_name": "Alice Johnson",
    "dob": "1996-08-20",
    "contact_number": "9876543210",
    "contact_address": "456 Oak Avenue, New York, NY",
    "education": "M.Tech in Information Technology",
    "graduation_year": 2020,
    "years_of_experience": 3.5,
    "skill_set": "Python, Django, REST APIs, PostgreSQL"
}
```

**Response:**

```json
{
  "id": 1,
  "full_name": "Alice Johnson",
  "dob": "1996-08-20",
  "contact_number": "9876543210",
  "contact_address": "456 Oak Avenue, New York, NY",
  "education": "M.Tech in Information Technology",
  "graduation_year": 2020,
  "years_of_experience": 3.5,
  "skill_set": "Python, Django, REST APIs, PostgreSQL",
  "resume": "/media/resumes/resume_alice.pdf"
}
```

### Get All Candidates

**Request:**

```bash
GET /api/candidates/
```

**Response:**

```json
{
    "count": 10,
    "next": "http://localhost:8000/api/candidates/?page=2",
    "previous": null,
    "results": [
        {
            "id": 1,
            "full_name": "Alice Johnson",
            ...
        }
    ]
}
```

### Update a Candidate

**Request:**

```bash
PUT /api/candidates/1/

{
    "years_of_experience": 4.5
}
```

## 🔐 Security Considerations

- Use environment variables for sensitive settings in production
- Enable HTTPS in production
- Configure CORS settings if serving a frontend from a different domain
- Implement authentication/authorization as needed
- Use a production database (PostgreSQL) instead of SQLite
- Set appropriate file upload size limits
- Validate and sanitize all user inputs

## 🌐 Deployment

For production deployment:

1. Set `DEBUG = False` in settings.py
2. Configure `ALLOWED_HOSTS` with your domain
3. Use a production database (PostgreSQL, MySQL)
4. Use a production server (Gunicorn, uWSGI)
5. Configure a reverse proxy (Nginx, Apache)
6. Set up SSL/TLS certificates
7. Use environment variables for sensitive configuration

## 📄 License

This project is open source and available under the MIT License.

## 👨‍💻 Author

Created as a resume management API project.

## 📞 Support

For issues or questions, please check the Django and Django REST Framework documentation:

- [Django Documentation](https://docs.djangoproject.com/)
- [Django REST Framework Documentation](https://www.django-rest-framework.org/)
