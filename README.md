# Django Blog Application

A full-featured blog application built with Django and Django REST Framework. Users can create, read, update, and delete blog posts, leave comments, and manage their profiles.

## Features

- **User Authentication**: Register, login, and password reset functionality via email
- **Blog Posts**: Create, edit, and delete blog posts with rich content
- **Comments**: Users can comment on blog posts
- **Search**: Search blog posts by title or content
- **Responsive Design**: Bootstrap-based responsive UI
- **REST API**: RESTful API endpoints for posts, users, and comments
- **Admin Panel**: Django admin interface for managing content
- **Static File Management**: WhiteNoise for efficient static file serving
- **Email Support**: Password reset emails via SMTP

## Tech Stack

- **Backend**: Django 6.0.1
- **Database**: SQLite
- **API**: Django REST Framework
- **Frontend**: Bootstrap 5, HTML, CSS, JavaScript
- **Static Files**: WhiteNoise
- **Environment**: Python 3.13+

## Prerequisites

- Python 3.13 or higher
- pip (Python package manager)
- Virtual environment (recommended)

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd blog
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   ```

3. **Activate the virtual environment**
   
   **Windows:**
   ```bash
   venv\Scripts\activate
   ```
   
   **macOS/Linux:**
   ```bash
   source venv/bin/activate
   ```

4. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

## Configuration

1. **Create a `.env` file** in the project root with the following variables:
   ```
   SECRET_KEY=your-secret-key-here
   DEBUG=True
   ALLOWED_HOSTS=localhost,127.0.0.1
   CSRF_TRUSTED_ORIGINS=https://*.railway.app
   
   # Email Configuration (for password reset)
   EMAIL_HOST=smtp.gmail.com
   EMAIL_PORT=587
   EMAIL_USE_SSL=False
   EMAIL_HOST_USER=your-email@gmail.com
   EMAIL_HOST_PASSWORD=your-app-password
   
   # Database (optional, defaults to SQLite)
   DATABASE_URL=sqlite:///db.sqlite3
   ```

2. **Run migrations**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

3. **Create a superuser** (admin account)
   ```bash
   python manage.py createsuperuser
   ```

4. **Collect static files**
   ```bash
   python manage.py collectstatic --noinput
   ```

## Running the Application

### Development Server

```bash
python manage.py runserver
```

Access the application at `http://localhost:8000`

## Project Structure

```
blog/
├── authentication/      # User authentication app
│   ├── models.py       # PasswordReset model
│   ├── views.py        # Login, register, password reset views
│   └── urls.py
├── posts/              # Blog posts app
│   ├── models.py       # Post model
│   ├── views.py
│   ├── serializer.py   # REST API serializers
│   └── api_urls.py
├── comments/           # Comments app
│   ├── models.py       # Comment model
│   ├── views.py
│   ├── serializer.py
│   └── api_urls.py
├── users/              # User profiles app
│   ├── models.py
│   ├── views.py
│   ├── serializer.py
│   └── api_urls.py
├── core/               # Project configuration
│   ├── settings.py     # Django settings
│   ├── urls.py         # Main URL configuration
│   ├── wsgi.py
│   └── asgi.py
├── templates/          # HTML templates
├── static/             # CSS, JavaScript, images
├── media/              # User-uploaded files
├── manage.py           # Django management script
└── README.md
```

## API Endpoints

Available API endpoints (when configured):

- **Posts**: `/api/posts/`
- **Comments**: `/api/comments/`
- **Users**: `/api/users/`

## Key Functionalities

### User Authentication
- User registration with email validation
- Login and logout
- Password reset via email link (10-minute expiration)

### Blog Management
- Create, read, update, delete posts
- Search posts by keyword
- Pagination for post listings

### Comments
- Add comments to posts
- View all comments on a post

### Admin
- Manage users, posts, comments from Django admin (`/admin/`)
- View and manage password reset requests

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `SECRET_KEY` | Django secret key (keep secret!) | Required |
| `DEBUG` | Enable debug mode | `True` |
| `ALLOWED_HOSTS` | Allowed domains | `*` |
| `DATABASE_URL` | Database connection string | SQLite |
| `EMAIL_HOST` | SMTP server address | - |
| `EMAIL_PORT` | SMTP port | - |
| `EMAIL_HOST_USER` | Email account for sending | - |
| `EMAIL_HOST_PASSWORD` | Email password/app password | - |

## Troubleshooting

### Missing dependencies
```bash
pip install python-decouple django-dotenv whitenoise
```

### Database errors
Reset the database (loses data):
```bash
rm db.sqlite3
python manage.py migrate
python manage.py createsuperuser
```

### Static files not loading
```bash
python manage.py collectstatic --noinput
```

## Contributing

Feel free to fork and submit pull requests for improvements.

## License

This project is open source and available under the MIT License.

## Support

For issues and questions, please create an issue in the repository.
