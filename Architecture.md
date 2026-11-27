# System Architecture

## 1. Overview

AI Chat Assistant is a frontend-only conversational AI application built using Angular 22 and Google Gemini.

The application communicates with Gemini through Firebase AI Logic, a managed Firebase service. No custom Node.js, Express, or NestJS backend is required.

The architecture separates the user interface, application state, AI integration, browser persistence, and deployment infrastructure.

## 2. High-Level Architecture

```mermaid
flowchart TD
    USER[User]
    subgraph BROWSER[Browser]
        UI[Angular 22 Application]
        STATE[Signals-based State]
        STORAGE[(IndexedDB)]
        UI <--> STATE
        STATE <--> STORAGE
    end

    FIREBASE[Firebase AI Logic]
    APP_CHECK[Firebase App Check]
    GEMINI[Google Gemini]

    USER <--> UI
    UI --> APP_CHECK
    UI <--> FIREBASE
    FIREBASE <--> GEMINI

    subgraph DEPLOYMENT[Deployment Infrastructure]
        GITHUB[GitHub Repository]
        ACTIONS[GitHub Actions]
        S3[Amazon S3]
        CF[CloudFront]
        GITHUB --> ACTIONS
        ACTIONS --> S3
        S3 --> CF
    end

    CF --> USER
```

## 3. Architecture Components

### 3.1 Frontend – Angular 22

Responsible for:
- Rendering the chat interface.
- Managing user interactions.
- Displaying user and assistant messages.
- Handling conversation state.
- Managing loading and error states.
- Communicating with Firebase AI Logic.

### 3.2 Application State – Angular Signals

Angular Signals manage reactive application state.

Responsibilities:
- Current conversation.
- Message collections.
- Loading indicators.
- Assistant response status.
- UI state synchronization.

RxJS is used where asynchronous stream composition and cancellation are useful.

### 3.3 AI Integration – Firebase AI Logic

Firebase AI Logic provides managed browser-to-Gemini integration.

Responsibilities:
- Model configuration.
- Chat session management.
- Multi-turn conversational context.
- Streaming responses.
- Error and safety handling.

### 3.4 AI Model – Google Gemini

Gemini handles natural-language understanding and response generation.

The Angular application communicates with Gemini through Firebase AI Logic rather than maintaining a custom backend.

### 3.5 Application Protection – Firebase App Check

Firebase App Check helps protect supported Firebase services from unauthorized clients.

Responsibilities:
- Application verification.
- App Check token integration.
- Service enforcement.

### 3.6 Browser Persistence – IndexedDB

IndexedDB provides local browser storage.

Responsibilities:
- Persist conversations.
- Restore conversation history.
- Store conversation metadata.
- Support conversation CRUD operations.

**Limitation:** IndexedDB data belongs to the browser profile. It does not provide cross-device synchronization or server-side backups.

## 4. Deployment Architecture

### Production Hosting

The planned production hosting architecture uses Amazon S3 and CloudFront.

| Component | Responsibility |
|---|---|
| Amazon S3 | Stores static Angular build artifacts |
| CloudFront | CDN and HTTPS delivery |
| Origin Access Control | Restricts direct access to the S3 origin |
| GitHub Actions | Automates validation and deployment |
| AWS IAM OIDC | Provides short-lived deployment credentials |

### Deployment Flow

```text
Developer
    |
    v
GitHub Repository
    |
    v
GitHub Actions
    |
    v
Angular Production Build
    |
    v
Amazon S3
    |
    v
CloudFront
    |
    v
End Users
```

## 5. Containerization Architecture

Docker supports local development and production-container validation.

- Docker provides a consistent container environment.
- Docker Compose simplifies local development.
- Nginx serves the production Angular build.
- Angular SPA fallback is configured through Nginx.

Docker is not required for the planned S3 and CloudFront static hosting architecture.

## 6. Architecture Constraints

| Area | Decision |
|---|---|
| Custom backend | Not required |
| Frontend framework | Angular 22 |
| UI library | No Angular Material |
| Styling | Tailwind CSS 4 |
| State management | Angular Signals |
| AI provider | Google Gemini |
| AI integration | Firebase AI Logic |
| Application protection | Firebase App Check |
| Browser persistence | IndexedDB |
| Production hosting | AWS S3 + CloudFront |
| CI/CD | GitHub Actions |

## 7. Architectural Principles

1. Keep AI-provider integration behind an Angular service.
2. Keep UI components focused on presentation and interaction.
3. Use Signals for synchronous application state.
4. Use RxJS where asynchronous stream composition is beneficial.
5. Avoid unnecessary state-management libraries.
6. Keep secrets out of source control and browser bundles.
7. Separate development infrastructure from production hosting.
8. Prefer modular, maintainable, and testable components.

## 8. Architecture Evolution

This architecture is the intended target architecture.

Implementation details may evolve as the project progresses. Architectural changes should be documented with their rationale, alternatives, and impact.

See [Architecture Decisions](Architecture-Decisions) for significant technical decisions.

---

**Document:** System Architecture  
**Project:** AI Chat Assistant  
**Status:** Target architecture – implementation in progress