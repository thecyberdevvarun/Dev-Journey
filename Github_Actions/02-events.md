# 2. Events: When Does a Workflow Run?

| Event | Runs when |
|---|---|
| `push` | Code is pushed |
| `pull_request` | A pull request is opened or updated |
| `workflow_dispatch` | You click **Run workflow** (file must be on the default branch) |
| `workflow_run` | Another workflow starts or finishes |
| `schedule` | At a set time (cron, UTC by default) |

## Pull request flow

```mermaid
flowchart LR
    A[Create branch] --> B[Push commits] --> C[Open pull request]
    C --> D{Checks pass?}
    D -- Yes --> E[✅ Merge]
    D -- No --> F[❌ Fix and push again] --> D
```

## Branch filters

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

➡️ Next: [Jobs and conditions](03-jobs-and-conditions.md)
