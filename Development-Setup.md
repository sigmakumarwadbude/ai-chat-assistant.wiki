# Development Setup

## 1. Prerequisites

Install the following tools:

| Tool | Purpose |
|---|---|
| Node.js 22 | JavaScript runtime |
| npm | Dependency management |
| Angular CLI | Angular development |
| Git | Version control |
| Docker Desktop | Container development |
| Visual Studio Code | Recommended IDE |

Verify installations:

```bash
node --version
npm --version
ng version
git --version
docker --version
```

## 2. Clone the Repository

```bash
git clone https://github.com/sigmakumarwadbude/ai-chat-assistant.git

cd ai-chat-assistant
```

## 3. Install Dependencies

```bash
npm ci
```

Use `npm ci` to install dependencies from the committed lockfile.

## 4. Start Development Server

```bash
npm start
```

Open:

```text
http://localhost:4200
```

## 5. Code Quality Commands

### ESLint

```bash
npm run lint
```

Checks Angular and TypeScript code quality.

### Prettier

Automatically format supported files:

```bash
npm run format
```

Check formatting without modifying files:

```bash
npm run format:check
```

## 6. Testing

Execute unit tests:

```bash
npm test
```

Run tests once without watch mode:

```bash
npm test -- --watch=false
```

The project uses Vitest with Angular TestBed.

Integration tests will use the same testing foundation to validate interactions between Angular components and services.

Playwright E2E testing is planned.

## 7. Production Build

```bash
npm run build
```

The Angular CLI generates the production application in the configured output directory under `dist/`.

## 8. Docker Development

Start the development environment:

```bash
docker compose up
```

Build the production container:

```bash
docker build -t ai-chat-assistant .
```

Run the production container:

```bash
docker run -d --name ai-chat-assistant -p 8080:80 ai-chat-assistant
```

Open:

```text
http://localhost:8080
```

If the container name already exists:

```bash
docker ps -a
docker stop ai-chat-assistant
docker rm ai-chat-assistant
```

Then run the container again.

## 9. Git Development Workflow

Update the integration branch:

```bash
git switch develop
git pull --ff-only origin develop
```

Create a feature branch:

```bash
git switch -c feature/feature-name
```

Before committing:

```bash
npm run format
npm run format:check
npm run lint
npm test -- --watch=false
npm run build
```

## 10. GitHub Actions CI

Pull requests targeting `main` and `develop` automatically trigger CI.

The workflow validates:

1. Dependency installation.
2. Prettier formatting.
3. ESLint.
4. Unit and integration tests.
5. Production build.

Refer to [GitHub Actions](GitHub-Actions) for the CI implementation.

## 11. Project Documentation

| File | Purpose |
|---|---|
| `learning_plan.md` | Learning and implementation roadmap |
| `progress.md` | Actual development progress |
| GitHub Wiki | Technical documentation and architecture decisions |

## 12. Troubleshooting

For common development issues, refer to the [Troubleshooting](Troubleshooting) Wiki page.