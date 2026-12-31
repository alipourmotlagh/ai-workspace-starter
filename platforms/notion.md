# Platform: Notion

## How the pages are stored

One Notion page called `AI Workspace`. Each folder in this starter becomes a sub-page (`common`, `agents`, `projects`, `archive`), and each file becomes a page inside it. Keep the same titles, so the links in the pages still make sense.

## How to set it up

1. Create the `AI Workspace` page and the sub-pages.
2. If your AI has a Notion connection and can create pages, let it. If not, it gives you each page in turn and you paste it into a new Notion page with the title it gives.
3. Entry instruction: use `adapters/generic.md`, with the link to your `START-HERE` page instead of the repository name.

## Limits

- The AI needs a Notion connection to read or write pages. Without one, pages are copied by hand.
- At the time of writing, a Notion page could not be limited to one agent, so "each agent writes only its own pages" is a written rule, not something Notion enforces.
- No separate branches: a change is live at once, so tell agents to write new pages rather than rewrite old ones.
- Works well on phone, web and laptop with the same pages.
