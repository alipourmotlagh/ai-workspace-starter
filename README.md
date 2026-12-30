# AI workspace starter

An AI workspace is a set of written pages that your AI agents read before they start and write to before they stop. This repository is a starting copy you can fill in.

It follows the series on [dobedobedo.today](https://dobedobedo.today/log):

- [How I set up my AI workspace](https://dobedobedo.today/log/how-i-set-up-my-ai-workspace) (the history)
- [How my AI workspace is structured](https://dobedobedo.today/log/how-my-ai-workspace-is-structured) (the design)
- How to build an AI workspace (the steps; link added when published)

Status: version 0.1. Nobody has followed it from zero yet, so a step may be missing. Open an issue if you find one.

## How to use it

1. Copy this repository to a private repository of your own.
2. Open `START-HERE.md` and follow the steps in `docs/build-order.md`.
3. Replace every `<placeholder>` with your own text. Delete what you do not need.
4. Paste the entry instruction for each of your tools (see `adapters/`).
5. Run the checks in `tests/` with a fresh chat.

Keep your copy private. `common/about-me.md` will hold facts about you.

## What is in it

| Folder or file | Holds |
| --- | --- |
| `START-HERE.md` | The front door. Roles, where each agent goes next. |
| `AGENTS.md` | A short pointer for tools that read this file name from a repository. |
| `common/` | Rules and context that are true for every agent. |
| `agents/` | One page per agent. |
| `adapters/` | One short entry instruction per tool, including a placeholder for local models. |
| `projects/` | One folder per project: brief, decisions, handoffs, tasks. |
| `archive/` | Replaced pages. Nothing here counts as a rule. |
| `docs/` | How to build and grow the workspace. |
| `tests/` | Prompts to check the setup with a fresh chat. |

## Growing it

- New agent: copy `common/templates/agent-page.md` to `agents/`, add a line to `common/organization.md`, add an adapter in `adapters/`.
- New tool or local model: add one file in `adapters/`. No rule changes.
- New rule: one proposed line in `common/proposed-changes.md`, then edit the one page where it lives and log it in `common/decisions.md`.

Add a page only when a problem repeats.

## What it does not do

It holds rules and context. It is not a lock. Git does not stop an agent that can write to the repository from writing in the wrong folder, so check the real changes before you merge.

It is built for one person and a few agents. Teams and agents that work on their own are not designed yet.

## No work content

Never put information from an employer or secrets in this repository. Keep it generic.

## License

MIT, see `LICENSE`.
