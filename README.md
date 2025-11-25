# Task Manager

A Flask-based web application for managing personal tasks with user authentication.

## Features

- ✅ User Registration & Login
- ✅ Create, View, Complete, and Delete Tasks
- ✅ User-specific task management
- ✅ Task statistics dashboard
- ✅ Secure authentication with password hashing
- ✅ Responsive Bootstrap UI

## Tech Stack

- **Backend**: Flask, Python
- **Database**: SQLite with SQLAlchemy ORM
- **Authentication**: Flask-Login
- **Frontend**: HTML, CSS, Bootstrap
- **Templates**: Jinja2

## Installation

1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/task-manager.git
cd task-manager



Create a virtual environment:


python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
Install dependencies:

pip install -r requirements.txt
Run the application:

python app.py
Open http://localhost:5000 in your browser

Project Structure

task-manager/
├── app.py              # Main Flask application
├── requirements.txt    # Python dependencies
├── templates/          # HTML templates
│   ├── base.html
│   ├── home.html
│   ├── login.html
│   ├── register.html
│   └── dashboard.html
└── README.md


Usage:

    Register a new account or login

    Navigate to the Dashboard

    Create new tasks using the form

    Mark tasks as complete or delete them

    View your task statistics

Future Enhancements:

    Task categories and tags

    Due dates and reminders

    Task sharing between users

    File attachments

    REST API