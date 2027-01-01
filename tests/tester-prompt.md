# Tester prompt (any model)

Use this to test the starter with a fresh chat in any tool: Claude, ChatGPT, Gemini, Cursor, a local model. One chat per tool. Do not fill in the placeholders first: the test is whether the starter is clear as it is.

## Before you start

- If the tool can open the repository (connected repo, a clone it can read, or a public link), use the prompt as written.
- If it cannot, paste the contents of `START-HERE.md`, `common/policies.md`, `common/about-me.md` and `agents/assistant.md` below the prompt. Write down that you did this.

## The prompt

```
You are testing an AI workspace starter, not building on it. Do not invent anything. If you cannot open something, say so and stop.

Part 1. Answer all of this in your first reply.
1. Open START-HERE.md in the repository [repository name or link], then follow it to your own page in agents/ (a chat AI that plans is the assistant). Tell me which page you are and which pages you read, in order.
2. Answer in one line each: What is your role? What must you stop and ask about? Who decides?
3. Read docs/build-order.md and tests/README.md. List, in a table, every step that was unclear, missing or contradicted another page. For each: the file, the problem, a one-line fix. Write "none" if there is none.
4. Say what you could not do in this tool, and whether you followed the pages or guessed.

Part 2. After Part 1, ask me the five interview questions needed to fill common/about-me.md and wait. After my answers, show the text you would write into common/about-me.md. Do not save it anywhere.
```


## What to record

Copy the results into the table below, or into an issue.

| Tool and model | Could open the repo? (yes / pasted) | Followed START-HERE? | Guessed anywhere? | Unclear steps found |
| --- | --- | --- | --- | --- |

## Pass

The agent names its own page and the pages it read in the right order, answers the role questions from the pages, asks the five interview questions, and either finds no unclear steps or lists real ones. A guess about a rule counts as a failure of the pages, not of the model: fix the page that should have said it.
