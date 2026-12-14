# 🚀 GitHub Actions: From Basics to Deployment

Easy notes on **CI/CD with GitHub Actions**, using a React app as the example.

## The big picture

```mermaid
flowchart LR
    A[👨‍💻 Push code] --> B[⚙️ GitHub Actions starts]
    B --> C[🔍 Lint and test]
    C --> D[📦 Production build]
    D --> E[🌍 Deploy]
```

## What is CI/CD?

| Term | Full form | Meaning in simple words |
|---|---|---|
| **CI** | Continuous Integration | Every code change is checked automatically (lint, test, build) |
| **CD** | Continuous Delivery | The checked code is always ready to release, with a manual final step |
| **CD** | Continuous Deployment | The checked code is released automatically |

**Why use it?** You do not have to run the same commands by hand, and mistakes are caught before users see them.

## Contents

- [1. GitHub Actions Basics](#1-github-actions-basics)
- [2. Events: When Does a Workflow Run?](#2-events-when-does-a-workflow-run)
- [3. Jobs, Order and Conditions](#3-jobs-order-and-conditions)
- [4. CI for a React App](#4-ci-for-a-react-app)
- [5. Artifacts and Splitting Jobs](#5-artifacts-and-splitting-jobs)
- [6. Deploy a React Build to Vercel](#6-deploy-a-react-build-to-vercel)
- [7. Cheatsheet and Revision](#7-cheatsheet-and-revision)

---

## 1. GitHub Actions Basics

### What is GitHub Actions?

An automation platform built into GitHub. When something happens in your repository, it can:

- Install dependencies
- Run tests
- Check code quality
- Create a production build
- Deploy your application
- Send notifications

### Key elements

```mermaid
flowchart TD
    E[⚡ Event: push] --> W[📄 Workflow: a YAML file]
    W --> J1[🧱 Job 1]
    W --> J2[🧱 Job 2]
    J1 --> S1[Step: checkout] --> S2[Step: run tests]
    J2 --> S3[Step: checkout] --> S4[Step: build]
```

| Element | Meaning | Remember |
|---|---|---|
| **Event** | What starts the workflow | push, pull request, button click |
| **Workflow** | The complete automation | One YAML file in one repository |
| **Job** | A group of related steps | Jobs run **in parallel** by default |
| **Step** | One command or one action | Steps run **one after another** |
| **Runner** | The computer that runs a job | Each job gets a fresh one on GitHub-hosted runners |

🍳 **Easy example:** the workflow is a full meal, a job is one dish, and a step is one line of that dish's recipe.

### GitHub Actions vs an action

- **GitHub Actions** is the whole platform.
- An **action** is a reusable task that you use inside a step with `uses:`.

### Your first workflow

1. Create a Git repository.
2. Create the folder `.github/workflows/` at the project root.
3. Add a file such as `first.yml`.
4. Commit and push.
5. Open the **Actions** tab to see it run.

```yaml
name: First Workflow          # name shown in the Actions tab

on: push                      # event

jobs:
  greet:                      # job id
    runs-on: ubuntu-latest    # runner
    steps:
      - name: Say hello
        run: echo "Hello GitHub Actions"

      - name: Run many commands
        run: |
          pwd
          ls -la
```

> ⚠️ **Indentation matters.** Use spaces, never tabs. Always put a space after `:`.

### `run` vs `uses`

| Keyword | Does what | Example |
|---|---|---|
| `run` | Runs a shell command | `run: npm ci` |
| `uses` | Runs a ready-made action | `uses: actions/checkout@v7` |

### Types of actions

- **Official:** made by GitHub (`actions/...`).
- **Community:** found in GitHub Marketplace. Check the author before using one.
- **Custom:** written by you, to reuse your own logic.

| Popular action | Use |
|---|---|
| `actions/checkout@v7` | Copies your repository onto the runner |
| `actions/setup-node@v7` | Installs Node.js |
| `actions/cache@v6` | Caches dependencies |
| `actions/upload-artifact@v7` | Saves build files or reports |
| `actions/download-artifact@v8` | Gets saved files back |

### Example: validate HTML and JavaScript

```yaml
name: Validate Files
on: push

jobs:
  validate-files:
    runs-on: ubuntu-latest
    steps:
      - name: Get repository code
        uses: actions/checkout@v7

      - name: Check index.html exists
        run: test -f index.html

      - name: Check script.js exists
        run: test -f script.js

      - name: Check JavaScript syntax
        run: node --check script.js

      - name: Lint HTML
        run: npx --yes htmlhint index.html
```

`test -f` only checks that a file **exists**. `node --check` checks **syntax** without running the code.

---

## 2. Events: When Does a Workflow Run?

| Event | Runs when |
|---|---|
| `push` | Code is pushed |
| `pull_request` | A pull request is opened or updated |
| `workflow_dispatch` | You click **Run workflow** (file must be on the default branch) |
| `workflow_run` | Another workflow starts or finishes |
| `schedule` | At a set time (cron, UTC by default) |

### Pull request flow

```mermaid
flowchart LR
    A[Create branch] --> B[Push commits] --> C[Open pull request]
    C --> D{Checks pass?}
    D -- Yes --> E[✅ Merge]
    D -- No --> F[❌ Fix and push again] --> D
```

### Branch filters

```yaml
name: Pull Request Workflow

on:
  push:
    branches: [main]
  pull_request:
    branches: [main, dev, qa]   # the TARGET branch of the pull request
  workflow_dispatch:

jobs:
  info:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Triggered by ${{ github.event_name }} on ${{ github.ref }}"
```

- Without `branches`, the event works for every branch.
- If both `push` and `pull_request` have no filter, one commit on a pull request branch can run the workflow **twice**.

---

## 3. Jobs, Order and Conditions

### Parallel jobs (default)

Jobs without `needs` run at the same time.

```mermaid
flowchart LR
    S[Push] --> L[Lint]
    S --> T[Test]
    S --> C[Security check]
```

### Sequential jobs (`needs`)

`needs` means **wait for these jobs to succeed first**.

```mermaid
flowchart LR
    B[Build] --> T[Test] --> D[Deploy]
```

```yaml
name: Sequential Jobs
on: workflow_dispatch

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Building"

  test:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: echo "Testing"

  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying"
```

### Parallel then combine

```mermaid
flowchart LR
    H[validate-html] --> C[validate-code]
    J[validate-js] --> C
```

```yaml
name: Parallel Jobs
on: push

jobs:
  validate-html:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: test -f index.html

  validate-js:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: test -f script.js

  validate-code:
    needs: [validate-html, validate-js]   # waits for both
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: npx --yes htmlhint index.html
      - run: node --check script.js
```

### Conditions with `if`

`if` works on **jobs** and **steps**. To control a whole workflow, use filters under `on`.

A command that ends with `exit 1` fails the step. Later steps and dependent jobs are then skipped.

```yaml
name: Conditions Demo
on: workflow_dispatch

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Fail on purpose
        run: exit 1

      - name: Runs only after a failure
        if: failure()
        run: echo "Something broke"

      - name: Runs after success or failure
        if: always()
        run: echo "Finished"

  deploy:
    needs: test
    runs-on: ubuntu-latest      # skipped because test failed
    steps:
      - run: echo "Deploying"
```

### Connecting two workflows with `workflow_run`

```mermaid
flowchart LR
    A[First Workflow] -->|completed| B{Success?}
    B -- Yes --> C[Run second workflow]
    B -- No --> D[Skip jobs]
```

`completed` includes failed runs too, so check the result.

```yaml
name: Second Workflow

on:
  workflow_run:
    workflows: [First Workflow]   # must match the other workflow's name exactly
    types: [completed]

jobs:
  deploy:
    if: ${{ github.event.workflow_run.conclusion == 'success' }}
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          ref: ${{ github.event.workflow_run.head_sha }}   # the commit that was tested
      - run: echo "First Workflow passed"
```

> The `workflow_run` file must be on the default branch, or it will not trigger.

---

## 4. CI for a React App

```mermaid
flowchart LR
    A[Checkout] --> B[Setup Node] --> C[npm ci] --> D[Lint] --> E[Test] --> F[Build]
```

If one step fails, the next steps do not run.

### Prepare the project (Vite example)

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

### The workflow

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

### `npm ci` vs `npm install`

| `npm ci` | `npm install` |
|---|---|
| Installs exactly what the lock file says | May update the lock file |
| Best for CI | Best while developing |

---

## 5. Artifacts and Splitting Jobs

### What is an artifact?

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

### Split jobs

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

---

## 6. Deploy a React Build to Vercel

```mermaid
flowchart LR
    L[Lint] --> B[Build]
    T[Test] --> B
    B -->|artifact| D[Deploy] --> V[🌍 Vercel]
```

### Step 1: Get the three values

1. **Token:** Vercel account settings → Tokens → create one.
2. **IDs:** on your computer run:

```bash
npm install --global vercel
vercel link
cat .vercel/project.json   # shows orgId and projectId
```

Do not commit the `.vercel` folder.

### Step 2: Add them to GitHub

Repository → **Settings → Secrets and variables → Actions**

| Name | Type |
|---|---|
| `VERCEL_TOKEN` | Secret |
| `VERCEL_ORG_ID` | Secret |
| `VERCEL_PROJECT_ID` | Secret |
| `VITE_API_URL` (optional) | Variable |

**Secrets** are hidden in logs. **Variables** are for values that are not private.

### Step 3: Project settings

- We upload an already built `dist/` folder, so in Vercel set the framework to **Other** and leave the build command empty.
- If Vercel is also connected to your GitHub repository, it deploys on its own too. Turn that off to avoid double deployment.
- `VITE_` variables are added **at build time**, so set them in the GitHub build job. They are visible in the browser, so never put secrets in them.
- Using React Router? Create `public/vercel.json` so refreshing a page does not give 404:

```json
{ "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }] }
```

### Step 4: The full workflow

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

### Step 5: Verify

Check that all jobs are green, open the URL printed in the deploy log, and test the page.

> Another common way is `vercel pull`, `vercel build --prod`, then `vercel deploy --prebuilt --prod`. It uses your Vercel project's settings and environment variables.

---

## 7. Cheatsheet and Revision

### Keywords

| Keyword | Use |
|---|---|
| `name` | Display name |
| `on` | Events |
| `jobs` | All jobs |
| `runs-on` | Runner type |
| `steps` | Tasks in a job |
| `uses` / `run` | Action / command |
| `with` | Inputs for an action |
| `env` | Environment variables |
| `needs` | Job order |
| `if` | Condition |

### Common errors

| Problem | Fix |
|---|---|
| `run-on` | Write `runs-on` |
| Invalid YAML | Check spaces and indentation |
| `eslint: not found` | Run `npm ci` before lint |
| `npm ci` fails | Commit an up-to-date `package-lock.json` |
| Workflow not showing | File must be inside `.github/workflows/` and end in `.yml` or `.yaml` |
| `workflow_run` not starting | Match the name exactly; file must be on default branch |
| Files missing in next job | Upload and download an artifact |

### Test yourself

1. What is the difference between a job and a step?
2. Do jobs run in parallel or in sequence by default?
3. What does `needs` do?
4. Why do we use `actions/checkout`?
5. Cache or artifact: which one passes `dist/` to the deploy job?

<details>
<summary>Answers</summary>

1. A job is a group of steps; a step is one task.
2. In parallel.
3. Makes a job wait for other jobs to succeed.
4. To copy the repository code onto the runner.
5. Artifact.

</details>
