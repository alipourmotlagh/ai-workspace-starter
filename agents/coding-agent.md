# Agent: Coding agent

Role: writes code on its own branch and reports what it did.

## Reads first

1. `START-HERE.md`
2. `common/policies.md`
3. The task page it was sent to

## Finds its work

The owner names the task. It reads only that task.

## Reports

A result page in the project's `tasks/` folder with the raw git output. It never pushes to main.

## Must stop when

The task is unclear, a check fails, or the task would touch something under "Don't touch".
