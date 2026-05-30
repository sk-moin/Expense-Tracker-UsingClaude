# Spendly - Personal Expense Tracker

A lightweight personal expense tracker built with Flask and SQLite.

## Architecture

```
spendly/
├── app.py              # All routes — single file, no blueprints
├── database/
│   └── db.py           # SQLite helpers: get_db(), init_db(), seed_db()
├── templates/
│   ├── base.html       # Shared layout — all templates must extend this
│   └── *.html          # One template per page
├── static/
│   ├── css/
│   │   ├── style.css       # Global styles
│   │   └── landing.css     # Landing-page-only styles
│   └── js/
│       └── main.js         # Vanilla JS only
├── tests/              # Pytest test files
├── CLAUDE.md           # Project instructions
└── requirements.txt    # Python dependencies
```

## Tech Stack

- **Backend**: Flask (Python)
- **Database**: SQLite
- **Frontend**: Jinja2 templates, vanilla CSS/JavaScript
- **Testing**: pytest with pytest-flask

## Setup

```bash
# Create and activate virtual environment
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

## Commands

```bash
# Run development server (port 5001)
python app.py

# Run all tests
pytest

# Run a specific test file
pytest tests/test_foo.py

# Run a specific test by name
pytest -k "test_name"

# Run tests with verbose output
pytest -s
```

## Routes Status

| Route | Status |
|-------|--------|
| `GET /` | ✅ Implemented — renders `landing.html` |
| `GET /register` | ✅ Implemented — renders `register.html` |
| `GET /login` | ✅ Implemented — renders `login.html` |
| `GET /logout` | ⏳ Stub — Step 3 |
| `GET /profile` | ⏳ Stub — Step 4 |
| `GET /expenses/add` | ⏳ Stub — Step 7 |
| `GET /expenses/<id>/edit` | ⏳ Stub — Step 8 |
| `GET /expenses/<id>/delete` | ⏳ Stub — Step 9 |

## Database

- SQLite database file: `spendly.db`
- Database helpers are defined in `database/db.py`
- **Important**: FK enforcement must be manually enabled via `PRAGMA foreign_keys = ON` in `get_db()`

## Code Style Guidelines

- **Python**: PEP 8, snake_case for variables and functions
- **Templates**: Jinja2 with `url_for()` for internal links (never hardcode URLs)
- **Route functions**: Single responsibility (fetch data → render template)
- **DB queries**: Always use parameterized queries (`?` placeholders)
- **Error handling**: Use `abort()` for HTTP errors

## Constraints

- Flask only — no FastAPI, Django, or other frameworks
- SQLite only — no PostgreSQL, SQLAlchemy ORM
- Vanilla JS only — no React, jQuery, or npm packages
- No new pip packages without explicit approval

## Agents

The project includes several Claude Code agents for development workflows:

### Built-in Agents

- **spendly-quality-reviewer**: Reviews code for quality and maintainability
- **spendly-security-reviewer**: Reviews code for security vulnerabilities
- **spendly-test-writer**: Generates pytest test cases for new features
- **spendly-test-runner**: Executes and analyzes test results

### Custom Skills

- `/code-review-feature <spec>`: Runs parallel quality and security code reviews for a specific feature
- `/create-spec <name>`: Creates a spec file and feature branch
- `/seed-expense <user>`: Seeds realistic dummy expenses
- `/seed-user`: Creates a single dummy user in the database
- `/ship-feature`: Commits, pushes, creates PR, merges, and cleans up
- `/test-feature <spec>`: Writes and runs tests for a specific feature
- `/verify`: Verifies code changes work correctly by running the app

## Specs

Feature specifications are documented separately. Use `/create-spec` to generate a new spec for upcoming features.

## Development Notes

- App runs on **port 5001** (not Flask's default 5000)
- `database/db.py` is currently empty — implement helpers as needed
- Templates must extend `base.html`
- Page-specific styles go in new `.css` files, not inline styles