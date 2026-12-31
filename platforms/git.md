# Platform: git repository

## How the pages are stored

Markdown files in a repository, laid out as in this starter. Make the repository private, because `common/about-me.md` holds facts about you.

## How to set it up

1. Create a private repository on a git host, and copy these files into it (or use this repository as a template).
2. If your AI can create files and commits in the repository, let it work on a branch. If not, it gives you each page in turn and you save it.
3. Entry instruction: use `adapters/generic.md` with the repository name.

## Limits

- The tool must be able to open the repository. Some chat tools cannot, so paste `START-HERE.md` and the agent's page at the start of the chat.
- Git does not stop an agent that can write to the repository from writing in the wrong folder. Check the real changes before you merge, and never let an agent push to the main branch.
- Most work happens on a computer, not a phone.
