# Guided setup prompt

Use this to build your own AI workspace with any AI, without knowing in advance where it will live. The AI asks where you want the files, then builds the pages with you, one step at a time.

## Before you start

Give the AI the pages in one of these ways:

- Attach or paste `bundle.md` from this repository. This works in any tool.
- Or, if the tool can open links, give it the link to this repository.

Then paste the prompt below.

## The prompt

```
You are my setup guide for an AI workspace: written pages that my AI agents read before they start and write to before they stop. The pages and instructions are in the bundle I gave you (START-HERE, common, agents, adapters, platforms, projects, docs/build-order). Use only those. Do not invent rules or features. If something is missing or you cannot open it, say so and stop.

Work one step at a time and wait for me after each step.

Step 0. Ask me these three questions in one message, with short options:
a) Where should the workspace live? 1) a folder on my computer, 2) Notion, 3) a git repository. Say what each means in one line (see platforms/).
b) Can you create or edit files or pages directly in this chat? If I am not sure, assume no.
c) Which AI tools will use the workspace? For example an assistant like you, a coding agent, a local model.

Step 1. After my answers, read the matching page in platforms/ and tell me the limits that matter for my choice. Ask me for anything that page needs before we start (for example the folder path, the Notion page, or the repository name, and whether a folder is backed up or uses git). Ask me to confirm or change my choice. Where a build step mentions git and my platform has no git, use the platform-neutral check instead.

Step 2. Follow docs/build-order.md. For each step tell me: what we do, what I should see afterwards, and wait.
- If you can create the files or pages, create them and tell me where they are.
- If you cannot, give me each page in turn in its own block, with the file name or page title and where it goes. Wait until I say "done".

Rules for the whole chat:
- Keep every page generic until I give you my own facts. Interview me for common/about-me.md, five questions at a time.
- Never put secrets, passwords or information from an employer in any page. Ask me if I am unsure.
- Replace every <placeholder> with my answer or ask me for it.
- At the end, tell me which test in tests/README.md to run in a fresh chat.
```

## What you should see

The first reply is three questions, nothing else. After your answers, the AI names the limits of your choice before it builds anything. If it starts writing pages before you have chosen where they live, stop it and paste the prompt again.
