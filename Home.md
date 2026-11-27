# AI Chat Assistant

A production-oriented, frontend-only conversational AI application built with **Angular 22, TypeScript, Tailwind CSS 4, and Google Gemini**.

The project demonstrates modern frontend engineering practices, AI integration, automated testing, containerization, and cloud deployment.

## Project Overview

The AI Chat Assistant aims to provide a modern conversational experience with:

- Streaming AI responses.
- Multi-turn conversational context.
- Conversation management.
- Browser-based conversation persistence.
- Responsive chat interface.
- Secure managed AI integration.
- Automated quality checks and CI/CD.

### Project Objectives

1. Build a modern Angular application using standalone architecture.
2. Integrate Google Gemini through Firebase AI Logic.
3. Implement Signals-based application state.
4. Develop a responsive conversational interface.
5. Implement browser-based persistence using IndexedDB.
6. Establish automated testing and code quality standards.
7. Automate CI using GitHub Actions.
8. Deploy the production application using AWS S3 and CloudFront.

## Technology Stack

| Category | Technology |
|---|---|
| Frontend Framework | Angular 22 |
| Language | TypeScript |
| Styling | Tailwind CSS 4 |
| State Management | Angular Signals |
| Reactive Programming | RxJS |
| AI Model | Google Gemini |
| AI Integration | Firebase AI Logic |
| Application Protection | Firebase App Check |
| Browser Persistence | IndexedDB |
| Unit Testing | Vitest |
| Angular Testing | Angular TestBed |
| Integration Testing | Vitest + TestBed |
| E2E Testing | Playwright |
| Code Quality | ESLint / Angular ESLint |
| Code Formatting | Prettier |
| Containerization | Docker / Docker Compose |
| Production Web Server | Nginx |
| CI/CD | GitHub Actions |
| Cloud Hosting | AWS S3 + CloudFront |

**UI decision:** Angular Material is intentionally excluded. Tailwind CSS 4 is the primary styling system.

## Architecture Overview

```text
User
 |
 v
Angular 22 Application
 |
 |-- Chat Interface
 |-- Conversation Management
 |-- Signals-based State
 |-- Persistence Services
 |
 v
Firebase AI Logic
 |
 v
Google Gemini

GitHub Repository
 |
 v
GitHub Actions
 |
 |-- Prettier
 |-- ESLint
 |-- Unit / Integration Tests
 |-- Production Build
 |
 v
Validated Application

Production Deployment (planned)
 |
 v
AWS S3 + CloudFront
```

**Backend architecture:** No custom Node.js, Express, or NestJS backend is planned. Firebase AI Logic provides managed browser-to-Gemini integration.

## Project Development Phases

| Phase | Description |
|---|---|
| Phase 1 | Repository and development foundation |
| Phase 2 | Chat UI and frontend architecture |
| Phase 3 | Gemini integration |
| Phase 4 | Conversation management and advanced UX |
| Phase 5 | Testing, accessibility, and quality |
| Phase 6 | GitHub Actions CI |
| Phase 7 | AWS production deployment |

Refer to the project's `learning_plan.md` and `progress.md` for detailed tasks and implementation progress.

## Documentation

### Engineering

- [Angular Architecture](Angular-Architecture)
- [AI Integration](AI-Integration)
- [Testing Strategy](Testing-Strategy)
- [Code Quality](Code-Quality)
- [Architecture Decisions](Architecture-Decisions)

### Development

- [Development Setup](Development-Setup)
- [Docker](Docker)
- [Git Workflow](Git-Workflow)

### DevOps

- [GitHub Actions](GitHub-Actions)
- [AWS Deployment](AWS-Deployment)

### Knowledge Base

- [Troubleshooting](Troubleshooting)
- [Learning Notes](Learning-Notes)

## Project Principles

- Frontend-first architecture.
- No custom backend.
- Separation of UI, business logic, and AI integration.
- Signals for application state management.
- Automated testing and quality validation.
- Secure handling of AI integration.
- Incremental development through feature branches.
- Documentation alongside implementation.