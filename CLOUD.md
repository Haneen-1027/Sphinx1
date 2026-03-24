# Sphinx Development Guide

## Quick References

- **Contributing Guide**: [`doc/internals/contributing.rst`](./doc/internals/contributing.rst) - Primary contributor workflow and testing guidance.
- **Build/Test Automation**: [`tox.ini`](./tox.ini) - Canonical test environments for lint, typing, docs, and Python/docutils matrix testing.
- **Make Targets**: [`Makefile`](./Makefile) - Common local commands for style, typing, tests, docs, and cleanup.
- **Tool Configuration**: [`setup.cfg`](./setup.cfg) - flake8, mypy, pytest, and coverage settings.
- **Packaging/Extras**: [`setup.py`](./setup.py) - Editable install and extras (`test`, `lint`, `docs`) definitions.
- **CRITICAL**: After Python changes, run both `make style-check` and `make type-check`, then run relevant tests.

## Environment Setup

Use a virtual environment and install Sphinx in editable mode.

```bash
python -m venv .venv
# Linux/macOS
source .venv/bin/activate
# Windows (PowerShell)
.venv\Scripts\Activate.ps1

pip install -e .
```

Install extras as needed:

```bash
pip install -e ".[test,lint,docs]"
```

## Essential Commands

```bash
# Code quality
make style-check             # flake8 checks
make type-check              # mypy on sphinx/
tox -e flake8                # lint via tox environment
tox -e mypy                  # type checks via tox environment

# Tests
make test                    # pytest -v (optionally with TEST=...)
tox -e py39                  # run tests on specific Python env
tox -e coverage              # pytest + coverage report
tox -e du15                  # test against specific docutils version

# Documentation
tox -e docs                  # build docs via setup.py build_sphinx
make docs target=html        # build docs using doc/ Makefile target
tox -e docslint              # lint docs with doclinter

# JavaScript tests
npm install
npm run test                 # karma/jasmine tests (Firefox single run)
```

## Development Workflow

- **Core Python code**: `sphinx/`
- **Tests**: `tests/`
- **Documentation source**: `doc/`
- **Utilities/scripts**: `utils/`
- **Release notes/changelog**: `CHANGES`

Typical loop:

1. Install editable package and extras.
2. Implement change in `sphinx/` and add/adjust tests in `tests/`.
3. Run `make style-check`, `make type-check`, and focused tests (`make test TEST=...` or `tox -e ...`).
4. Build docs (`tox -e docs` or `make docs target=html`) when behavior/docs are affected.
5. Add a non-trivial entry to `CHANGES`.

## Documentation

```bash
# Build full docs
tox -e docs

# Build specific target via doc/ Makefile
make docs target=html
make docs target=linkcheck

# Lint docs and rst/changelog files
tox -e docslint
make doclinter
```

## Code Style

- Follow existing project style and conventions in `doc/internals/contributing.rst`.
- Keep line length and lint behavior aligned with `setup.cfg` flake8 settings.
- Keep type-related changes compatible with the current mypy configuration in `setup.cfg`.

## Code Quality Requirements

- **MANDATORY**: Run `make style-check` after Python edits.
- **MANDATORY**: Run `make type-check` for type safety checks.
- **MANDATORY**: Run relevant pytest/tox targets for impacted areas.
- **MANDATORY**: Build docs for doc/config/output-related changes.
- Address lint/type/test failures before considering work complete.

## Package Management

- Use editable installs for local development: `pip install -e .`
- Install extras by intent:
  - `.[test]` for pytest dependencies
  - `.[lint]` for lint/type dependencies
  - `.[docs]` for docs build dependencies
- If dependencies/extras in `setup.py` change, reinstall editable package and rerun checks.

## Code Searching

- Prefer searching under `sphinx/`, `tests/`, `doc/`, and `utils/`.
- Avoid searching generated/build artifacts such as `doc/_build/`, `.tox/`, `build/`, and caches.
- Use `setup.py` and `setup.cfg` as the source of truth for project configuration and dependency intent.

## Make Command Guidelines

- Run make commands from the repository root (where `Makefile` lives).
- Useful cleanup commands:
  - `make clean` for full cleanup
  - `make clean-generated` for generated artifacts
  - `make clean-testfiles` for test/coverage/tox artifacts

## Testing Notes

- To discover available tox targets:

```bash
tox -av
```

- To pass specific pytest selection through tox:

```bash
tox -e py39 -- tests/test_module.py::test_case
```
