<html>
<body>
<!--StartFragment--><h1><span>Development Setup</span></h1><h2><span>1. Overview</span></h2><p><span>This guide explains how to set up and run the AI Chat Assistant project locally.</span></p><p><span>The application uses Angular 22, TypeScript, Tailwind CSS 4, and Docker.</span></p><h2><span>2. Prerequisites</span></h2><p><span>Install the following development tools:</span></p>
Tool | Purpose
-- | --
Node.js | JavaScript runtime
npm | Package management
Angular CLI | Angular development and build tooling
Git | Source control
Docker Desktop | Containerization
Visual Studio Code | Recommended IDE

<p><span>Create a feature branch:</span></p><pre><code><span>git checkout develop
git pull origin develop

git checkout -b feature/chat-interface</span></code></pre><p><span>Commit changes:</span></p><pre><code><span>git add .
git commit -m "feat: implement chat interface"</span></code></pre><p><span>Push the feature branch:</span></p><pre><code><span>git push -u origin feature/chat-interface</span></code></pre><p><span>Create a Pull Request targeting </span><code><span>develop</span></code><span>.</span></p><h2><span>11. GitHub Actions</span></h2><p><span>The repository uses GitHub Actions for automated validation.</span></p><p><span>Current CI responsibilities:</span></p><ul><li><p><span>Checkout source code.</span></p></li><li><p><span>Install npm dependencies.</span></p></li><li><p><span>Build the Angular application.</span></p></li><li><p><span>Build the Docker image.</span></p></li></ul><p><span>Pull Requests targeting </span><code><span>main</span></code><span> are validated through the CI workflow.</span></p><p><span>See </span><a href="GitHub-Actions"><span>GitHub Actions</span></a><span> for workflow details.</span></p><h2><span>12. Troubleshooting</span></h2><h3><span>Dependency installation issues</span></h3><p><span>Try:</span></p><pre><code><span>npm ci</span></code></pre><p><span>Ensure </span><code><span>package-lock.json</span></code><span> is committed and synchronized with </span><code><span>package.json</span></code><span>.</span></p><h3><span>Angular port already in use</span></h3><p><span>Run:</span></p><pre><code><span>ng serve --port 4300</span></code></pre><h3><span>Docker container name conflict</span></h3><p><span>Check existing containers:</span></p><pre><code><span>docker ps -a</span></code></pre><p><span>Remove an existing stopped container if appropriate:</span></p><pre><code><span>docker rm ai-chat-assistant</span></code></pre><h3><span>Docker image rebuild</span></h3><pre><code><span>docker build --no-cache -t ai-chat-assistant .</span></code></pre><h2><span>13. Development Guidelines</span></h2><ol start="1"><li><p><span>Follow Angular standalone architecture.</span></p></li><li><p><span>Use Signals for application state.</span></p></li><li><p><span>Use RxJS where asynchronous composition is useful.</span></p></li><li><p><span>Keep components focused and reusable.</span></p></li><li><p><span>Keep AI-provider integration inside dedicated services.</span></p></li><li><p><span>Never commit secrets or API keys.</span></p></li><li><p><span>Update project progress after completing meaningful work.</span></p></li><li><p><span>Document important architectural decisions.</span></p></li></ol><h2><span>14. Related Documentation</span></h2><ul><li><p><a href="Home"><span>Home</span></a></p></li><li><p><a href="Architecture"><span>System Architecture</span></a></p></li><li><p><a href="Angular-Architecture"><span>Angular Architecture</span></a></p></li><li><p><a href="Docker"><span>Docker</span></a></p></li><li><p><a href="GitHub-Actions"><span>GitHub Actions</span></a></p></li><li><p><a href="Troubleshooting"><span>Troubleshooting</span></a></p></li></ul><div><hr></div><p><strong><span>Project:</span></strong><span> AI Chat Assistant</span><br><strong><span>Document:</span></strong><span> Development Setup</span><br><strong><span>Status:</span></strong><span> Living documentation</span></p><!--EndFragment-->
</body>
</html># Development Setup

## 1. Overview

This guide explains how to set up and run the AI Chat Assistant project locally.

The application uses Angular 22, TypeScript, Tailwind CSS 4, and Docker.

## 2. Prerequisites

Install the following development tools:

| Tool | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| npm | Package management |
| Angular CLI | Angular development and build tooling |
| Git | Source control |
| Docker Desktop | Containerization |
| Visual Studio Code | Recommended IDE |

Use a Node.js version supported by the Angular 22 toolchain.

Verify installations:

```bash
node --version
npm --version
ng version
git --version
docker --version
docker compose version
```

## 3. Clone the Repository

Clone the application repository:

```bash
git clone https://github.com/sigmakumarwadbude/ai-chat-assistant.git
```

Navigate into the project:

```bash
cd ai-chat-assistant
```

## 4. Install Dependencies

Install dependencies from the committed lockfile:

```bash
npm ci
```

`npm ci` provides a reproducible installation based on `package-lock.json`.

## 5. Run the Application Locally

Start the Angular development server:

```bash
npm start
```

Open the application in your browser:

```text
http://localhost:4200
```

The Angular development server supports live rebuilding during development.

## 6. Tailwind CSS

Tailwind CSS 4 is the primary styling system.

The application uses Tailwind utility classes within Angular templates.

Project styling entry point:

```text
src/
├── tailwind.css
└── styles.scss
```

Avoid introducing Angular Material. Tailwind CSS is the project's designated styling solution.

## 7. Docker Development

The project includes Docker support for consistent local development.

Start the development environment:

```bash
docker compose up
```

Stop the environment:

```bash
docker compose down
```

## 8. Production Docker Build

Build the production image:

```bash
docker build -t ai-chat-assistant .
```

Run the container:

```bash
docker run -d \
  --name ai-chat-assistant \
  -p 8080:80 \
  ai-chat-assistant
```

Open:

```text
http://localhost:8080
```

Stop and remove the container:

```bash
docker stop ai-chat-assistant
docker rm ai-chat-assistant
```

## 9. Production Build

Generate the Angular production build:

```bash
npm run build
```

The default Angular application builder outputs production artifacts under:

```text
dist/ai-chat-assistant/browser/
```

The build output is used by the production Nginx container and the planned AWS static hosting pipeline.

## 10. Git Workflow

The project follows a branch-based development workflow.

| Branch | Purpose |
|---|---|
| `main` | Production-ready code |
| `develop` | Integration branch |
| `feature/*` | Individual feature development |

Create a feature branch:

```bash
git checkout develop
git pull origin develop

git checkout -b feature/chat-interface
```

Commit changes:

```bash
git add .
git commit -m "feat: implement chat interface"
```

Push the feature branch:

```bash
git push -u origin feature/chat-interface
```

Create a Pull Request targeting `develop`.

## 11. [GitHub Actions](https://github.com/sigmakumarwadbude/ai-chat-assistant/wiki/GitHub-Actions)

The repository uses GitHub Actions for automated validation.

Current CI responsibilities:

- Checkout source code.
- Install npm dependencies.
- Build the Angular application.
- Build the Docker image.

Pull Requests targeting `main` are validated through the CI workflow.

See [GitHub Actions](GitHub-Actions) for workflow details.

## 12. Troubleshooting

### Dependency installation issues

Try:

```bash
npm ci
```

Ensure `package-lock.json` is committed and synchronized with `package.json`.

### Angular port already in use

Run:

```bash
ng serve --port 4300
```

### Docker container name conflict

Check existing containers:

```bash
docker ps -a
```

Remove an existing stopped container if appropriate:

```bash
docker rm ai-chat-assistant
```

### Docker image rebuild

```bash
docker build --no-cache -t ai-chat-assistant .
```

## 13. Development Guidelines

1. Follow Angular standalone architecture.
2. Use Signals for application state.
3. Use RxJS where asynchronous composition is useful.
4. Keep components focused and reusable.
5. Keep AI-provider integration inside dedicated services.
6. Never commit secrets or API keys.
7. Update project progress after completing meaningful work.
8. Document important architectural decisions.

## 14. Related Documentation

- [[Home](https://github.com/sigmakumarwadbude/ai-chat-assistant/wiki/Home)](Home)
- [[System Architecture](https://github.com/sigmakumarwadbude/ai-chat-assistant/wiki/Architecture)](Architecture)
- [[Angular Architecture](https://github.com/sigmakumarwadbude/ai-chat-assistant/wiki/Angular-Architecture)](Angular-Architecture)
- [[Docker](https://github.com/sigmakumarwadbude/ai-chat-assistant/wiki/Docker)](Docker)
- [[GitHub Actions](https://github.com/sigmakumarwadbude/ai-chat-assistant/wiki/GitHub-Actions)](GitHub-Actions)
- [[Troubleshooting](https://github.com/sigmakumarwadbude/ai-chat-assistant/wiki/Troubleshooting)](Troubleshooting)

---

**Project:** AI Chat Assistant  
**Document:** Development Setup  
**Status:** Living documentation