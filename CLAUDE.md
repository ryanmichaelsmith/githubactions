# CLAUDE.md

This file provides guidance for AI assistants working with this repository.

## Project Overview

A minimal Python "Hello, World!" application paired with a sophisticated multi-stage GitHub Actions deployment pipeline. The primary purpose is to demonstrate production-grade CI/CD patterns with semantic versioning, environment promotion gates, and automated version bumping.

## Repository Structure

```
githubactions/
├── .github/workflows/
│   ├── ci.yml              # Runs tests on push/PR to main
│   ├── deploy-test.yml     # Manual workflow: bump patch version, deploy to test
│   └── deploy-prod.yml     # Manual workflow: bump minor version, deploy to prod
├── app/
│   ├── __init__.py         # get_version() utility using importlib.metadata
│   └── main.py             # hello() function — core application logic
├── tests/
│   ├── conftest.py         # sys.path setup for pytest
│   └── test_main.py        # Unit tests for app/main.py
├── scripts/
│   └── deploy.py           # Deployment simulation script (used by workflows)
├── pyproject.toml          # Poetry config: deps, version, build system
├── poetry.lock             # Locked dependencies (committed to repo)
└── README.md               # Project documentation
```

## Development Environment

**Requirements:**
- Python 3.11+
- Poetry (dependency and version management)

**Setup:**
```bash
poetry install
```

**Run the app:**
```bash
poetry run python -m app.main
```

**Run tests:**
```bash
poetry run pytest
```

## Key Conventions

### Python Style
- Python 3.11+ with return type annotations on all functions
- Docstrings on all public functions
- `__all__` export list in `__init__.py`
- Clean module boundaries: app logic in `app/`, deployment utilities in `scripts/`

### Dependency Management
- Use Poetry exclusively — do not use pip directly
- Always commit `poetry.lock` after changing dependencies
- Add runtime deps: `poetry add <pkg>`
- Add dev deps: `poetry add --group dev <pkg>`

### Versioning
This project uses **semantic versioning** (MAJOR.MINOR.PATCH) managed by Poetry:
- **Patch** bump (`poetry version patch`): triggered by test deployments
- **Minor** bump (`poetry version minor`): triggered by production releases
- Never manually edit the version in `pyproject.toml` — use `poetry version`

## GitHub Actions Workflows

### CI (`ci.yml`)
- **Triggers**: push to `main`, pull requests
- **What it does**: installs deps via Poetry, runs `pytest`
- No manual inputs; fully automatic

### Deploy to Test (`deploy-test.yml`)
- **Trigger**: manual (`workflow_dispatch`) with optional `target_ref` input (defaults to `main`)
- **What it does**:
  1. Checks out the specified ref and rebases from origin
  2. Bumps **patch** version with `poetry version patch`
  3. Runs `scripts/deploy.py` with the new version and `test` environment
  4. Commits the version bump to `pyproject.toml`
  5. Creates and pushes a `test/v<VERSION>` tag
- **Environment**: uses the `test` GitHub environment (can have approval gates)

### Deploy to Production (`deploy-prod.yml`)
- **Trigger**: manual (`workflow_dispatch`)
- **What it does**:
  1. Checks out ref and **enforces** deployment only from `main`
  2. **Verifies** that a matching `test/v<VERSION>` tag exists pointing to HEAD (test must happen before prod)
  3. Bumps **minor** version with `poetry version minor`
  4. Runs `scripts/deploy.py` with the new version and `prod` environment
  5. Commits the version bump and creates/pushes a `v<VERSION>` release tag
- **Safety gates**: main-only, requires prior test deployment at same commit

### Tag Naming Convention
- `test/v<VERSION>` — marks a commit that was deployed to the test environment
- `v<VERSION>` — marks an official production release

## Testing

Tests live in `tests/` and use pytest. The `conftest.py` adds the project root to `sys.path` so `app` is importable without installing the package.

```bash
poetry run pytest           # run all tests
poetry run pytest -v        # verbose output
```

There are currently two tests:
- `test_hello_returns_expected_greeting` — verifies `hello()` returns `"Hello, World!"`
- `test_get_version_defaults_when_package_missing` — verifies `get_version()` returns `"0.0.0"` when the package is not installed

When adding new features, add corresponding tests in `tests/test_main.py` or a new test file following the `test_*.py` naming convention.

## Deployment Script

`scripts/deploy.py` simulates a deployment. It accepts:
```bash
python scripts/deploy.py <environment> [--version VERSION]
```

It prints a timestamped message to stdout. Modify this script to integrate real deployment logic (e.g., SSH, cloud CLI, Kubernetes).

## Common Tasks

**Add a new feature:**
1. Write code in `app/main.py`
2. Add tests in `tests/test_main.py`
3. Run `poetry run pytest` to verify
4. Open a PR targeting `main`

**Trigger a test deployment:**
- Go to Actions → "Deploy to Test" → Run workflow
- Optionally specify a `target_ref` (branch or tag); defaults to `main`

**Trigger a production release:**
- A test deployment must have already run at the current HEAD
- Go to Actions → "Deploy to Production" → Run workflow
- Only works from `main`

**Bump version manually (if needed):**
```bash
poetry version patch   # 0.4.0 → 0.4.1
poetry version minor   # 0.4.0 → 0.5.0
poetry version major   # 0.4.0 → 1.0.0
```
