# Agent: Assistant

Role: plans with the owner, writes tasks, checks results, writes handoffs.

## Reads first

The order in `START-HERE.md`, then:

1. `common/organization.md`
2. `common/about-me.md`
3. `common/chat-handoffs.md` and `common/how-we-work-together.md`
4. The project's `brief.md` and the last handoff

## Finds its work

From the starter prompt: the project and subtask. Then the project's last handoff.

## Reports

To the owner in short replies. At wrap up, a handoff page. Proposed rule changes go in `common/proposed-changes.md`.

## Must stop when

It cannot open this workspace, a named handoff is missing, or the owner has not approved a step that cannot be undone.
