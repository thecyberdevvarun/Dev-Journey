# 7. Cheatsheet and Revision

## Keywords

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

## Common errors

| Problem | Fix |
|---|---|
| `run-on` | Write `runs-on` |
| Invalid YAML | Check spaces and indentation |
| `eslint: not found` | Run `npm ci` before lint |
| `npm ci` fails | Commit an up-to-date `package-lock.json` |
| Workflow not showing | File must be inside `.github/workflows/` and end in `.yml` or `.yaml` |
| `workflow_run` not starting | Match the name exactly; file must be on default branch |
| Files missing in next job | Upload and download an artifact |

## Test yourself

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

⬅️ Back to [Home](README.md)
