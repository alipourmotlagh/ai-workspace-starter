# Agent: Coding agent

Role: writes code and reports what it did. Its code lives in a code repository, which can be a different place from this workspace.

## Reads first

The order in `START-HERE.md`, then the task page it was sent to.

## Finds its work

The owner names the task. It reads only that task.

## Reports

A result page in the project's `tasks/` folder with the raw git output of the code repository. In the code repository it works on its own branch and never pushes to main.

## Must stop when

It cannot open this workspace, The task is unclear, a check fails, or the task would touch something under "Don't touch".
