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

## 📚 Learning path

| # | File | What you will learn |
|---|---|---|
| 1 | [Basics](01-basics.md) | Workflow, job, step, runner, actions, first workflow |
| 2 | [Events](02-events.md) | push, pull request, manual run |
| 3 | [Jobs and conditions](03-jobs-and-conditions.md) | Parallel, sequential, `needs`, `if`, `workflow_run` |
| 4 | [React CI](04-react-ci.md) | Install, ESLint, tests, build |
| 5 | [Artifacts and splitting jobs](05-artifacts.md) | Saving and sharing files between jobs |
| 6 | [Deploy to Vercel](06-deploy-vercel.md) | Secrets, variables, full pipeline |
| 7 | [Cheatsheet](07-cheatsheet.md) | Quick revision, common errors, practice |

Read them in order. Type each example yourself and watch it run in the **Actions** tab of your repository.
