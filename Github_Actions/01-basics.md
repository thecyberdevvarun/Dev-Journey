# 1. GitHub Actions Basics

## What is GitHub Actions?

An automation platform built into GitHub. When something happens in your repository, it can:

- Install dependencies
- Run tests
- Check code quality
- Create a production build
- Deploy your application
- Send notifications

## Key elements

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

## GitHub Actions vs an action

- **GitHub Actions** is the whole platform.
- An **action** is a reusable task that you use inside a step with `uses:`.

## Your first workflow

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

## `run` vs `uses`

| Keyword | Does what | Example |
|---|---|---|
| `run` | Runs a shell command | `run: npm ci` |
| `uses` | Runs a ready-made action | `uses: actions/checkout@v7` |

## Types of actions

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

## Example: validate HTML and JavaScript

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

➡️ Next: [Events](02-events.md)
