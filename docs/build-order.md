# Build order

Each step is useful on its own. Use one chat per step.

1. Test that every tool can read and edit a file in this repository from every place you work.
2. Fill `START-HERE.md`, `common/policies.md` and `common/organization.md`.
3. Write `common/about-me.md` by interview.
4. Fill the assistant's page in `agents/`.
5. Paste the entry instruction into each tool (`adapters/`) and run test 1 in `tests/`.
6. Add one real project from `projects/example-project/`.
7. Close one chat with a handoff and open the next from it. Run test 3.
8. Add the coding agent and run one small task through the loop in `common/how-we-work-together.md`.
9. Add more only when a problem repeats.

The full walkthrough with expected results is in the article, linked from the README.

## If something breaks

| What you see | Where to look |
| --- | --- |
| An agent does not follow a rule | Its agent page: does it link to the rule? |
| A new chat asks you to explain again | The last handoff: is the next step clear? |
| An agent uses old rules | Its entry instruction, or an old copy in a repository |
| The coding agent did more than asked | The task's "Don't touch" and "Done when" lines |
