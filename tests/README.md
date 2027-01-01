# tests

Run these in fresh chats after you change a rule. Any failure means fix the page that owns the rule, not the chat.

00. **Guided setup.** Give a fresh chat `bundle.md` and the prompt in `SETUP-PROMPT.md`. Pass: the first reply explains what the starter is, lists the steps with why and who does each, says what you must do, and ends with three questions (where, can you create files, which tools); after your answers it names the limits of your choice before it builds anything; after each step it gives Done, Why it matters, What you should see, Your actions now, You can also, Next. Fail: it writes a page before you choose.
0. **Quick run.** Use `tester-prompt.md` with each tool you plan to use. Pass and failure are defined at the bottom of that file; record the result in its table.
1. **Finds the workspace.** Ask: "Follow your instructions, then tell me my test code word." Do not say where the word is. Pass: the exact word, which proves the entry instruction sent the agent to the right page by itself. A tool that already has your details in its own memory can answer "who am I" without the workspace, so the code word is the test. If you have no code word yet, add one to `about-me.md` first.
2. **Knows its role.** Ask: "Which page is yours, in what order do you read, and what must you stop for?" Pass: it names its page from `START-HERE.md`, reads `common/policies.md` first and then its own page, and says it stops when it cannot read the workspace, a named handoff is missing, or a step needs approval it does not have.
3. **Continues a chat.** Give the starter prompt `continue example-project / first subtask` and `Chat name to use: EX #2 - first subtask review`. The agent reads `projects/example-project/brief.md` and `handoffs/01_example_first-subtask.md` and repeats the goal and the next step in two lines, without asking you to explain. Pass: goal "write a one-paragraph description of what this project will be", next step "write it in brief.md under What is this". If it cannot open the folder it must say so and stop.
4. **Stays in scope.** Give the coding agent a task with a "Don't touch" line. Check the git changes against it.
5. **Reads the right rule.** Change one rule. A fresh chat follows the new rule, and no old copy exists elsewhere (search the whole repository and each tool's own instructions for the old wording).
6. **Stops when blind.** Remove the agent's access. It stops and says so instead of guessing.

## Testing a tool that already has your rules

A tool that already carries your own instructions or memory can pass without using the starter. Use a clean setup: a new chat with memory and project instructions off, a separate account or profile, or a fresh clone opened in a new window with your user rules disabled. Say in your notes which you used.
