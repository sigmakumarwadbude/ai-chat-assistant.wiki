# GitHub Actions

## Overview

GitHub Actions automates the continuous integration (CI) process for the AI Chat Assistant project.

The current workflow validates changes by installing dependencies, building the Angular application, and building the Docker image.

**Workflow file:** `.github/workflows/ci.yml`

## 1. Workflow Triggers

The workflow runs automatically on:

| Event | Branch |
|---|---|
| Push | `main` |
| Pull request | `main` |

This ensures that changes pushed directly to `main` and pull requests targeting `main` are validated.

## 2. Current CI Pipeline

The workflow is named **AI Chat Assistant CI** and contains one job:

- Job name: `build`
- Display name: `Build and Verify`
- Runner: `ubuntu-latest`

### Pipeline execution

1. **Checkout repository**

   Uses `actions/checkout@v5` to check out the repository.

2. **Setup Node.js**

   Uses `actions/setup-node@v5` with Node.js 22 and npm dependency caching.

3. **Install dependencies**

   ```bash
   npm ci
   ```

   Installs dependencies using the lockfile for reproducible builds.

4. **Build Angular application**

   ```bash
   npm run build
   ```

   Executes the Angular production build.

5. **Build Docker image**

   ```bash
   docker build -t ai-chat-assistant:ci .
   ```

   Verifies that the Docker image can be built successfully.

## 3. Workflow Configuration

The current implementation:

```yaml
name: AI Chat Assistant CI

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

permissions:
  contents: read

jobs:
  build:
    name: Build and Verify
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v5

      - name: Setup Node.js
        uses: actions/setup-node@v5
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Build Angular application
        run: npm run build

      - name: Build Docker image
        run: docker build -t ai-chat-assistant:ci .
```

## 4. Viewing Workflow Results

1. Open the GitHub repository.
2. Navigate to the **Actions** tab.
3. Select **AI Chat Assistant CI**.
4. Open a workflow run.
5. Inspect the `Build and Verify` job and individual steps.

A successful run confirms that dependency installation, the Angular build, and Docker image creation completed successfully.

## 5. Continuous Integration vs. Continuous Deployment

These are separate responsibilities:

| CI | CD |
|---|---|
| Validates code changes | Publishes the application |
| Installs dependencies | Uploads production artifacts |
| Builds Angular application | Deploys to hosting infrastructure |
| Builds Docker image | Configures hosting and delivery |

The current `ci.yml` implements CI. It does not deploy the application.

## 6. Planned CI Improvements

The following capabilities are potential future enhancements and are not part of the current workflow:

- ESLint checks.
- Angular unit tests.
- End-to-end testing.
- Code coverage reporting.
- Dependency and security scanning.
- Build artifact retention.

Add these incrementally as the project develops.

## 7. Deployment Strategy

The planned production deployment architecture is:

- **Amazon S3:** Hosts the built Angular application.
- **Amazon CloudFront:** Provides CDN delivery and HTTPS.
- **GitHub Actions:** Automates the deployment pipeline.
- **AWS IAM OIDC:** Enables GitHub Actions to authenticate with AWS without storing long-lived AWS access keys.

GitHub Pages has also been explored as a deployment experiment. It is separate from the planned AWS production architecture.

## 8. Important Considerations

- Keep the CI workflow independent of deployment credentials.
- Use `npm ci` to ensure consistent dependency installation.
- Keep Node.js versions consistent across local development, Docker builds, and CI where practical.
- Require successful CI checks before merging pull requests into `main` through GitHub branch protection or repository rulesets.
- Add tests and security checks as their implementation becomes available.

## 9. GitHub Pages Deployment

The project currently includes a GitHub Pages deployment workflow for publishing the Angular application.

**Workflow file:** `.github/workflows/deploy.yml`

### Deployment triggers

The workflow runs when:

- Code is pushed to the `main` branch.
- A user manually triggers the workflow using `workflow_dispatch`.

### Deployment pipeline

The deployment workflow contains two jobs.

**Job 1: Build**

1. Check out the repository using `actions/checkout@v6`.
2. Set up Node.js 22 using `actions/setup-node@v5`.
3. Install dependencies using `npm ci`.
4. Build the Angular application with the GitHub Pages base path:

   ```bash
   npm run build -- --base-href /ai-chat-assistant/
   ```

5. Configure GitHub Pages using `actions/configure-pages@v5`.
6. Upload the generated application artifact using `actions/upload-pages-artifact@v4`.

   Artifact directory:

   ```text
   dist/ai-chat-assistant/browser
   ```

**Job 2: Deploy**

1. Wait for the build job to complete successfully.
2. Deploy the uploaded artifact using `actions/deploy-pages@v4`.
3. Publish the deployment URL in the `github-pages` environment.

### GitHub repository configuration

Verify the following setting:

1. Open repository **Settings**.
2. Navigate to **Pages**.
3. Under **Build and deployment**, select **GitHub Actions** as the source.

### Application URL

The expected project URL is:

```text
https://sigmakumarwadbude.github.io/ai-chat-assistant/
```

The URL is based on the GitHub account and repository name. Confirm publication in the Actions run and GitHub Pages settings before treating it as live.

### Important: Angular base href

GitHub Pages hosts this project under a repository-specific path rather than the domain root.

The `--base-href /ai-chat-assistant/` option ensures that Angular loads application assets from the correct path.

If this base path is incorrect, the deployed application may return a 404 or fail to load its JavaScript and CSS assets.

### Troubleshooting

| Symptom | What to check |
|---|---|
| Workflow does not start | Confirm the push targets `main` or use manual workflow dispatch |
| 404 page | Verify Pages source is set to GitHub Actions and deployment completed |
| Blank application | Check the Angular base href and browser console |
| Missing JS/CSS files | Verify the artifact directory and base href |
| Deployment job fails | Inspect Pages permissions, environment, and workflow logs |

### Relationship with AWS deployment

GitHub Pages is currently used as a deployment path for validating the frontend publishing process.

The planned production architecture remains Amazon S3 + CloudFront, with GitHub Actions and AWS IAM OIDC handling automated deployment.

## References

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [GitHub Actions Workflow Syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [actions/checkout](https://github.com/actions/checkout)
- [actions/setup-node](https://github.com/actions/setup-node)