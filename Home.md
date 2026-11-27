# AI Chat Assistant

A production-oriented, frontend-only conversational AI application built with Angular 22, TypeScript, Tailwind CSS 4, and Google Gemini.

## Project Overview

The AI Chat Assistant aims to provide a modern conversational experience with streaming AI responses, conversation management, and persistent chat history.

The project focuses on modern frontend engineering practices, cloud-based AI integration, automated testing, and production deployment.

## Technology Stack

| Category | Technology |
|---|---|
| Frontend | Angular 22 |
| Language | TypeScript |
| Styling | Tailwind CSS 4 |
| State Management | Angular Signals |
| Reactive Programming | RxJS |
| AI Model | Google Gemini |
| AI Integration | Firebase AI Logic |
| Application Protection | Firebase App Check |
| Browser Storage | IndexedDB |
| Testing | Angular Testing, Jasmine, Playwright |
| Containerization | Docker, Docker Compose |
| CI/CD | GitHub Actions |
| Cloud Hosting | AWS S3 + CloudFront |

## Architecture Principles

- Standalone Angular architecture.
- Signals-based state management.
- Component-driven UI development.
- Separation of presentation and business logic.
- Managed AI integration without a custom backend.
- Secure browser-to-AI communication using Firebase AI Logic and App Check.
- Automated build and deployment pipelines.
- Responsive and accessible user experience.

## Project Architecture

```text
                 Browser
                    |
                    v
             Angular 22 App
                    |
          +---------+---------+
          |         |         |
       Chat UI   Signals   IndexedDB
          |
          v
     Firebase AI Logic
          |
          v
       Gemini AI


       GitHub Repository
              |
              v
        GitHub Actions
              |
              v
          AWS S3
              |
              v
         CloudFront
              |
              v
            Users
```

## Documentation

### Architecture
- [System Architecture](Architecture)
- [Angular Architecture](Angular-Architecture)

### Development
- [Development Setup](Development-Setup)
- [AI Integration](AI-Integration)

### DevOps
- [Docker](Docker)
- [GitHub Actions](GitHub-Actions)
- [AWS Deployment](AWS-Deployment)

### Knowledge Base
- [Learning Notes](Learning-Notes)
- [Troubleshooting](Troubleshooting)
- [Architecture Decisions](Architecture-Decisions)

## Development Philosophy

This project follows an iterative development approach.

Implementation, experimentation, learning, testing, and architectural improvements can happen continuously. The development roadmap serves as a guide rather than a rigid sequence.

Technical decisions and lessons learned are documented throughout the development lifecycle.

---

**Project:** AI Chat Assistant  
**Repository:** [GitHub](https://github.com/sigmakumarwadbude/ai-chat-assistant)  
**Documentation:** GitHub Wiki