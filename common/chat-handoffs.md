# Chat handoffs

One chat does one subtask. The handoff page carries the work, not the chat.

1. Start with a two-line starter prompt: `continue <project> / <subtask>` and `Chat name to use: <CODE> #<number> - <goal>`.
2. The chat reads the project brief and the last handoff, and repeats the goal and the next step back in two lines.
3. It works on that one subtask.
4. When the owner says "wrap up", the chat writes a handoff from `templates/handoff.md` in the project's `handoffs/` folder, with the starter prompt for the next chat.

Rules:

- One chat open per project at a time. Parallel chats let the numbering and handoffs fall out of step.
- Hand work over through pages, never through copied text.
- If a new chat has to ask the owner to explain again, fix the handoff, not the chat.
