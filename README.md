# Hackathon-project

## PAYAM education hackathon project

PAYAM is a Django education project scaffold prepared for future feature implementation. The infrastructure is ready, but attendance, marks, messaging, parent chat, AI, and other application features are not implemented yet.

## Technology stack

- Python 3.12
- Django
- Django ORM
- Supabase PostgreSQL through `DATABASE_URL`
- SQLite fallback
- Django Templates, HTML, CSS, Bootstrap 5 CDN, and vanilla JavaScript
- Gemini API through `google-genai`
- `python-dotenv`, `dj-database-url`, and `psycopg[binary]`

## Prerequisites

- Windows with PowerShell
- Python 3.12
- Git
- VS Code

## Installation

From the project root, create and activate the virtual environment:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, allow scripts only for the current session and retry:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

Upgrade pip and install the pinned dependencies:

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Environment variables

The repository contains `.env.example` with the expected variable names:

```text
GEMINI_API_KEY=
DATABASE_URL=
DJANGO_SECRET_KEY=
```

The local `.env` file is ignored by Git. It contains the generated Django secret key and empty optional values. Add real credentials only to your local `.env`; never put real credentials in `.env.example`.

To recreate a local environment file from the example:

```powershell
Copy-Item .env.example .env
```

Generate a secure `DJANGO_SECRET_KEY` locally and place it in `.env`. Never display or commit the real key.

## Database setup

When `DATABASE_URL` is empty or missing, Django uses `db.sqlite3` as a local fallback.

To use Supabase PostgreSQL, place its PostgreSQL connection URL in `DATABASE_URL` in `.env`. The URL must be supplied by your Supabase project settings. Do not hardcode credentials in source code.

Apply migrations:

```powershell
python manage.py migrate
```

## Run Django

Verify the project and start the development server:

```powershell
python -m django --version
python manage.py check
python manage.py migrate
python manage.py runserver
```

Open the URL shown by Django in your browser.

## Project structure

- `config/` contains Django project settings and central URL configuration.
- `core/` contains the registered Django app and future core modules.
- `templates/` contains the shared base template and future page templates.
- `static/` contains CSS, JavaScript, and image assets.
- `services/` contains separate domain service placeholders.
- `docs/` contains project architecture notes.

The initial scaffold contains no application feature logic or sample data.

## Git workflow

Check status before changes:

```powershell
git status
```

Create a feature branch when implementation begins:

```powershell
git switch -c feature/payam-feature-name
```

Stage and commit only reviewed files:

```powershell
git add <files>
git commit -m "Describe the change"
```

Do not push to GitHub without explicit permission. Never commit `.env`, `.venv`, database files, cache files, or generated Python bytecode.
