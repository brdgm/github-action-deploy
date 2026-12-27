github-action-deploy
======

Composite GitHub Action to deploy a brdgm.me application.

Dependency installation uses `npm ci --ignore-scripts`; the project must build without install lifecycle scripts.

Usage example:

```yaml
name: Deploy

on:
  push:
    branches:
      - master
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: Production
      url: "https://brdgm.me/${{ steps.deploy.outputs.app-deploy-name }}"

    steps:
      - uses: brdgm/github-action-deploy@v1
        id: deploy
        with:
          gh-site-deploy-pat: ${{ secrets.GH_SITE_DEPLOY_PAT }}
          gh-site-deploy-username: ${{ secrets.GH_SITE_DEPLOY_USERNAME }}
          gh-site-deploy-email: ${{ secrets.GH_SITE_DEPLOY_EMAIL }}
          gh-site-deploy-name: ${{ secrets.GH_SITE_DEPLOY_NAME }}
```

## Releasing

GitHub automatically generates release notes for new releases.

Push a stable `vX.Y.Z` tag to release. The floating `vX` and `vX.Y` tags are updated automatically by [github-action-update-version-tags](https://github.com/wcm-io-devops/github-action-update-version-tags). Push the release tag as a user or with a token other than `GITHUB_TOKEN` so it triggers the workflows.
