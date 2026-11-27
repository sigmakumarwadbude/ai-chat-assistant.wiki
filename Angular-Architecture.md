# Angular Architecture

## 1. Overview

AI Chat Assistant is built using Angular 22 with standalone architecture.

The application follows a feature-oriented structure that separates UI components, business logic, application state, and external integrations.

### Architectural principles

- Standalone Angular components.
- Feature-based application organization.
- Signals-based state management.
- RxJS for asynchronous stream composition.
- Dependency injection for service management.
- Separation of presentation and business logic.
- Reusable shared components.
- No custom backend.

## 2. Technology Stack

| Area | Technology |
|---|---|
| Framework | Angular 22 |
| Language | TypeScript |
| Component architecture | Standalone |
| State management | Angular Signals |
| Reactive programming | RxJS |
| Styling | Tailwind CSS 4 |
| Routing | Angular Router |
| Dependency injection | Angular DI |
| Unit testing | Vitest |
| Angular testing utilities | TestBed |

## 3. Application Structure

Recommended application structure:

```text
src/
└── app/
    ├── core/
    │   ├── models/
    │   ├── services/
    │   └── config/
    │
    ├── features/
    │   └── chat/
    │       ├── components/
    │       │   ├── chat-sidebar/
    │       │   ├── chat-window/
    │       │   ├── chat-message/
    │       │   ├── chat-input/
    │       │   └── typing-indicator/
    │       │
    │       ├── pages/
    │       ├── services/
    │       └── models/
    │
    ├── shared/
    │   ├── components/
    │   ├── directives/
    │   └── pipes/
    │
    ├── app.config.ts
    ├── app.routes.ts
    └── app.ts
```

### Core

Contains application-wide functionality.

Responsibilities:
- Shared application services.
- Global configuration.
- Common models.
- Application-level infrastructure.

### Features

Contains business functionality organized by feature.

The chat feature owns:
- Chat interface components.
- Conversation interactions.
- Chat-specific services.
- Chat models.

### Shared

Contains reusable UI elements and utilities that are not specific to a single feature.

Examples:
- Reusable buttons.
- Loading indicators.
- Shared directives.
- Formatting pipes.

## 4. Component Architecture

The chat interface is divided into focused standalone components.

| Component | Responsibility |
|---|---|
| ChatSidebarComponent | Conversation navigation |
| ChatWindowComponent | Message list and conversation display |
| ChatMessageComponent | Individual message rendering |
| ChatInputComponent | User message composition |
| TypingIndicatorComponent | Assistant response loading state |

### Component communication

Angular Signals and component inputs/outputs are used to communicate application state and user interactions.

```text
ChatSidebarComponent
        |
        v
Conversation State
        |
        v
ChatWindowComponent
        |
        v
ChatMessageComponent

ChatInputComponent
        |
        v
Message Submission
        |
        v
Chat Service
```

Components should focus on presentation and user interaction rather than directly managing external AI-provider operations.

## 5. State Management — Angular Signals

Angular Signals provide reactive state management.

They are suitable for:
- Current conversation.
- Message collections.
- Loading states.
- Error states.
- Selected conversation.
- UI preferences.

### Signal types

| API | Purpose |
|---|---|
| `signal()` | Writable reactive state |
| `computed()` | Derived reactive state |
| `effect()` | Synchronize reactive state with side effects |
| `input()` | Signal-based component inputs |
| `output()` | Component event communication |

### Example

```typescript
import { computed, signal } from '@angular/core';

export class ChatStateService {
  readonly messages = signal<ChatMessage[]>([]);

  readonly isLoading = signal(false);

  readonly messageCount = computed(
    () => this.messages().length
  );

  addMessage(message: ChatMessage): void {
    this.messages.update(messages => [
      ...messages,
      message
    ]);
  }
}
```

### Guidelines

- Prefer readonly signal exposure when consumers should not modify state.
- Use `computed()` for derived state.
- Keep state updates predictable.
- Avoid unnecessary duplication of derived values.
- Use effects only when synchronization or side effects are necessary.

## 6. RxJS Integration

RxJS complements Signals for asynchronous operations and stream processing.

Potential use cases:
- Streaming AI responses.
- Cancellation.
- Debouncing user input.
- Combining asynchronous operations.
- Handling event streams.

### Signals and RxJS

| Signals | RxJS |
|---|---|
| Synchronous reactive state | Asynchronous stream composition |
| Current application values | Sequences of events or values |
| Computed state | Stream transformations |
| UI state | Streaming and cancellation workflows |

Use `toSignal()` when an Observable needs to be consumed as reactive state.

Use `toObservable()` when a Signal needs to participate in an RxJS workflow.

Avoid introducing RxJS complexity when a Signal is sufficient.

## 7. Service Architecture

Services encapsulate application logic and external integrations.

Recommended responsibilities:

| Service | Responsibility |
|---|---|
| ChatStateService | Chat application state |
| ChatService | Message and conversation operations |
| AIService | Gemini communication through Firebase AI Logic |
| ConversationService | Conversation persistence |
| StorageService | IndexedDB operations |

Services should have clearly defined responsibilities and should not duplicate component presentation logic.

## 8. Dependency Injection

Angular dependency injection manages service instances and dependencies.

Example:

```typescript
import { Injectable, signal } from '@angular/core';

@Injectable({
  providedIn: 'root'
})
export class ChatStateService {
  readonly isLoading = signal(false);
}
```

Use `inject()` for dependency injection where appropriate.

## 9. Routing

Angular Router manages application navigation.

Potential routes:

| Route | Purpose |
|---|---|
| `/` | Main chat application |
| `/chat/:id` | Specific conversation |

Use lazy loading for feature routes when application complexity justifies it.

## 10. Application Configuration

`app.config.ts` contains application-level providers and configuration.

Responsibilities include:
- Router providers.
- Firebase initialization where applicable.
- Application-wide dependency providers.
- Other required Angular providers.

Keep environment-specific configuration separate from application business logic.

## 11. AI Integration Flow

The Angular application communicates with Gemini through Firebase AI Logic.

```text
ChatInputComponent
        |
        v
ChatService
        |
        v
AIService
        |
        v
Firebase AI Logic
        |
        v
Google Gemini
        |
        v
Streaming Response
        |
        v
Chat State Service
        |
        v
ChatWindowComponent
```

The AI integration is isolated behind a service so that UI components remain independent of provider-specific SDK details.

## 12. Persistence Architecture

IndexedDB is planned for browser-based conversation persistence.

```text
Angular Components
        |
        v
ConversationService
        |
        v
StorageService
        |
        v
IndexedDB
```

Persistence responsibilities:
- Save conversations.
- Restore conversation history.
- Update conversation metadata.
- Delete conversations.

Browser storage does not provide automatic cross-device synchronization.

## 13. Testing Strategy

The Angular architecture supports three testing levels.

| Level | Tool | Scope |
|---|---|---|
| Unit | Vitest | Individual components and services |
| Integration | Vitest + TestBed | Interactions between Angular components and services |
| E2E | Playwright | Complete browser workflows |

Mock external AI integrations in routine automated tests.

## 14. Architecture Guidelines

- Keep components focused and reusable.
- Keep business logic in services.
- Use Signals for appropriate application state.
- Use RxJS for asynchronous stream processing.
- Avoid direct SDK calls from presentation components.
- Keep persistence behind service abstractions.
- Use standalone components.
- Prefer explicit component communication.
- Keep external integrations isolated.
- Write tests alongside implementation.

## 15. Related Documentation

- [Architecture](Architecture)
- [AI Integration](AI-Integration)
- [Testing Strategy](Testing-Strategy)
- [Code Quality](Code-Quality)
- [Architecture Decisions](Architecture-Decisions)
- [Development Setup](Development-Setup)