# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

The Health Collective Inc. is a Flask-based healthcare operations and double-entry
accounting management system for Philippine operations (all dates/times are
`Asia/Manila`). It covers register/master data, daily sales operations, an accounting
subsystem (books of accounts, ledger, trial balance, financial statements), role-based
user management, and a full audit trail.

## Project location

The application and its git repository live in `project/the_health_collective_inc/`
(this CLAUDE.md sits one level above, at the workspace root). Run all commands below from
inside `project/the_health_collective_inc/`, and all paths in this document are relative
to that directory.

## Commands

```bash
# Run the dev server (binds 0.0.0.0:9000, prints the LAN URL)
python flask_app.py

# Lint + format (ruff replaces flake8/black/isort)
ruff check --fix .
ruff format .

# Type check
mypy application/

# Tests
pytest                          # all tests (verbose, with coverage, per pytest.ini)
pytest -m unit                  # only fast unit tests (markers: unit/integration/functional/slow/wip)
pytest tests/unit/test_billable_calculations.py            # single file
pytest tests/unit/test_billable_calculations.py::TestName::test_x   # single test

# Everything before a commit
ruff check --fix . && ruff format . && mypy application/ && pytest

# Database migrations (Flask-Migrate / Alembic)
flask db migrate -m "message"
flask db upgrade
```

Pre-commit hooks (`.pre-commit-config.yaml`) run ruff, mypy, bandit, commitizen
(Conventional Commits enforced on commit messages), and standard file checks. The
`migrations/` directory is excluded from all linting/type checking.

## Setup gotchas

- **No `requirements.txt` / pyproject dependencies.** Install manually: `flask`,
  `flask-sqlalchemy`, `flask-migrate`, `flask-login`, `flask-bcrypt`, `flask-mail`,
  `openpyxl`, plus dev tools `ruff mypy pytest pytest-cov factory-boy faker`.
- **`instance/config.py` is required and not committed** (gitignored, instance-relative).
  `create_app()` loads it via `app.config.from_pyfile("config.py")`. `.env.example`
  documents the expected settings (SECRET_KEY, `SQLALCHEMY_DATABASE_URI`, mail,
  `MAINTENANCE_MODE`, etc.) — translate it into `instance/config.py`.
- Create an `admin` user: `check_roles()` (runs on every startup) auto-assigns **all**
  roles to the user whose `user_name == "admin"`.

## Architecture

### Blueprint auto-discovery
`application/blueprints/__init__.py` imports every feature submodule. `create_app()`
(`application/__init__.py`) then introspects `dir(blueprints)`, registers any module
exposing a `bp` attribute, and collects `menu_label` from each for the nav menu. **To add
a feature you import it in `blueprints/__init__.py`; there is no manual `register_blueprint`
list to maintain** (the lone exception is `csv_import_bp`, registered explicitly).

### The per-module convention (read this before touching any feature)
Nearly every feature under `blueprints/` (e.g. `register/product`, `accounting/account`)
follows an identical file layout, and the pattern repeats ~34 times:

- **`__init__.py`** — defines `app_name`, `app_label`, and
  `menu_label = (app_name, f"/{app_name}", app_label)`, then re-exports the model and `bp`.
- **`models.py`** — the SQLAlchemy model, conventionally aliased as `Obj` in views/forms.
- **`admin_models.py`** — `UserX`/`AdminX` join tables linking a record to its
  **preparer** and **approver** users (the maker/checker pattern).
- **`forms.py`** — a `@dataclass Form` (**not** WTForms) with `_post()`, `_populate()`,
  `_save()`, and `_validate_on_submit()`. `_post` reads `request.form` (uppercasing string
  fields), `_save` handles both insert and update and emits audit logs, validation errors
  accumulate in `self.errors`.
- **`views.py`** — `bp = Blueprint(app_name, __name__, template_folder="pages",
  url_prefix=f"/{app_name}")` with `home`/`add`/`edit`/`delete` routes. `pages/` holds the
  module's templates.

When adding a module, copy an existing one (e.g. `register/product`) and rename — the
generic `Obj`/`app_name`/`app_label` indirection is intentional so the boilerplate stays
uniform.

### Auth & roles
- `login_required` and `roles_accepted([...])` decorators live in
  `blueprints/user/views.py` (re-exported from `blueprints.user`). They are **custom**,
  not Flask-Login's built-ins. Routes are typically guarded with
  `@login_required` + `@roles_accepted([ROLES_ACCEPTED])` where `ROLES_ACCEPTED = app_label`.
- `check_roles()` runs on every startup (skipped under `TESTING`): it syncs the `Role`
  table to match the set of registered modules' `menu_label[2]` values (adding new,
  deleting orphaned) and grants every role to the `admin` user. So a module's role name
  *is* its `app_label`.
- `User` model uses a custom salted password scheme (`set_pass_word`/`check_pass_word`)
  plus boolean flags `superuser`/`admin`/`staff`/`active`.

### Cross-cutting systems
- **Audit trail** — `blueprints/audit/utils.py` provides `log_create`/`log_update`/
  `log_delete` and `model_to_dict(record, [fields])`. Forms call these inside `_save()`;
  there is also `LoginHistory`.
- **Maintenance mode** — a `before_request` hook in `create_app()` redirects everyone
  except superusers to `/maintenance` when `MAINTENANCE_MODE` is set.
- **Timezone helpers** — `application/extensions.py` exposes `ph_today()`,
  `year_first_day()`, `month_first_day()`, etc. (all `Asia/Manila`). Use these instead of
  `datetime.now()`. The same file holds `next_control_number()` for sequential document
  numbering and date-formatting helpers.
- **Versioning** — `application/utils/version.py` derives `v1.0.<commit_count>[-dirty]`
  from git and injects `app_version` into all templates via a context processor.

### Accounting structure
`blueprints/accounting/` contains the chart of accounts (`account`, `account_class`,
`account_type`), the journals under `books_of_accounts/` (`sales`, `receipt`,
`disbursement`, `accounts_payable`, `general`) with parallel `books_of_accounts_extra/`
variants, and reports (`ledger`, `trial_balance`, `balance_sheet`, `income_statement`).

### Templates
Server-rendered Jinja2. Shared layout/macros live in `application/templates/`
(`base.html`, `navbar.html`, `macros_form_*.html`, etc.); each module's own templates live
in its `pages/` folder.

## Testing notes
`tests/conftest.py` sets `TESTING=1` and an in-memory SQLite DB **before** `create_app()`
(critical: prevents tests from touching the real database), disables CSRF, and wraps each
test in a transaction that rolls back. Fixtures: `app` (session), `db` (function,
rollback), `client`, `runner`. Factory-boy factories are bound per-test via
`tests/factories.bind_factories`. Helpers for auth/workflow/assertions live in
`tests/helpers/`.
