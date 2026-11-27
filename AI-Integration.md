# AI Integration

## 1. Overview

AI Chat Assistant uses Google Gemini as its Large Language Model (LLM).

The Angular 22 frontend communicates with Gemini through Firebase AI Logic, a managed Firebase service.

No custom Node.js, Express, or NestJS backend is required.

### Integration architecture

```mermaid
flowchart TD
    USER[User]
    UI[Angular Chat UI]
    SERVICE[Angular AI Service]
    FIREBASE[Firebase AI Logic]
    CHECK[Firebase App Check]
    GEMINI[Google Gemini]
    STATE[Angular Signals]

    USER --> UI
    UI --> SERVICE
    SERVICE --> FIREBASE
    SERVICE --> CHECK
    CHECK --> FIREBASE
    FIREBASE --> GEMINI
    GEMINI --> FIREBASE
    FIREBASE --> SERVICE
    SERVICE --> STATE
    STATE --> UI
```

## 2. Technology Stack

| Component | Technology | Responsibility |
|---|---|---|
| Frontend | Angular 22 | User interface |
| Language | TypeScript | Application development |
| AI Provider | Google Gemini | Response generation |
| AI Integration | Firebase AI Logic | Managed browser-to-AI integration |
| Application Protection | Firebase App Check | Application verification |
| State Management | Angular Signals | Reactive UI state |
| Async Processing | RxJS | Stream composition where useful |

## 3. Firebase Project Setup

The integration requires a Firebase project.

Planned configuration steps:

1. Create a Firebase project.
2. Register an Angular web application.
3. Enable Firebase AI Logic.
4. Select Gemini Developer API as the provider.
5. Configure the required Gemini model.
6. Configure Firebase App Check.
7. Initialize the Firebase SDK in Angular.
8. Verify the application can communicate with the configured AI service.

## 4. Firebase AI Logic

Firebase AI Logic provides the managed integration between the browser application and Gemini.

Responsibilities:

- Model initialization.
- Generation configuration.
- Chat session management.
- Multi-turn conversations.
- Streaming response generation.
- Error handling.

The Angular application should access Firebase AI Logic through a dedicated service.

### Suggested service structure

```text
src/app/
├── core/
│   └── services/
│       └── ai/
│           ├── ai.service.ts
│           └── ai.models.ts
```

The AI service should encapsulate provider-specific implementation details.

UI components should not directly initialize or communicate with the Gemini model.

## 5. Gemini Model Configuration

The application will use configurable model generation settings.

Important configuration parameters include:

| Parameter | Purpose |
|---|---|
| Model | Selects the Gemini model |
| System Instructions | Defines assistant behavior |
| Temperature | Controls response variability |
| Maximum Output Tokens | Limits generated response length |
| Safety Settings | Configures supported safety behavior |

Generation settings should be centralized rather than scattered across UI components.

Exact model identifiers and supported settings should be verified against the Firebase AI Logic documentation when implementing the integration.

## 6. Multi-turn Conversations

A conversational AI assistant must retain relevant context between messages.

Example:

```text
User: What is Angular Signals?

Assistant: Angular Signals provide reactive state management.

User: Can you show an example?

Assistant: Here is an example of using signal()
and computed() in Angular.
```

The second question depends on the preceding conversation.

Planned responsibilities:

- Maintain a chat session.
- Preserve conversation context.
- Associate messages with the correct conversation.
- Handle session lifecycle.
- Support new conversations independently.

## 7. Streaming Responses

The application will support progressive AI response rendering.

### Expected workflow

```mermaid
sequenceDiagram
    participant U as User
    participant UI as Angular UI
    participant AI as AI Service
    participant F as Firebase AI Logic
    participant G as Gemini

    U->>UI: Submit prompt
    UI->>AI: Send message
    AI->>F: Start streaming request
    F->>G: Generate response

    loop Response chunks
        G-->>F: Generated chunk
        F-->>AI: Stream chunk
        AI-->>UI: Update response
    end

    UI-->>U: Display completed response
```

Expected UI behavior:

- Display a loading indicator.
- Receive response chunks.
- Update the existing assistant message.
- Render the response progressively.
- Mark generation as completed.
- Handle stream interruption and cancellation where supported.

## 8. Application State Management

Angular Signals will manage the AI interaction state.

Suggested state properties:

| State | Purpose |
|---|---|
| messages | Current conversation messages |
| isLoading | Request processing status |
| isStreaming | Streaming response status |
| error | Current error information |
| activeConversation | Selected conversation |

RxJS may be used where asynchronous stream composition and cancellation are beneficial.

## 9. Firebase App Check

Firebase App Check helps protect supported Firebase resources from unauthorized clients.

Planned configuration:

1. Register the application with an appropriate App Check provider.
2. Configure the development workflow.
3. Initialize App Check in Angular.
4. Verify token integration.
5. Enable enforcement for the relevant Firebase service.
6. Monitor verification failures.

Development and production environments should use appropriate App Check configurations.

## 10. Security Considerations

### API key protection

- Never place a Gemini Developer API key in Angular source code.
- Never expose provider secrets in browser-delivered environment files.
- Treat Firebase web configuration as public client configuration, not as a secret.
- Apply appropriate API restrictions and quotas.

### Application protection

- Configure Firebase App Check.
- Enforce App Check for supported services.
- Monitor usage and unexpected requests.
- Avoid sending sensitive personal information in prompts without an approved data-handling policy.

### Error handling

The application should handle:

- Network failures.
- Authentication and authorization errors.
- Quota exhaustion.
- Safety-related response blocks.
- Invalid model configuration.
- Streaming interruptions.
- Request cancellation.

Errors should be presented clearly without leaving the chat interface in a loading state.

## 11. Testing Strategy

The AI integration should be testable independently of the UI.

Planned testing approach:

- Mock Firebase AI Logic in unit tests.
- Test AI service behavior.
- Test multi-turn context handling.
- Test streaming state updates.
- Test error handling.
- Test cancellation behavior.
- Avoid consuming live Gemini quota in routine automated tests.

## 12. Implementation Milestones

| Milestone | Deliverable |
|---|---|
| 1 | Firebase project configuration |
| 2 | Firebase AI Logic initialization |
| 3 | Angular AI service |
| 4 | Gemini model configuration |
| 5 | Multi-turn conversations |
| 6 | Streaming responses |
| 7 | Firebase App Check |
| 8 | Error handling and testing |

## 13. Related Documentation

- [Home](Home)
- [System Architecture](Architecture)
- [Angular Architecture](Angular-Architecture)
- [Development Setup](Development-Setup)
- [Learning Notes](Learning-Notes)
- [Troubleshooting](Troubleshooting)
- [Architecture Decisions](Architecture-Decisions)

---

**Project:** AI Chat Assistant  
**Document:** AI Integration  
**AI Provider:** Google Gemini  
**Integration:** Firebase AI Logic  
**Status:** Planned – implementation pending