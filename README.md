# Personal Task Manager (INFO1111)

A Django web application demonstrating full CRUD (Create, Read, Update, Delete)
functionality for managing personal tasks.

## Requirements
- Python 3.10+

## How to run

From inside this folder (the one containing `manage.py`):

```bash
# 1. (recommended) create and activate a virtual environment
python -m venv venv
# Windows:        venv\Scripts\activate
# macOS / Linux:  source venv/bin/activate

# 2. install Django
pip install -r requirements.txt

# 3. create the database tables
python manage.py makemigrations
python manage.py migrate

# 4. start the development server
python manage.py runserver
```

Then open **http://127.0.0.1:8000/** in your browser.

## Using the app
- **Home (`/`)** — list of all tasks
- **Create New Task (`/task/new/`)** — add a task
- **Click a task title (`/task/<id>/`)** — view detail, then Edit or Delete
- Editing a task and ticking **completed** marks it Done

## (Optional) Admin site
```bash
python manage.py createsuperuser
```
Then log in at **http://127.0.0.1:8000/admin/** to view tasks in the database.

## Project structure
- `tasks/models.py` — the `Task` model (title, description, completed, created_at)
- `tasks/views.py` — class-based CRUD views (ListView, DetailView, CreateView, UpdateView, DeleteView)
- `tasks/urls.py` — URL routes for the app
- `tasks/templates/tasks/` — HTML templates
- `taskmanager/` — project settings and root URL configuration

> Note: `SECRET_KEY` and `DEBUG = True` in `taskmanager/settings.py` are for local
> development only.
