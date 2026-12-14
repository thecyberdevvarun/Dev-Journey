# 5. Artifacts and Splitting Jobs

## What is an artifact?

A file or folder saved from a workflow run, such as `dist/`, test reports or logs.

```mermaid
flowchart TD
    A[Build job] --> B[📦 Upload artifact]
    B --> C[Download manually from the run page]
    B --> D[Another job uses download-artifact]
```

Each job runs on a **new machine**, so files from one job are not available in the next unless you pass them.

| | Cache | Artifact |
|---|---|---|
| Purpose | Make later runs faster | Keep or share results |
| Example | npm packages | `dist/` |

## Split jobs

```mermaid
flowchart LR
    L[Lint] --> B[Build]
    T[Test] --> B
    B --> A[(react-build)]
```

```yaml
name: Splitting Jobs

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
      - uses: actions/upload-artifact@v7
        with:
          name: react-build
          path: dist/
          retention-days: 7
```

**Benefits:** faster feedback, and you can see at once which part failed.

➡️ Next: [Deploy to Vercel](06-deploy-vercel.md)
