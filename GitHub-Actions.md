# GitHub Actions

## Overview

GitHub Actions automates code quality validation and application builds for the AI Chat Assistant.

The project uses separate workflows for:

1. **Continuous Integration (CI):** Validates code changes and pull requests.
2. **Deployment (CD):** Deploys the application to hosting environments.

### Workflow files

| Workflow | File | Responsibility |
|---|---|---|
| CI | `.github/workflows/ci.yml` | Formatting, linting, tests and production build |
| Deployment | `.github/workflows/deploy.yml` | Application deployment |

## 1. Git Workflow Triggers

The CI workflow executes automatically on:

| Event | Branch |
|---|---|
| Push | `main` |
| Push | `develop` |
| Pull request | `main` |
| Pull request | `develop` |
| Manual execution | `workflow_dispatch` |

Feature branches are validated when a pull request targets `main` or `develop`.

## 2. CI Pipeline

The CI workflow validates the Angular application through the following stages:

### 2.1 Checkout repository

Uses `actions/checkout` to retrieve the repository source code.

### 2.2 Setup Node.js

Uses `actions/setup-node` with Node.js 22 and npm dependency caching.

### 2.3 Install dependencies

```bash
npm ci
```

Installs dependencies using `package-lock.json` for reproducible builds.

### 2.4 Check code formatting

```bash
npm run format:check
```

Uses Prettier to verify consistent formatting.

This command checks formatting without modifying source files.

### 2.5 Run ESLint

```bash
npm run lint
```

Uses Angular ESLint to identify code-quality issues and potential problems.

### 2.6 Run unit tests

```bash
npm test -- --watch=false
```

Executes Angular tests using Vitest and Angular TestBed.

Tests should be deterministic and should not consume live Gemini API quota.

### 2.7 Build Angular application

```bash
npm run build
```

Generates the production Angular application and verifies successful compilation.

## 3. Current CI Configuration

**Workflow file:** `.github/workflows/ci.yml`

```yaml
name: CI

on:
  push:
    branches:
      - main
      - develop

  pull_request:
    branches:
      - main
      - develop

  workflow_dispatch:

permissions:
  contents: read

jobs:
  build:
    name: Format, Lint, Test & Build
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Check code formatting
        run: npm run format:check

      - name: Run ESLint
        run: npm run lint

      - name: Run unit tests
        run: npm test -- --watch=false

      - name: Build application
        run: npm run build
```

## 4. CI Execution Flow

```text
GitHub Repository
       |
       v
Push / Pull Request
       |
       v
GitHub Actions
       |
       v
Checkout Repository
       |
       v
Setup Node.js 22
       |
       v
Install Dependencies
       |
       v
Prettier Check
       |
       v
ESLint
       |
       v
Unit Tests
       |
       v
Angular Production Build
       |
       v
CI Result
```

Each validation step must succeed for the job to pass.

## 5. Local Validation

Before pushing changes, developers should execute:

```bash
npm ci
npm run format:check
npm run lint
npm test -- --watch=false
npm run build
```

To automatically fix formatting issues:

```bash
npm run format
```

## 6. Pull Request Workflow

The project follows a feature-branch development strategy.

```text
main
  |
  +--- develop
         |
         +--- feature/new-feature
         |
         +--- feature/ci-workflow
```

Pull request process:

1. Create a feature branch from `develop`.
2. Implement the required changes.
3. Run local quality checks.
4. Commit and push the feature branch.
5. Open a pull request targeting `develop`.
6. GitHub Actions automatically runs CI.
7. Resolve any failed checks.
8. Merge after successful validation and review.

## 7. Future Enhancements

The following improvements are planned:

- Add comprehensive component integration tests.
- Add Playwright end-to-end testing.
- Add dependency vulnerability scanning.
- Add build artifact retention where useful.
- Integrate AWS deployment through a separate workflow.
- Configure GitHub Actions OIDC for AWS authentication.

## 8. Important Decisions

| Decision | Implementation |
|---|---|
| CI platform | GitHub Actions |
| Runtime | Node.js 22 |
| Dependency installation | npm ci |
| Formatting | Prettier |
| Linting | Angular ESLint |
| Unit testing | Vitest + Angular TestBed |
| Build | Angular CLI |
| CI deployment | Not included |
| Production hosting | AWS S3 + CloudFront (planned) |