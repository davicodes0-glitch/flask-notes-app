# Flask Notes App

A notes web app built with Flask. Users can sign up, log in, and add or delete their own notes. Each user only sees their own notes, and data is stored in SQLite.

## Features

- User sign-up and login with hashed passwords
- Add notes and delete them
- Notes are private to each user
- Session-based authentication with Flask-Login

## Tech Stack

- Python 3
- Flask
- Flask-SQLAlchemy
- Flask-Login
- SQLite
- Bootstrap 4

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/davicodes0-glitch/flask-notes-app.git
cd flask-notes-app
```

### 2. Create and activate a virtual environment

On Windows (PowerShell):

```bash
python -m venv venv
.\venv\Scripts\activate
```

On macOS or Linux:

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Set a secret key

The app reads its secret key from the `SECRET_KEY` environment variable. Generate a key:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

Then set it for your terminal session.

On Windows (PowerShell):

```powershell
$env:SECRET_KEY="paste-your-key-here"
```

On macOS or Linux:

```bash
export SECRET_KEY="paste-your-key-here"
```

### 5. Run the app

```bash
python main.py
```

Open http://127.0.0.1:5000 in your browser, then sign up to create an account.

## Project Structure

```
├── main.py              # Entry point
├── requirements.txt     # Dependencies
└── website/
    ├── __init__.py      # App factory and database setup
    ├── auth.py          # Sign-up, login, logout
    ├── views.py         # Notes routes
    ├── models.py        # User and Note models
    ├── templates/       # HTML templates
    └── static/          # JavaScript and assets
```

## Security Notes

- Passwords are hashed with Werkzeug before storage.
- Note deletion checks that the note belongs to the logged-in user.
- Do not commit your `.env` file or database file. They are excluded by `.gitignore`.

## Planned Improvements

- CSRF protection for forms and requests
- Minimum password length of 8 characters