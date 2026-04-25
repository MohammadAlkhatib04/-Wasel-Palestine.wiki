# GitHub Repository Workflow

## Repository Purpose

The GitHub repository contains the full backend source code, documentation, API collection, performance testing scripts, and Docker setup for the Wasel Palestine backend system.

---

## Main Branches

The project uses multiple branches to organize development.

### main
The `main` branch is used for the stable version of the project.

### develop
The `develop` branch is used as the main development branch where completed features and fixes are merged before final delivery.

### Feature and Fix Branches
Feature and fix branches were used to develop or improve specific parts of the system.

Examples:

- `feature/checkpoint`
- `feature/checkpoint-history`
- `feature/incident`
- `fix/phase-1-versioning-security`

---

## Development Workflow

The development workflow followed these steps:

1. Create or use a feature/fix branch.
2. Implement the required feature or fix.
3. Test the feature locally.
4. Commit the changes with a meaningful commit message.
5. Push the branch to GitHub.
6. Merge completed work into the `develop` branch.
7. Prepare the final stable version for the `main` branch.

---

## Commit Style

The project uses meaningful commit messages to describe the type of change.

Examples:

```text
feat: integrate route and weather external APIs with caching
fix: resolve final auth payload and incident controller issues
docs: add numbered implemented features documentation
docs: add project progress report
test: add k6 performance test for incidents endpoint
chore: add Docker setup for backend and PostgreSQL
```

---

## Repository Structure

Main folders and files:

```text
src/
docs/
Dockerfile
docker-compose.yml
.dockerignore
README.md
package.json
```

---

## src Directory

The `src` directory contains the backend application source code.

Main modules include:

- user
- checkpoint
- checkpoint-status-history
- incident
- report
- alert-subscription
- alert-record
- moderation-log
- route-cache
- weather-cache
- analytics

---

## docs Directory

The `docs` directory contains project documentation and testing files.

Main documentation files:

```text
docs/features.md
docs/progress-report.md
docs/api-dog/
docs/k6/
```

### docs/features.md
Lists all implemented features with numbering that matches the API collection.

### docs/progress-report.md
Contains the project progress report.

### docs/api-dog/
Contains the exported API-Dog/Postman collection and environment.

### docs/k6/
Contains k6 performance testing scripts.

---

## Docker Files

The repository includes Docker support using:

```text
Dockerfile
docker-compose.yml
.dockerignore
```

These files allow the backend and PostgreSQL database to run in containers.

---

## README

The README file explains:

- project overview
- tech stack
- core modules
- setup instructions
- Docker setup
- API base URL
- performance testing summary
- GitHub workflow
- future improvements

---

## Why This Workflow Was Used

This workflow was used to keep development organized and traceable.

Using branches and meaningful commits makes it easier to:

- review changes
- track project progress
- separate features from fixes
- prepare a stable final version
- demonstrate professional GitHub usage during evaluation
