# Platform: folder on your computer

## How the pages are stored

Plain text files in a folder, for example `ai-workspace/`, with the same sub-folders as this starter (`common/`, `agents/`, `projects/`). Use Markdown (`.md`).

## How to set it up

1. Create the folder and decide a path you will not move. Tell your AI the path and whether the folder is backed up or uses git.
2. Put the pages in it. If your AI cannot create files, it gives you each page in turn and you save it with the file name it gives.
3. Entry instruction: for each tool, write the folder path into the standing instructions, using `adapters/generic.md` with the path instead of the repository name.

## Limits

- Standing instructions only tell the agent what to read. They do not give the tool permission to open your folder. In many tools that permission is given per chat or per project (for example by starting the chat from, or attaching, that folder). If a fresh chat never asks for access and cannot find the files, give the chat access to the folder first.
- A tool must be able to read that folder (some desktop apps and coding agents can, many web chats cannot). Where it cannot, paste `START-HERE.md` and the agent's page at the start of the chat.
- Nothing keeps a history of changes unless you also use git or backups.
- Phones usually cannot reach the folder.
