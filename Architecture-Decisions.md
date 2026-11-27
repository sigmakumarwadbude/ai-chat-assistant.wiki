# Architecture Decision Records (ADR)

## Overview

This page documents important architectural and technical decisions made during the development of AI Chat Assistant.

Architecture Decision Records (ADRs) preserve the reasoning behind technology choices, constraints, and implementation approaches.

## ADR Status

| Status | Meaning |
|---|---|
| Accepted | Decision has been agreed upon |
| Proposed | Decision is under consideration |
| Superseded | Replaced by a newer decision |

---

## ADR-001: Angular 22 as Frontend Framework

**Status:** Accepted

### Context

The application requires a modern frontend framework capable of supporting standalone components, reactive state management, and scalable application architecture.

### Decision

Use Angular 22 with standalone architecture.

### Rationale

- Modern component architecture.
- Built-in dependency injection.
- Signals-based state management.
- Integrated routing and HTTP capabilities.
- Strong TypeScript support.

### Consequences

- Angular conventions guide application structure.
- Angular CLI manages development and builds.
- Components and services remain independently testable.

---

## ADR-002: Tailwind CSS 4 Instead of Angular Material

**Status:** Accepted

### Context

The application requires a responsive and customizable chat interface.

### Decision

Use Tailwind CSS 4 as the primary styling solution. Do not introduce Angular Material.

### Rationale

- Utility-first styling.
- Flexible component design.
- Responsive layout support.
- Avoid unnecessary UI library dependencies.

### Consequences

- UI components use Tailwind utility classes.
- Shared styling conventions should be maintained.
- Custom UI elements are implemented as Angular components.

---

## ADR-003: No Custom Backend

**Status:** Accepted

### Context

The project is intended to demonstrate a frontend-only AI application without maintaining backend infrastructure.

### Decision

Do not develop a custom Node.js, Express, or NestJS backend.

Use Firebase AI Logic as the managed integration between the browser application and Gemini.

### Rationale

- Reduced infrastructure complexity.
- No custom API server to maintain.
- Managed AI integration.
- Focus on frontend architecture.

### Consequences

- AI-provider operations are encapsulated in Angular services.
- Firebase App Check provides application protection.
- Browser-side security and quota controls require careful configuration.

---

## ADR-004: Firebase AI Logic for Gemini Integration

**Status:** Accepted

### Context

The application requires conversational AI capabilities, including multi-turn context and streaming responses.

### Decision

Use Firebase AI Logic with Google Gemini.

### Rationale

- Managed browser-to-model integration.
- Gemini model support.
- Streaming response capabilities.
- Integration with Firebase App Check.

### Consequences

- Firebase SDK initialization is required.
- AI interactions are managed through an Angular service.
- API quotas, safety handling, and network errors must be addressed.

---

## ADR-005: Angular Signals for Application State

**Status:** Accepted

### Context

The application requires reactive state management for messages, conversations, loading states, and streaming responses.

### Decision

Use Angular Signals for application state and RxJS where asynchronous stream composition or cancellation is useful.

### Rationale

- Fine-grained reactive state.
- Native Angular integration.
- Computed state derivation.
- Reduced need for additional state-management dependencies.

### Consequences

- Components consume reactive state through Signals.
- Services coordinate application state and business logic.
- RxJS is used selectively for asynchronous operations.

---

## ADR-006: IndexedDB for Conversation Persistence

**Status:** Accepted

### Context

Conversation history should remain available after browser reloads without introducing a custom backend.

### Decision

Use IndexedDB for browser-side conversation persistence.

### Rationale

- Browser-native storage.
- Supports structured data.
- Suitable for larger conversation histories.
- No custom database server required.

### Consequences

- Conversations are stored locally in the browser.
- Data is not automatically synchronized across devices.
- Storage errors and schema changes require handling.

---

## ADR-007: Vitest and Angular TestBed

**Status:** Accepted

### Context

The project requires automated testing for Angular components, services, application state, and interactions between application layers.

### Decision

Use Vitest as the test runner and Angular TestBed as the Angular testing utility.

Use the same testing foundation for unit and integration tests.

### Rationale

- Modern test execution.
- Angular testing environment support.
- Component and service testing.
- Mocking external dependencies.

### Consequences

- Unit tests validate isolated application behavior.
- Integration tests validate interactions between components and services.
- Firebase AI Logic is mocked in routine automated tests.
- Playwright is used separately for browser-based E2E testing.

---

## ADR-008: ESLint and Prettier

**Status:** Accepted

### Context

Consistent formatting and static code analysis are necessary as the application grows.

### Decision

Use Angular ESLint for code quality and Prettier for formatting.

### Rationale

- Consistent code conventions.
- Early detection of potential issues.
- Automated formatting.
- Integration with GitHub Actions.

### Consequences

- `npm run lint` validates code quality.
- `npm run format` automatically formats supported files.
- `npm run format:check` validates formatting without modifying files.

---

## ADR-009: GitHub Actions for Continuous Integration

**Status:** Accepted

### Context

Code changes and pull requests require automated validation before merging.

### Decision

Use GitHub Actions for CI.

### Pipeline responsibilities

1. Install dependencies using `npm ci`.
2. Validate formatting with Prettier.
3. Run ESLint.
4. Execute unit and integration tests.
5. Build the Angular production application.

### Consequences

- Pull requests targeting `main` and `develop` trigger validation.
- CI and deployment remain separate workflows.
- Failed checks must be resolved before merging.

---

## ADR-010: AWS S3 and CloudFront for Production Hosting

**Status:** Accepted

### Context

The application is a frontend-only Angular application and does not require a continuously running application server.

### Decision

Use Amazon S3 and CloudFront for production static hosting.

### Rationale

- Static application hosting.
- CDN distribution.
- HTTPS support.
- Private S3 origin through CloudFront Origin Access Control.

### Consequences

- Angular production build output is deployed to S3.
- CloudFront distributes application assets.
- GitHub Actions authenticates to AWS using OIDC.
- SPA routing and caching policies must be configured.

---

## ADR-011: Separate CI and CD Workflows

**Status:** Accepted

### Context

Application validation and deployment have different responsibilities and permissions.

### Decision

Maintain separate GitHub Actions workflows for CI and deployment.

### Rationale

- Independent validation and deployment.
- Reduced deployment permissions in CI.
- Easier troubleshooting.
- Clearer workflow responsibilities.

### Consequences

- `ci.yml` handles formatting, linting, tests, and builds.
- `deploy.yml` handles application deployment.
- AWS credentials are not required by the CI workflow.

---

## Adding New Architecture Decisions

Use the following template when introducing a new architectural decision.

### ADR-XXX: Decision Title

**Status:** Proposed / Accepted / Superseded

#### Context

Describe the problem or requirement.

#### Decision

Describe the selected approach.

#### Rationale

Explain why this approach was selected.

#### Consequences

Document benefits, limitations, and implementation implications.

---

## Maintenance Guidelines

- Record significant architectural decisions.
- Update existing ADRs when decisions change.
- Do not silently replace accepted decisions.
- Mark replaced decisions as superseded.
- Link related implementation documentation where appropriate.