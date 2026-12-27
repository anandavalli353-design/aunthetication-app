# TaskNest – Authenticated Task Management App

A full-stack task manager built with Flask, SQLAlchemy and SQLite/PostgreSQL. Users can register, sign in, and manage only their own tasks.

## Features

- User registration, login and logout
- Passwords stored as secure hashes using Werkzeug's password-hashing utilities (never stored as plain text)
- Session-based authentication
- Create, view, complete and delete tasks
- Every task query is restricted to the signed-in user's ID
- Responsive interface
- Health-check endpoint at `/health`

## Tech stack

Python, Flask, Flask-SQLAlchemy, SQLite (local development), PostgreSQL (deployment), HTML, CSS.

## Run locally

1. Install Python 3.10 or newer.
2. Open a terminal in this project folder.
3. Create and activate a virtual environment:

   **Windows**
   ```powershell
   py -m venv .venv
   .venv\Scripts\activate
   ```

   **macOS/Linux**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

4. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
5. Set a secret key (recommended):
   **PowerShell**
   ```powershell
   $env:SECRET_KEY="replace-with-a-long-random-secret"
   ```
   **macOS/Linux**
   ```bash
   export SECRET_KEY="replace-with-a-long-random-secret"
   ```
6. Start the app:
   ```bash
   python app.py
   ```
7. Open http://127.0.0.1:5000 and create your own account.

The local SQLite database file (`tasks.db`) is created automatically.

## Deploy free-tier

This project is configured for Render. For persistent hosted data, connect a PostgreSQL database provider with a free plan (for example, Neon, subject to its current plan and limits).

1. Push this folder to a **public GitHub repository**.
2. Create a PostgreSQL database with your chosen provider and copy its connection string.
3. In Render, choose **New + → Web Service**, connect your GitHub repository.
4. Use:
   - Runtime: Python
   - Build command: `pip install -r requirements.txt`
   - Start command: `gunicorn app:app`
5. Add environment variables in Render:
   - `SECRET_KEY`: a long, random secret value
   - `DATABASE_URL`: your PostgreSQL connection string
   - `COOKIE_SECURE`: `1`
6. Deploy and open the public `onrender.com` URL.

Do not commit database credentials or secret keys to GitHub. The included `render.yaml` can be used as a deployment blueprint, but you still need to supply `DATABASE_URL`.

## Security notes

- Passwords are hashed with Werkzeug `generate_password_hash` and verified with `check_password_hash`.
- Dashboard task listing filters by `user_id` from the authenticated session.
- Update/delete actions retrieve a task using both its task ID and the current user's ID. A user cannot change another user's task by guessing its URL.
- Session cookies are HTTP-only and SameSite=Lax. Set `COOKIE_SECURE=1` on HTTPS hosting.
- For a production-grade extension, add CSRF protection, rate limiting, email verification, password reset, and automated tests.

## Reviewer testing

1. Open the public website in a private/incognito window. The login page should appear.
2. Create a test account and add a few tasks.
3. Log out and create a second test account.
4. Confirm the second account does not see the first account's tasks.
5. Sign back into the first account and confirm its tasks are still there.

Do not use personal passwords for reviewer testing. You may share temporary demo credentials separately if your reviewer requires them.
