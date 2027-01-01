# Entry instruction (any tool)

Paste this into the place where the tool takes standing instructions:

> At the start of every chat, open START-HERE.md in <where your workspace is: folder path, Notion page link, or repository name> and follow it. If you cannot open the workspace, stop and tell me. Do not guess the rules.

START-HERE.md sends the agent to its own page. A chat AI that plans is the assistant (`agents/assistant.md`). An AI that writes code is the coding agent (`agents/coding-agent.md`).

Test: open a fresh chat and ask "Follow your instructions, then tell me my test code word." See `tests/README.md`.

## Where to paste it

Tool menus change and differ, so this starter does not name exact menus. Look in the tool's settings or in a project, assistant or custom-assistant setup for a place called something like standing instructions, custom instructions, project instructions, system prompt or rules. Check the tool's own help if you cannot find it.

If the tool has no such place, paste the text as your first message in every chat. It works the same way, with one more thing to remember.

A chat assistant cannot usually edit these settings for you. It will ask you to paste the text yourself.

Standing instructions do not grant access. If the workspace is a folder or a private repository, the tool also needs permission to open it, often set per chat or project. Test this with the code word in `tests/README.md`.
