# 4. CI for a React App

```mermaid
flowchart LR
    A[Checkout] --> B[Setup Node] --> C[npm ci] --> D[Lint] --> E[Test] --> F[Build]
```

If one step fails, the next steps do not run.

## Prepare the project (Vite example)

```bash
npm create vite@latest my-app -- --template react
cd my-app
npm install
npm install --save-dev vitest
```

Keep these scripts in `package.json`:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "lint": "eslint .",
    "test": "vitest run"
  }
}
```

If your new project has no ESLint setup, run `npm init @eslint/config@latest`.

Add one test, `src/sum.test.js`:

```js
import { test, expect } from "vitest";

test("adds numbers", () => {
  expect(1 + 2).toBe(3);
});
```

Run `npm run lint`, `npm test` and `npm run build` on your computer first. Commit `package-lock.json`, because `npm ci` and the npm cache need it.

## The workflow

```yaml
name: React CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v7

      - name: Setup Node.js
        uses: actions/setup-node@v7
        with:
          node-version: 24
          cache: npm

      - name: Install dependencies     # must come before lint and test
        run: npm ci

      - name: Run ESLint
        run: npm run lint

      - name: Run tests
        run: npm test

      - name: Build
        run: npm run build
```

## `npm ci` vs `npm install`

| `npm ci` | `npm install` |
|---|---|
| Installs exactly what the lock file says | May update the lock file |
| Best for CI | Best while developing |

➡️ Next: [Artifacts](05-artifacts.md)
