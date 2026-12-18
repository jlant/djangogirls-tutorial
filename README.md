# Django Girls Tutorial Blog (`djangogirls-tutorial`)

A Django blog web application built while working through the official [Django Girls Tutorial](https://tutorial.djangogirls.org/en/) and [Django Girls Tutorial Extensions](https://tutorial-extensions.djangogirls.org/en/).

## Features

- **Blog posts:** Create, edit, view, publish, and delete posts.
- **Drafts workflow:** Save unpublished posts as drafts and publish them when ready.
- **Authentication:** Login/logout views with a custom Bootstrap 5 login page and password visibility toggle.
- **Comments:** Visitors can submit comments on posts; authenticated users can approve or remove comments.
- **Comment counts:** Approved comment counts displayed on the post list and accurate empty states for anonymous vs. authenticated visitors.
- **Modern styling:** Built with Bootstrap 5.3.9, Bootstrap Icons, Google Fonts (`Lobster`), and custom CSS (`blog.css`).

## Tech Stack

- **Backend:** Python 3.13, Django
- **Environment & packaging:** [uv](https://docs.astral.sh/uv/)
- **Frontend:** HTML (`htmldjango`), CSS, Bootstrap 5, Bootstrap Icons
- **Database:** SQLite (default development setup)
- **Formatting (optional/local):** `djlint` for Django templates, Prettier for plain HTML/CSS, and Ruff for Python

## Local Setup

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/djangogirls-tutorial.git
cd djangogirls-tutorial
```

### 2. Install dependencies with `uv`

```bash
uv sync
```

### 3. Apply database migrations

```bash
uv run python manage.py migrate
```

### 4. Create a superuser (optional, for admin & editing posts)

```bash
uv run python manage.py createsuperuser
```

### 5. Run the development server

```bash
uv run python manage.py runserver
```

Then open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in your browser.

## Project Structure

```text
djangogirls-tutorial/
├── blog/
│   ├── migrations/
│   ├── static/
│   │   └── css/
│   │       └── blog.css
│   ├── templates/
│   │   └── blog/
│   │       ├── add_comment_to_post.html
│   │       ├── base.html
│   │       ├── post_detail.html
│   │       ├── post_draft_list.html
│   │       ├── post_edit.html
│   │       └── post_list.html
│   ├── admin.py
│   ├── forms.py
│   ├── models.py
│   ├── urls.py
│   └── views.py
├── manage.py
├── pyproject.toml
└── README.md
```

## Tutorials Followed

- [Django Girls Tutorial](https://tutorial.djangogirls.org/en/)
- [Django Girls Tutorial Extensions](https://tutorial-extensions.djangogirls.org/en/)

## License

This project is for learning purposes and follows the Django Girls tutorials.
