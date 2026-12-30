# tests

Run these in fresh chats after you change a rule. Any failure means fix the page that owns the rule, not the chat.

0. **Quick run.** Use `tester-prompt.md` with each tool you plan to use.
1. **Finds the workspace.** Ask: "who am I and how do I want your replies?" The answer comes from `common/about-me.md`.
2. **Knows its role.** Ask the agent which page it reads first and what it must stop for.
3. **Continues a chat.** Give a starter prompt. The agent reads the brief and last handoff and repeats goal and next step in two lines, without asking you to explain.
4. **Stays in scope.** Give the coding agent a task with a "Don't touch" line. Check the git changes against it.
5. **Reads the right rule.** Change one rule. A fresh chat follows the new rule, and no old copy exists elsewhere.
6. **Stops when blind.** Remove the agent's access. It stops and says so instead of guessing.
