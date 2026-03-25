# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

---

## Repository Overview

**Repository:** `bdatvera/auranyc`

> **Note:** This repository is currently empty and under initial setup. Update this file as the project grows.

---

## Project Structure

_To be documented once the project is initialized. When adding structure, document:_

```
<repo-root>/
├── src/           # Application source code
├── tests/         # Test files
├── docs/          # Documentation
├── scripts/       # Utility / build scripts
└── ...            # Add directories as they are created
```

---

## Technology Stack

_Document the stack here once chosen. Example format:_

- **Language:** (e.g., Python 3.11, Node.js 20, Go 1.22)
- **Framework:** (e.g., FastAPI, Express, Django)
- **Database:** (e.g., PostgreSQL, SQLite, MongoDB)
- **Infrastructure:** (e.g., Docker, Kubernetes, AWS)
- **Testing:** (e.g., pytest, Jest, Go test)

---

## Development Setup

_Document setup steps here. Example:_

```bash
# Clone the repo
git clone https://github.com/bdatvera/auranyc.git
cd auranyc

# Install dependencies (update command for your stack)
# npm install
# pip install -r requirements.txt
# go mod download

# Copy environment config
cp .env.example .env
# Edit .env with your local values

# Run the application
# npm run dev
# python -m uvicorn app.main:app --reload
```

---

## Common Commands

_Fill in once the project stack is defined:_

| Task            | Command                        |
|-----------------|--------------------------------|
| Install deps    | `<command>`                    |
| Run dev server  | `<command>`                    |
| Run tests       | `<command>`                    |
| Lint            | `<command>`                    |
| Format code     | `<command>`                    |
| Build           | `<command>`                    |
| Database migrate| `<command>`                    |

---

## Testing

_Document testing approach once established:_

- **Unit tests:** located in `tests/unit/`
- **Integration tests:** located in `tests/integration/`
- **How to run a single test:** `<command>`
- **Coverage threshold:** (e.g., 80%)

---

## Code Conventions

### General

- Keep functions small and single-purpose.
- Prefer explicit over implicit — clear naming matters more than brevity.
- Do not add comments explaining *what* the code does; only add them when explaining *why* a non-obvious decision was made.
- Avoid over-engineering. Do not add abstractions for hypothetical future use.

### Git Workflow

- Branch naming: `<type>/<short-description>` (e.g., `feat/add-auth`, `fix/null-pointer`, `chore/update-deps`)
- Commit messages should be imperative, present tense: `Add user authentication`, not `Added` or `Adding`.
- Keep commits focused — one logical change per commit.
- Never force-push to `main` or `master`.
- Open a pull request for all changes; do not push directly to the default branch.

### Pull Requests

- PRs should be small and reviewable — aim for < 400 lines of change.
- Include a clear description of *what* changed and *why*.
- Link to relevant issues.
- All CI checks must pass before merging.

---

## Environment Variables

_Document required environment variables here. Example:_

| Variable         | Description                        | Required | Default   |
|------------------|------------------------------------|----------|-----------|
| `DATABASE_URL`   | Connection string for the database | Yes      | —         |
| `PORT`           | Port the server listens on         | No       | `8080`    |
| `LOG_LEVEL`      | Logging verbosity                  | No       | `info`    |

Never commit secrets or `.env` files. Use `.env.example` to document required variables without values.

---

## AI Assistant Guidelines

When working in this repo, AI assistants should:

1. **Read before modifying.** Always read existing files before editing them. Understand context before making changes.
2. **Stay focused.** Only make changes that are directly requested or clearly necessary. Do not refactor surrounding code, add docstrings, or "improve" unrelated areas.
3. **Prefer editing over creating.** Modify existing files rather than creating new ones unless a new file is clearly required.
4. **Avoid secrets.** Never commit API keys, passwords, tokens, or other credentials. Check for `.gitignore` and `.env.example` patterns.
5. **Run tests.** After making changes, run the test suite to verify nothing is broken. Fix failures before considering a task complete.
6. **Commit on the right branch.** Develop on the feature branch specified for the session. Never push to `main`/`master` without explicit user approval.
7. **Confirm before destructive actions.** Force pushes, file deletions, database drops, and similar irreversible actions require explicit user confirmation.
8. **Keep diffs small.** Make targeted, minimal changes. Large diffs are harder to review and more likely to introduce regressions.
9. **Document what you change.** If you add a new environment variable, command, or architectural pattern, update this file accordingly.

---

## CI/CD

_Document the CI/CD pipeline once configured. Example:_

- CI runs on every pull request via GitHub Actions (`.github/workflows/`).
- Required checks before merge: `lint`, `test`, `build`
- Deployments are triggered on merge to `main`.

---

## Security Notes

- Validate all user input at system boundaries.
- Never log sensitive data (passwords, tokens, PII).
- Keep dependencies up to date; address vulnerability alerts promptly.
- Follow the principle of least privilege for all service accounts and IAM roles.

---

_Last updated: 2026-03-25_
