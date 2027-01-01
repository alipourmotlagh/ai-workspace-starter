# adapters

Each tool holds one short entry instruction that sends the agent to this repository. The rules stay in `common/`, so changing a rule never means pasting into a tool again.

One file per tool:

- `claude.md`
- `cursor.md`
- `local-model.md` (placeholder)
- `generic.md` (any other tool, including where to paste the text)

To add a tool: copy `generic.md`, rename it, and fill in where that tool takes instructions. Tool menus change, so check the tool's own documentation for the place to paste.
