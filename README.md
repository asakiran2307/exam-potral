# Hackathon Website - Local Development

This is a Flask-based web application that can run locally for development and testing.

## Prerequisites

- Python 3.7 or higher
- pip (Python package installer)

## Setup

1. Install the required dependencies:
   ```
   pip install -r requirements.txt
   ```

## Running the Application

You can run the application locally using either of these methods:

### Method 1: Using the run.py script (Recommended)
```bash
python run.py
```

### Method 2: Direct execution
```bash
cd api
python index.py
```

The application will start on `http://127.0.0.1:5000`

## Default Admin Credentials

- Username: `admin`
- Password: `admin`

- Username: `admin0`
- Password: `admin0`

## Features

- User authentication (Admin, Teacher, Student roles)
- Exam creation and management
- Question management
- Student exam taking interface
- Results tracking
- Messaging system
- Admin dashboard for user management

## Development

The application uses:
- Flask as the web framework
- Flask-SQLAlchemy for database operations
- SQLite as the default local database
- Bootstrap 5 for frontend styling

## Deployment

This application is also configured for deployment on Vercel using the vercel.json configuration file.