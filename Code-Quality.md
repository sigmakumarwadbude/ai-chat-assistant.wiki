# Code Quality and Formatting

## Overview

The AI Chat Assistant uses ESLint and Prettier to maintain code quality, consistency, and readability across the Angular application.

Both tools serve different purposes and complement each other.

## 1. Tooling

| Tool | Purpose |
|---|---|
| ESLint | Static code analysis |
| Angular ESLint | Angular-specific lint rules |
| Prettier | Automated code formatting |
| TypeScript ESLint | TypeScript-specific lint rules |

## 2. ESLint Configuration

Angular ESLint provides linting support for Angular components, templates, and TypeScript code.

### Configuration

**Configuration file:** `eslint.config.js`

### Available command

```bash
npm run lint
```

This executes:

```bash
ng lint
```

### Responsibilities

- Identify potential bugs.
- Enforce coding conventions.
- Detect unused or problematic code.
- Apply Angular-specific lint rules.
- Improve maintainability.

## 3. Prettier Configuration

Prettier provides consistent formatting across supported project files.

### Available commands

**Automatically format files:**

```bash
npm run format
```

**Validate formatting without modifying files:**

```bash
npm run format:check
```

### Important distinction

| Command | Behavior |
|---|---|
| `npm run format` | Formats files automatically |
| `npm run format:check` | Checks formatting only |
| `npm run lint` | Identifies code-quality issues |

Formatting and linting are separate operations.

## 4. Development Workflow

Recommended developer workflow:

1. Implement application changes.
2. Run `npm run format`.
3. Run `npm run format:check`.
4. Run `npm run lint`.
5. Execute unit tests.
6. Verify production build.
7. Commit changes.

### Validation commands

```bash
npm run format
npm run format:check
npm run lint
npm test -- --watch=false
npm run build
```

## 5. Continuous Integration

GitHub Actions performs formatting and lint validation automatically.

| Check | Command | Purpose |
|---|---|---|
| Formatting | `npm run format:check` | Validate consistent formatting |
| Linting | `npm run lint` | Validate code quality |
| Unit tests | `npm test -- --watch=false` | Validate application behavior |
| Production build | `npm run build` | Validate compilation |

CI must not automatically modify source files.

If formatting validation fails, developers should run `npm run format` locally and commit the resulting changes.

## 6. Development Conventions

- Use consistent TypeScript formatting.
- Prefer descriptive variable and function names.
- Keep Angular components focused.
- Avoid unnecessary code duplication.
- Use Angular Signals for appropriate synchronous application state.
- Use RxJS where asynchronous stream composition is beneficial.
- Keep services focused on business logic.
- Write meaningful unit and integration tests.
- Avoid committing generated build artifacts or temporary files.

## 7. Future Improvements

- Add stricter Angular ESLint rules where appropriate.
- Add pre-commit validation using lint-staged and Husky.
- Add dependency vulnerability scanning.
- Introduce code coverage reporting.
- Establish minimum coverage thresholds when sufficient test coverage exists.