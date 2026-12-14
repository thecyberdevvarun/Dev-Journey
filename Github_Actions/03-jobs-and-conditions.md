# 3. Jobs, Order and Conditions

## Parallel jobs (default)

Jobs without `needs` run at the same time.

```mermaid
flowchart LR
    S[Push] --> L[Lint]
    S --> T[Test]
    S --> C[Security check]
```

## Sequential jobs (`needs`)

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

## Parallel then combine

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

## Conditions with `if`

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

## Connecting two workflows with `workflow_run`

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

➡️ Next: [React CI](04-react-ci.md)
