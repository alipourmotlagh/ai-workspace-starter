# START HERE

Purpose: this workspace is the single source of truth for how <your name> works with AI agents.

## If you cannot read this workspace

Stop and tell <your name>. Do not guess the rules and do not work from an old copy.

## The roles

Details are in `common/organization.md`.

- Owner: <your name>. Decides.
- Assistant: plans, writes tasks, checks results. Page: `agents/assistant.md`.
- Coding agent: writes code and results. Page: `agents/coding-agent.md`.

Your role comes from what you do, not from the tool's name. If you plan, write tasks and check results, you are the assistant, whichever chat AI you are. If you write code, you are the coding agent. The table in `common/organization.md` lists which tool has which role. If you do not fit either, stop and ask <your name>. They will add you with `common/templates/agent-page.md`.

## Read in this order

1. `common/policies.md`
2. Your own page in `agents/`
3. The pages your own page names

Every other page points here for the order. Do not use a different one.

## If two instructions disagree

The order of priority is:

1. The owner's request and the safety rules of the tool you run in
2. `common/policies.md`
3. Your own page in `agents/`
4. The project's `brief.md`
5. The current task
6. A handoff (it shows progress and is not a rule)

A tool's own instruction only sends you here. It does not override these pages. If two pages disagree, stop, name both, and ask the owner.

## Map

- `common/` rules and context for every agent
- `agents/` one page per agent
- `projects/` the work
- `archive/` replaced pages
