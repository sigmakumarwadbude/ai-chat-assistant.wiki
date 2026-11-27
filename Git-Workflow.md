# Git Workflow and Branching Strategy

## 1. Overview

The AI Chat Assistant follows a feature-branch development workflow using Git and GitHub.

The strategy separates production-ready code, integration work, and individual feature development.

## 2. Branch Strategy

| Branch | Purpose |
|---|---|
| `main` | Production-ready code |
| `develop` | Integration branch for completed features |
| `feature/*` | New feature development |
| `fix/*` | Bug fixes |
| `docs/*` | Documentation changes |
| `refactor/*` | Code restructuring |

### Branch hierarchy

```text
main
  |
  └── develop
        |
        ├── feature/ci-workflow
        ├── feature/chat-ui
        ├── feature/gemini-integration
        ├── fix/chat-input-validation
        └── docs/testing-strategy
```

Feature branches are created from `develop`.

## 3. Development Workflow

### Step 1: Synchronize develop

```bash
git switch develop
git pull --ff-only origin develop
```

### Step 2: Create a feature branch

```bash
git switch -c feature/feature-name
```

Examples:

```bash
git switch -c feature/chat-ui
git switch -c feature/gemini-integration
git switch -c feature/ci-workflow
```

### Step 3: Implement changes

Make focused changes related to the feature.

Review your working tree:

```bash
git status
git diff
```

### Step 4: Run local quality checks

```bash
npm run format
npm run format:check
npm run lint
npm test -- --watch=false
npm run build
```

### Step 5: Commit changes

Use descriptive commit messages.

```bash
git add .
git commit -m "feat: implement chat interface"
```

### Step 6: Push the feature branch

```bash
git push -u origin feature/feature-name
```

### Step 7: Create a Pull Request

Create a pull request targeting `develop`.

Pull requests should include:

- Purpose of the change.
- Summary of implementation.
- Relevant screenshots where appropriate.
- Testing performed.
- Known limitations.

### Step 8: CI validation

GitHub Actions automatically validates pull requests targeting `develop` or `main`.

Required validation stages:

1. Dependency installation.
2. Prettier formatting check.
3. ESLint.
4. Unit and integration tests.
5. Production build.

Resolve failed checks before merging.

### Step 9: Merge into develop

After successful validation and review, merge the pull request into `develop`.

### Step 10: Release to main

When the integrated application is ready for production, create a release pull request from `develop` to `main`.

Validate the release and merge after approval.

## 4. Commit Message Convention

Follow Conventional Commits.

| Type | Purpose | Example |
|---|---|---|
| `feat` | New functionality | `feat: add chat input` |
| `fix` | Bug fixes | `fix: resolve message rendering` |
| `docs` | Documentation | `docs: update testing strategy` |
| `refactor` | Code restructuring | `refactor: simplify chat service` |
| `test` | Test changes | `test: add chat service tests` |
| `style` | Formatting-only changes | `style: format chat components` |
| `chore` | Maintenance | `chore: update dependencies` |
| `ci` | CI configuration | `ci: add pull request validation` |

## 5. Pull Request Guidelines

- Keep pull requests focused.
- Use descriptive titles.
- Link related issues where applicable.
- Run local quality checks before opening a PR.
- Ensure CI passes.
- Review changes before merging.
- Avoid committing secrets, generated files, or unrelated changes.

## 6. Git Commands Reference

### View branches

```bash
git branch
git branch -a
```

### Switch branches

```bash
git switch develop
```

### Update local branch

```bash
git pull --ff-only origin develop
```

### View commit history

```bash
git log --oneline --graph --all
```

### Delete merged local feature branch

```bash
git branch -d feature/feature-name
```

### Delete remote feature branch

```bash
git push origin --delete feature/feature-name
```

## 7. Development Principles

- Never develop features directly on `main`.
- Create feature branches from the latest `develop`.
- Keep commits small and meaningful.
- Validate changes before opening pull requests.
- Use CI as an automated quality gate.
- Keep application CI separate from production deployment.
- Update project documentation when architectural decisions or workflows change.

## 8. Related Documentation

- [Architecture](Architecture)
- [Architecture Decisions](Architecture-Decisions)
- [Testing Strategy](Testing-Strategy)
- [Code Quality](Code-Quality)
- [GitHub Actions](GitHub-Actions)
- [Development Setup](Development-Setup)