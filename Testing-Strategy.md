# Testing Strategy

## Overview

The AI Chat Assistant follows a layered testing strategy to validate individual components, interactions between Angular application layers, and complete user workflows.

## Testing Stack

| Testing Level | Framework | Responsibility |
|---|---|---|
| Unit Testing | Vitest | Test individual components, services and utilities |
| Angular Testing Utilities | Angular TestBed | Configure Angular testing environments |
| Integration Testing | Vitest + TestBed | Validate interactions between components and services |
| End-to-End Testing | Playwright | Validate complete application workflows |

## 1. Unit Testing

### Scope
- Angular components
- Angular services
- Signals-based state management
- Utility functions
- Input validation
- Message transformations

### Guidelines
- Keep tests isolated.
- Mock external dependencies.
- Avoid live Gemini API calls.
- Test success and failure scenarios.

## 2. Integration Testing

### Scope
- Component communication
- Component and service integration
- Message submission and response rendering
- Signals-based state updates
- Loading and error states
- Streaming response handling
- Conversation persistence integration

### Guidelines
- Use Angular TestBed to configure related components and services.
- Mock Firebase AI Logic where appropriate.
- Verify observable application behavior rather than private implementation details.

## 3. End-to-End Testing

**Framework:** Playwright

### Core Scenarios
1. Open the application.
2. Create a new conversation.
3. Submit a message.
4. Receive an assistant response.
5. Submit a follow-up question.
6. Reload and restore a conversation.
7. Search and delete a conversation.
8. Simulate API failures and retry.

## 4. Code Quality

| Tool | Purpose |
|---|---|
| ESLint | Static code analysis |
| Angular ESLint | Angular-specific lint rules |
| Prettier | Consistent code formatting |

### Commands

```bash
npm run lint
npm run format
npm run format:check
```

## 5. Continuous Integration

GitHub Actions executes:

1. Install dependencies using `npm ci`.
2. Validate formatting using Prettier.
3. Run ESLint.
4. Execute unit and integration tests.
5. Generate the Angular production build.

Pull requests targeting `main` and `develop` must pass CI validation.

## 6. Testing Principles

- Prefer deterministic tests.
- Avoid unnecessary external network dependencies.
- Mock third-party services.
- Test observable behavior.
- Cover error handling and edge cases.
- Keep unit, integration and E2E responsibilities distinct.
- Run automated quality checks before merging pull requests.