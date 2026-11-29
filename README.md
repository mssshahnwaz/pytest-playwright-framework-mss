# flipkart-playwright-python

A modular Python automation project for the Flipkart e-commerce website,
using PyTest and Playwright for UI testing and Requests for independent API
testing. Allure is the reporting integration; GitHub Actions is the intended
CI platform.

## Current milestone

Task 1 initializes the repository layout, package metadata, test configuration,
and development instructions. No browser workflows, API clients, fixtures,
automated test cases, or CI pipelines are implemented yet.

## Requirements and setup

- Python 3.12 or newer
- Git for version control
- GitHub CLI (`gh`) only if publishing from the command line

From the repository root, using PowerShell:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e .
```

Before running UI tests in a later milestone, install a browser:

```powershell
.\.venv\Scripts\python.exe -m playwright install chromium
```

## Test commands

```powershell
.\.venv\Scripts\python.exe -m pytest
.\.venv\Scripts\python.exe -m pytest --collect-only
.\.venv\Scripts\python.exe -m pytest --alluredir=allure-results
```

At this milestone, PyTest collects no tests and returns exit code 5. This is
not a passing test suite. Browser binaries are not needed for collection.
The Allure CLI is required separately to render Allure results once tests exist.

## Repository structure

```text
.
|-- .github/
|   |-- copilot-instructions.md
|   `-- workflows/
|-- config/
|-- framework/
|   |-- __init__.py
|   |-- core/
|   |-- pages/
|   |-- components/
|   |-- api/
|   |-- utilities/
|   `-- reporting/
|-- tests/
|   |-- ui/
|   |-- api/
|   `-- integration/
|-- test_data/
|-- docs/
|-- scripts/
|-- .gitignore
|-- conftest.py
|-- pyproject.toml
`-- README.md
```

- `config`: non-secret environment configuration.
- `framework/core`: shared automation infrastructure.
- `framework/pages`: page objects owning page locators and interactions.
- `framework/components`: reusable UI component objects.
- `framework/api`: Requests-based clients, independent of browser state.
- `framework/utilities`: focused helpers shared only when needed.
- `framework/reporting`: reporting integrations.
- `tests/ui`, `tests/api`, `tests/integration`: independent UI, API, and
  cross-layer workflow tests respectively.
- `test_data`: synthetic, non-sensitive input data.
- `docs`, `scripts`, `.github/workflows`: documentation, developer commands,
  and CI workflows as they are implemented.

The framework and its subpackages contain `__init__.py` files. Data,
configuration, and test directories are not Python packages at this stage.
Required otherwise-empty directories contain `.gitkeep` placeholders because
Git does not track empty directories. Remove each placeholder when real
content is added.

## Development and safety

Follow the permanent [Copilot instructions](.github/copilot-instructions.md):
Inspect, Plan, Implement, Test, Review, Document, Report. Implement only the
current milestone.

Use page objects for UI behavior and reusable PyTest fixtures for resource
lifecycles. Keep API clients independent of UI objects; compose cross-layer
workflows in tests or fixtures. Root [conftest.py](conftest.py) is the entry
point for future shared fixtures, not application logic.

Use type hints, condition-based waits, web-first assertions, and independent,
parallel-safe tests. Run automation only with authorization, use dedicated
test accounts and synthetic data, and avoid real purchases.

Never commit credentials, real customer data, browser authentication state,
screenshots, videos, traces, or generated reports. Store generated artifacts
under ignored `artifacts`, `test-results`, or `reports` directories. Store
browser state under `playwright/.auth` or `auth_state`. Keep secrets in
environment variables or GitHub Actions secrets. Ignore rules do not protect
files already tracked by Git: review staged files before every commit.

## Publish to GitHub

The local project name does not rename the workspace directory or change
existing Git remotes. GitHub publication is a separate step.

After installing Git and GitHub CLI, authenticate and inspect the current
repository before committing. Do not commit secrets or unrelated changes.

```powershell
gh auth login
git status --short
git remote -v
git add README.md .gitignore pyproject.toml conftest.py .github config framework tests test_data docs scripts
git diff --cached --check
git diff --cached
git commit -m "Initialize Flipkart automation repository" -m "Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>"
```

Replace `OWNER` with your GitHub username or organization. Review the complete
Git history for sensitive content before pushing to a public repository.
The following command creates a public repository and adds a new remote named
`flipkart` without replacing an existing `origin`. Choose a different remote
name if `flipkart` already exists. If the GitHub repository already exists,
inspect it rather than trying to recreate or overwrite it.

```powershell
gh repo create OWNER/flipkart-playwright-python --public --source=. --remote=flipkart --push
```
