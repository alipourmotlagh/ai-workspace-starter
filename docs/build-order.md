# Build order

The guided setup (`GUIDE.md`) follows these steps in one chat. Each step is useful on its own. If a chat gets long, close it with a handoff and continue in a new one.

| # | Step | Why | Who | You should see |
| --- | --- | --- | --- | --- |
| 1 | Test that every tool can read and edit a page in your workspace from every place you work | You find a platform limit before you build on it | You and the AI | A second line added to a page called `test`, visible when you open it yourself (in git, also in the history). Delete `test` afterwards |
| 2 | Fill `START-HERE.md`, `common/policies.md` and `common/organization.md` | Every agent needs the front door, the few hard rules and the roles | The AI writes, you approve | Three short pages, readable in a minute each, with your name and your tools |
| 3 | Write `common/about-me.md` by interview, including a test code word | Agents give better answers when they know you, and the code word proves later that a tool read it | You answer, the AI writes | One page in your words, a Test code word section, an empty Corrections log |
| 4 | Fill the assistant's page in `agents/` | The agent that plans needs to know what to read and when to stop | The AI | A page that mostly links to `common/` |
| 5 | Paste the entry instruction from `adapters/generic.md` into each tool, then run test 1 in `tests/README.md` | The instruction is what sends each new chat to the workspace | You | A fresh chat with access to the workspace tells you your test code word without being told where it is |
| 6 | Add one real project from `projects/example-project/` and remove the example | The work needs a home, and an example left behind can be mistaken for real context | You choose, the AI writes | A project folder with a half-page brief and an empty decisions log |
| 7 | Close one chat with a handoff and open the next from it, then run test 3 | This is how work continues without you explaining again | You and the AI | The new chat repeats the goal and the next step in two lines |
| 8 | If you use a coding agent: add its page and run one small task through the loop in `common/how-we-work-together.md` | It tests that two agents can work through pages and be checked | You and both agents | A result page with the raw git output and a verdict from the assistant |
| 9 | Add more only when a problem repeats, for example when you give the same correction a third time | A page that saves no time after a month is clutter | You | Nothing new until something goes wrong |

The full walkthrough with expected results is the article "How to build an AI workspace" on dobedobedo.today (link in the README once published).

## Setup is done when

- Steps 1 to 7 have passed (step 8 only if you use a coding agent).
- No `<placeholder>` is left in the pages you use.
- The example project is removed, or kept on purpose and marked as such.
- The test code word test passed in a fresh chat.

## If something breaks

| What you see | Where to look |
| --- | --- |
| An agent does not follow a rule | Its agent page: does it link to the rule? |
| A new chat asks you to explain again | The last handoff: is the next step clear? |
| An agent uses old rules | Its entry instruction, or an old copy of the rules somewhere |
| The coding agent did more than asked | The task's "Don't touch" and "Done when" lines |
