# Docker & Containerization

## 1. Overview

Docker provides a consistent environment for developing, building, and running the AI Chat Assistant application.

The project uses:

- Docker for containerization.
- Docker Compose for local development.
- Node.js Alpine for Angular build and development environments.
- Nginx Unprivileged for production static file serving.
- Multi-stage Docker builds to separate compilation from runtime.

**Important:** Docker is used for local development and production-container validation. The planned AWS production hosting is Amazon S3 + CloudFront.

## 2. Docker Architecture

```text
AI Chat Assistant
       |
       v
  Dockerfile
       |
       v
  Multi-stage Build
       |
       +-----------------------+
       |                       |
       v                       v
  Build Stage             Production Stage
  Node.js 24 Alpine       Nginx Unprivileged
       |                       |
       v                       v
  npm ci                  Static Angular Files
       |
       v
  npm run build
       |
       v
  dist/ai-chat-assistant/browser
                               |
                               v
                         Port 8080
```

## 3. Multi-stage Dockerfile

The project uses a two-stage Dockerfile.

### Stage 1: Angular Build

```dockerfile
FROM node:24-alpine AS builder

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build
```

Responsibilities:

- Use Node.js 24 Alpine.
- Set the working directory.
- Install dependencies using `npm ci`.
- Copy application source code.
- Generate the Angular production build.

### Stage 2: Nginx Production Runtime

```dockerfile
FROM nginxinc/nginx-unprivileged:alpine AS production

COPY nginx.conf /etc/nginx/conf.d/default.conf

COPY --from=builder /app/dist/ai-chat-assistant/browser \
  /usr/share/nginx/html

EXPOSE 8080

CMD ["nginx", "-g", "daemon off;"]
```

Responsibilities:

- Use an unprivileged Nginx image.
- Copy the custom Nginx configuration.
- Copy compiled Angular files from the build stage.
- Serve static application files on port 8080.

### Benefits of multi-stage builds

- Separates build dependencies from runtime.
- Avoids shipping Node.js build tooling in the production image.
- Reduces the runtime image footprint.
- Improves separation of responsibilities.

## 4. Nginx Configuration

The application uses `nginx.conf`.

```nginx
server {
    listen 8080;
    server_name _;

    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location ~* \.(js|css|svg|png|jpg|woff2)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    location = /index.html {
        add_header Cache-Control "no-cache";
    }
}
```

### Important configurations

| Configuration | Purpose |
|---|---|
| `listen 8080` | Nginx listens on port 8080 |
| `root` | Angular static file directory |
| `index` | Default entry point |
| `try_files` | Angular SPA fallback |
| `expires 1y` | Long-lived static asset caching |
| `no-cache` | Ensures index.html is revalidated |

### Angular SPA fallback

Angular applications use client-side routing.

When a user directly accesses a route, Nginx must return `index.html` instead of a server-side 404 for application routes.

The `try_files` directive provides this fallback.

## 5. Docker Compose – Development

The project uses `compose.yaml`.

```yaml
services:
  angular-app:
    image: node:24-alpine
    container_name: ai-chat-assistant-dev

    working_dir: /app

    ports:
      - "4200:4200"

    volumes:
      - .:/app
      - node_modules:/app/node_modules

    command: sh -c "npm ci && npm start -- --host 0.0.0.0"

volumes:
  node_modules:
```

### Configuration explanation

| Configuration | Purpose |
|---|---|
| `node:24-alpine` | Development container image |
| `working_dir` | Application working directory |
| `4200:4200` | Exposes Angular development server |
| `.:/app` | Mounts local source code |
| `node_modules` | Uses a named dependency volume |
| `npm ci` | Installs project dependencies |
| `--host 0.0.0.0` | Allows access outside the container |

### Start development environment

```bash
docker compose up
```

Open:

```text
http://localhost:4200
```

Stop:

```bash
docker compose down
```

## 6. Production Docker Build

Build the production image:

```bash
docker build -t ai-chat-assistant .
```

Run the container:

```bash
docker run -d \
  --name ai-chat-assistant \
  -p 8080:8080 \
  ai-chat-assistant
```

Open:

```text
http://localhost:8080
```

Stop the container:

```bash
docker stop ai-chat-assistant
docker rm ai-chat-assistant
```

Inspect running containers:

```bash
docker ps
```

Inspect all containers:

```bash
docker ps -a
```

## 7. Docker Ignore

The project uses `.dockerignore` to exclude unnecessary files from the Docker build context.

```text
node_modules
dist
.angular
.git
.github
coverage
.env
.env.*
!.env.example
*.log
```

Benefits:

- Reduces build context size.
- Avoids copying local dependencies.
- Excludes generated build artifacts.
- Prevents environment files from entering the image build context.

## 8. Development vs Production Containers

| Area | Development | Production |
|---|---|---|
| Base image | Node.js Alpine | Nginx Unprivileged |
| Purpose | Angular development | Static file serving |
| Port | 4200 | 8080 |
| Source code | Mounted volume | Compiled assets |
| Build | Development server | Prebuilt Angular bundle |
| Hot reload | Supported by development workflow | Not applicable |

## 9. Troubleshooting

### Container name conflict

Error:

```text
The container name is already in use
```

Check:

```bash
docker ps -a
```

Remove the old container if it is no longer needed:

```bash
docker rm -f ai-chat-assistant
```

### Port already in use

Run the application on a different host port:

```bash
docker run -d \
  --name ai-chat-assistant \
  -p 8081:8080 \
  ai-chat-assistant
```

Open:

```text
http://localhost:8081
```

### Rebuild without cache

```bash
docker build --no-cache -t ai-chat-assistant .
```

### View container logs

```bash
docker logs ai-chat-assistant
```

## 10. Docker Best Practices

1. Use multi-stage Docker builds.
2. Prefer small base images.
3. Use non-root runtime containers.
4. Exclude unnecessary files using `.dockerignore`.
5. Avoid copying secrets into Docker images.
6. Keep build and runtime responsibilities separate.
7. Verify container health and application availability.
8. Rebuild images when dependencies or application source changes.

## 11. Current Implementation and Future Improvements

Current implementation:

- Multi-stage Angular Docker build.
- Node.js Alpine build environment.
- Nginx Unprivileged production runtime.
- Angular SPA fallback.
- Docker Compose development environment.
- Docker image verification through GitHub Actions CI.

Potential improvements:

- Add Docker image vulnerability scanning.
- Add container health checks.
- Pin production base images by digest.
- Add automated container smoke tests.

## 12. Related Documentation

- [Home](Home)
- [System Architecture](Architecture)
- [Development Setup](Development-Setup)
- [GitHub Actions](GitHub-Actions)
- [AWS Deployment](AWS-Deployment)
- [Troubleshooting](Troubleshooting)

---

**Project:** AI Chat Assistant  
**Document:** Docker & Containerization  
**Status:** Implemented; improvements may follow