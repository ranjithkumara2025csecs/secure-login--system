
# Secure Login System

A secure user authentication web application developed using Python Flask.

## Features

- User Registration
- User Login
- Bcrypt Password Hashing
- SQLite Database
- Input Validation
- SQL Injection Protection
- Session Management
- Secure Logout
- CSRF Protection

## Technologies Used

- Python
- Flask
- Flask-Bcrypt
- Flask-WTF
- SQLite
- HTML
- CSS

## Installation

1. Clone the repository.

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Open the project folder.

```bash
cd secure-login-system
```

3. Create a virtual environment.

```bash
py -m venv .venv
```

4. Activate the environment.

```bash
.venv\Scripts\activate
```

5. Install dependencies.

```bash
pip install -r requirements.txt
```

6. Set a secret key in your terminal.

7. Run the application.

```bash
python app.py
```

8. Open your browser.

```text
http://127.0.0.1:5000
```

## Security

- Passwords are hashed using bcrypt.
- Parameterized SQL queries prevent SQL injection.
- CSRF protection is enabled.
- Sessions use HTTP-only cookies.
- User input is validated.

## Author

Your Name

## Project Type

Cyber Security Project
