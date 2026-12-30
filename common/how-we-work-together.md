# How we work together

The assistant and the coding agent never talk directly. They write pages for each other.

1. The assistant writes a task from `templates/task.md` in the project's `tasks/` folder.
2. The owner tells the coding agent to do the task.
3. The coding agent works on its own branch, never on main, and writes a result from `templates/result.md` with the raw git output.
4. The assistant checks the real changes in git, not the summary, and gives a verdict: OK, OK with notes, or needs fix.
5. The owner says merge.

Audit questions: does each "Do" line have a matching change? Is every changed file explained by the task? Is each "Done when" line met, not met or unverified, with proof? "Passed" without proof is unverified.
