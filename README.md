# gh-deployment-workflow

A simple CI/CD project that automatically deploys a static website to GitHub Pages using GitHub Actions.

## Live Site

[https://tmarktg.github.io/gh-deployment-workflow/](https://tmarktg.github.io/gh-deployment-workflow/)

## How It Works

Every push to the `main` branch that modifies `index.html` triggers the workflow defined in `.github/workflows/deploy.yml`. The workflow deploys the updated file to GitHub Pages automatically.

Changes to other files do **not** trigger a deployment.

## Project Structure

```
.
├── index.html                    # Static site content
├── README.md                     # This file
└── .github/
    └── workflows/
        └── deploy.yml            # GitHub Actions deployment workflow
```

## Workflow Overview

1. Triggered by a push to `main` when `index.html` changes
2. Checks out the repository
3. Configures GitHub Pages
4. Uploads the site as a Pages artifact
5. Deploys to GitHub Pages

## Concepts Covered

- GitHub Actions
- GitHub Pages
- Continuous Integration / Continuous Deployment (CI/CD)
- Writing GitHub Actions workflows with path filters
