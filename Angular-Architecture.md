<html>
<body>
<!--StartFragment--><h1><span>Angular Architecture</span></h1><h2><span>1. Overview</span></h2><p><span>The AI Chat Assistant frontend is built using Angular 22 and TypeScript.</span></p><p><span>The application follows standalone Angular architecture with a feature-oriented folder structure.</span></p><p><span>The architecture emphasizes:</span></p><ul><li><p><span>Component reusability.</span></p></li><li><p><span>Separation of concerns.</span></p></li><li><p><span>Signals-based state management.</span></p></li><li><p><span>Reactive programming with RxJS.</span></p></li><li><p><span>Maintainable and testable services.</span></p></li><li><p><span>Lazy loading where appropriate.</span></p></li></ul><p><span>Angular Material is intentionally excluded. Tailwind CSS 4 is used for styling.</span></p><h2><span>2. Architectural Approach</span></h2><p><span>The application uses a feature-oriented architecture.</span></p><pre><code><span>src/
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
    └── app.routes.ts</span></code></pre><h2><span>3. Core Layer</span></h2><p><span>The Core layer contains application-wide functionality.</span></p><h3><span>Models</span></h3><p><span>Contains shared interfaces and types.</span></p><p><span>Examples:</span></p><ul><li><p><span>ChatMessage</span></p></li><li><p><span>Conversation</span></p></li><li><p><span>Application configuration types</span></p></li></ul><h3><span>Services</span></h3><p><span>Contains services shared across multiple features.</span></p><p><span>Examples:</span></p><ul><li><p><span>Application-level configuration.</span></p></li><li><p><span>Shared utilities.</span></p></li><li><p><span>Cross-feature functionality.</span></p></li></ul><h3><span>Config</span></h3><p><span>Contains application-level configuration and constants.</span></p><h2><span>4. Feature Layer</span></h2><p><span>The Features layer organizes functionality by business capability.</span></p><h3><span>Chat Feature</span></h3><p><span>The Chat feature contains the primary conversational experience.</span></p><h4><span>Chat Sidebar</span></h4><p><span>Responsibilities:</span></p><ul><li><p><span>Display conversations.</span></p></li><li><p><span>Support conversation selection.</span></p></li><li><p><span>Provide conversation navigation.</span></p></li></ul><h4><span>Chat Window</span></h4><p><span>Responsibilities:</span></p><ul><li><p><span>Display the active conversation.</span></p></li><li><p><span>Render the message list.</span></p></li><li><p><span>Maintain the conversation presentation.</span></p></li></ul><h4><span>Chat Message</span></h4><p><span>Responsibilities:</span></p><ul><li><p><span>Render individual user messages.</span></p></li><li><p><span>Render assistant responses.</span></p></li><li><p><span>Support different message presentation states.</span></p></li></ul><h4><span>Chat Input</span></h4><p><span>Responsibilities:</span></p><ul><li><p><span>Capture user prompts.</span></p></li><li><p><span>Handle message submission.</span></p></li><li><p><span>Support keyboard interactions.</span></p></li><li><p><span>Handle disabled and loading states.</span></p></li></ul><h4><span>Typing Indicator</span></h4><p><span>Responsibilities:</span></p><ul><li><p><span>Communicate assistant response activity.</span></p></li><li><p><span>Display the loading or generation state.</span></p></li></ul><h2><span>5. Shared Layer</span></h2><p><span>The Shared layer contains reusable UI and utility building blocks.</span></p><p><span>It includes:</span></p><ul><li><p><span>Reusable components.</span></p></li><li><p><span>Custom directives.</span></p></li><li><p><span>Custom pipes.</span></p></li></ul><p><span>Shared functionality should not depend on individual feature implementations.</span></p><h2><span>6. Standalone Components</span></h2><p><span>The application uses Angular standalone architecture.</span></p><p><span>Standalone components manage their own dependencies through component imports.</span></p><p><span>Benefits:</span></p><ul><li><p><span>No requirement for NgModules.</span></p></li><li><p><span>Explicit dependency declarations.</span></p></li><li><p><span>Better feature isolation.</span></p></li><li><p><span>Simplified lazy loading.</span></p></li><li><p><span>Easier component testing.</span></p></li></ul><h2><span>7. State Management – Angular Signals</span></h2><p><span>Angular Signals are the primary approach for synchronous application state.</span></p><p><span>Common reactive primitives:</span></p>
API | Purpose
-- | --
signal() | Create writable reactive state
computed() | Derive state from other signals
effect() | Synchronize reactive side effects
input() | Declare signal-based component inputs
output() | Declare component outputs
model() | Create a writable model input

<p><span>Prefer explicit component contracts over unnecessary shared state.</span></p><h2><span>12. Development Conventions</span></h2><ol start="1"><li><p><span>Use standalone components.</span></p></li><li><p><span>Organize code by feature.</span></p></li><li><p><span>Keep components focused and reusable.</span></p></li><li><p><span>Keep business logic inside services.</span></p></li><li><p><span>Use Signals for synchronous state.</span></p></li><li><p><span>Use RxJS for suitable asynchronous stream operations.</span></p></li><li><p><span>Avoid unnecessary state-management libraries.</span></p></li><li><p><span>Use TypeScript interfaces for domain models.</span></p></li><li><p><span>Follow Angular accessibility recommendations.</span></p></li><li><p><span>Write unit tests for important component and service behavior.</span></p></li></ol><h2><span>13. Related Documentation</span></h2><ul><li><p><a href="Home"><span>Home</span></a></p></li><li><p><a href="Architecture"><span>System Architecture</span></a></p></li><li><p><a href="Development-Setup"><span>Development Setup</span></a></p></li><li><p><a href="AI-Integration"><span>AI Integration</span></a></p></li><li><p><a href="Learning-Notes"><span>Learning Notes</span></a></p></li></ul><div><hr></div><p><strong><span>Project:</span></strong><span> AI Chat Assistant</span><br><strong><span>Document:</span></strong><span> Angular Architecture</span><br><strong><span>Framework:</span></strong><span> Angular 22</span><br><strong><span>Status:</span></strong><span> Architecture and implementation evolve together</span></p><!--EndFragment-->
</body>
</html># Angular Architecture

## 1. Overview

The AI Chat Assistant frontend is built using Angular 22 and TypeScript.

The application follows standalone Angular architecture with a feature-oriented folder structure.

The architecture emphasizes:
- Component reusability.
- Separation of concerns.
- Signals-based state management.
- Reactive programming with RxJS.
- Maintainable and testable services.
- Lazy loading where appropriate.

Angular Material is intentionally excluded. Tailwind CSS 4 is used for styling.

## 2. Architectural Approach

The application uses a feature-oriented architecture.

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
    └── app.routes.ts
```

## 3. Core Layer

The Core layer contains application-wide functionality.

### Models

Contains shared interfaces and types.

Examples:
- ChatMessage
- Conversation
- Application configuration types

### Services

Contains services shared across multiple features.

Examples:
- Application-level configuration.
- Shared utilities.
- Cross-feature functionality.

### Config

Contains application-level configuration and constants.

## 4. Feature Layer

The Features layer organizes functionality by business capability.

### Chat Feature

The Chat feature contains the primary conversational experience.

#### Chat Sidebar

Responsibilities:
- Display conversations.
- Support conversation selection.
- Provide conversation navigation.

#### Chat Window

Responsibilities:
- Display the active conversation.
- Render the message list.
- Maintain the conversation presentation.

#### Chat Message

Responsibilities:
- Render individual user messages.
- Render assistant responses.
- Support different message presentation states.

#### Chat Input

Responsibilities:
- Capture user prompts.
- Handle message submission.
- Support keyboard interactions.
- Handle disabled and loading states.

#### Typing Indicator

Responsibilities:
- Communicate assistant response activity.
- Display the loading or generation state.

## 5. Shared Layer

The Shared layer contains reusable UI and utility building blocks.

It includes:
- Reusable components.
- Custom directives.
- Custom pipes.

Shared functionality should not depend on individual feature implementations.

## 6. Standalone Components

The application uses Angular standalone architecture.

Standalone components manage their own dependencies through component imports.

Benefits:
- No requirement for NgModules.
- Explicit dependency declarations.
- Better feature isolation.
- Simplified lazy loading.
- Easier component testing.

## 7. State Management – Angular Signals

Angular Signals are the primary approach for synchronous application state.

Common reactive primitives:

| API | Purpose |
|---|---|
| signal() | Create writable reactive state |
| computed() | Derive state from other signals |
| effect() | Synchronize reactive side effects |
| input() | Declare signal-based component inputs |
| output() | Declare component outputs |
| model() | Create a writable model input |

Example:

```typescript
import { computed, signal } from '@angular/core';

export class ChatStateService {
  readonly messages = signal<ChatMessage[]>([]);

  readonly messageCount = computed(
    () => this.messages().length
  );

  addMessage(message: ChatMessage): void {
    this.messages.update(current => [
      ...current,
      message
    ]);
  }
}
```

Signals help keep application state reactive and predictable.

## 8. Reactive Programming – RxJS

RxJS is used where asynchronous event composition and stream processing are beneficial.

Typical use cases:
- Streaming AI responses.
- Asynchronous operations.
- Cancellation.
- Event composition.
- Debouncing user input where appropriate.

Useful operators include:

| Operator | Purpose |
|---|---|
| switchMap | Switch to a new observable |
| mergeMap | Process concurrent inner observables |
| concatMap | Process operations sequentially |
| catchError | Handle observable errors |
| debounceTime | Delay emissions until input settles |
| takeUntil | Stop subscriptions based on another observable |

Signals and RxJS complement each other rather than replacing one another.

## 9. Dependency Injection and Services

Services encapsulate reusable business logic and external integrations.

Responsibilities include:
- Conversation management.
- Chat state management.
- AI-provider communication.
- Browser persistence.
- Application configuration.

Components should focus primarily on presentation and user interaction.

AI-provider access should remain behind a dedicated Angular service rather than being implemented directly inside UI components.

## 10. Routing

The application uses Angular Router.

Routing responsibilities:
- Application navigation.
- Feature-level route organization.
- Lazy loading where beneficial.
- Route-level configuration.

Route definitions are maintained in:

```text
app.routes.ts
```

Application-wide providers and configuration are maintained in:

```text
app.config.ts
```

## 11. Component Communication

Component communication should use Angular's modern input/output APIs where appropriate.

| Mechanism | Use case |
|---|---|
| input() | Parent-to-child data |
| output() | Child-to-parent events |
| model() | Two-way component state |
| Signals service | Shared reactive state |

Prefer explicit component contracts over unnecessary shared state.

## 12. Development Conventions

1. Use standalone components.
2. Organize code by feature.
3. Keep components focused and reusable.
4. Keep business logic inside services.
5. Use Signals for synchronous state.
6. Use RxJS for suitable asynchronous stream operations.
7. Avoid unnecessary state-management libraries.
8. Use TypeScript interfaces for domain models.
9. Follow Angular accessibility recommendations.
10. Write unit tests for important component and service behavior.

## 13. Related Documentation

- [[Home](https://github.com/sigmakumarwadbude/ai-chat-assistant/wiki/Home)](Home)
- [[System Architecture](https://github.com/sigmakumarwadbude/ai-chat-assistant/wiki/Architecture)](Architecture)
- [[Development Setup](https://github.com/sigmakumarwadbude/ai-chat-assistant/wiki/Development-Setup)](Development-Setup)
- [[AI Integration](https://github.com/sigmakumarwadbude/ai-chat-assistant/wiki/AI-Integration)](AI-Integration)
- [[Learning Notes](https://github.com/sigmakumarwadbude/ai-chat-assistant/wiki/Learning-Notes)](Learning-Notes)

---

**Project:** AI Chat Assistant  
**Document:** Angular Architecture  
**Framework:** Angular 22  
**Status:** Architecture and implementation evolve together