# 6. Deploy a React Build to Vercel

```mermaid
flowchart LR
    L[Lint] --> B[Build]
    T[Test] --> B
    B -->|artifact| D[Deploy] --> V[🌍 Vercel]
```

## Step 1: Get the three values

1. **Token:** Vercel account settings → Tokens → create one.
2. **IDs:** on your computer run:

```bash
npm install --global vercel
vercel link
cat .vercel/project.json   # shows orgId and projectId
```

Do not commit the `.vercel` folder.

## Step 2: Add them to GitHub

Repository → **Settings → Secrets and variables → Actions**

| Name | Type |
|---|---|
| `VERCEL_TOKEN` | Secret |
| `VERCEL_ORG_ID` | Secret |
| `VERCEL_PROJECT_ID` | Secret |
| `VITE_API_URL` (optional) | Variable |

**Secrets** are hidden in logs. **Variables** are for values that are not private.

## Step 3: Project settings

- We upload an already built `dist/` folder, so in Vercel set the framework to **Other** and leave the build command empty.
- If Vercel is also connected to your GitHub repository, it deploys on its own too. Turn that off to avoid double deployment.
- `VITE_` variables are added **at build time**, so set them in the GitHub build job. They are visible in the browser, so never put secrets in them.
- Using React Router? Create `public/vercel.json` so refreshing a page does not give 404:

```json
{ "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }] }
```

## Step 4: The full workflow

```yaml
name: Deploy React Build on Vercel

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npm run lint

  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npm test

  build:
    needs: [lint, test]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npm run build
        env:
          VITE_API_URL: ${{ vars.VITE_API_URL }}
      - uses: actions/upload-artifact@v7
        with:
          name: react-build
          path: dist/
          retention-days: 7

  deploy:
    needs: build
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'   # never deploy a pull request to production
    runs-on: ubuntu-latest
    env:
      VERCEL_ORG_ID: ${{ secrets.VERCEL_ORG_ID }}
      VERCEL_PROJECT_ID: ${{ secrets.VERCEL_PROJECT_ID }}
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: react-build
          path: dist
      - run: npm install --global vercel
      - run: vercel deploy dist --prod --yes --token="${{ secrets.VERCEL_TOKEN }}"
```

## Step 5: Verify

Check that all jobs are green, open the URL printed in the deploy log, and test the page.

> Another common way is `vercel pull`, `vercel build --prod`, then `vercel deploy --prebuilt --prod`. It uses your Vercel project's settings and environment variables.

➡️ Next: [Cheatsheet](07-cheatsheet.md)
