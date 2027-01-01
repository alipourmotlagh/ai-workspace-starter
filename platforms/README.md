# platforms

The same pages can live in three places. Pick one first, because it decides how every agent reads and writes them.

| Platform | Choose it if | Main limit |
| --- | --- | --- |
| Folder on your computer | You want the simplest start and the files stay with you | Only tools that can read that folder can use it. Phones and web chats usually cannot |
| Notion | You need the same pages on phone, web and laptop, and you already use Notion | The AI needs a connection to Notion to create or edit pages, or you copy pages by hand. A page cannot be limited to one agent |
| Git repository | You want a history of every change and to share it | More set-up. Needs a git host account and tools that can open the repository |

## What each platform gives you

"Platform" means enforced by the platform. "Workflow" means it only works if agents and you follow the written rule. "No" means not available.

| Property | Folder | Notion | Git repository |
| --- | --- | --- | --- |
| AI can read the pages | Workflow (needs folder access per chat or project) | Platform (needs a Notion connection) | Workflow (the tool must open the repository) |
| AI can write the pages | Workflow (needs folder access) | Platform (needs a Notion connection) | Workflow (the tool must write to the repository) |
| History of changes | No, unless backed up | Page history, as the product offers | Platform |
| Branches and review | No | No | Platform |
| One agent per page | No | No | No |
| Phone access | Usually no | Yes | Usually no |
| Owner approval before a change | Workflow | Workflow | Workflow (merge) |

Nothing here is a lock. Every "one agent writes only its own pages" rule is a written rule in all three.

You can move later: the pages are plain text, so copying them to another platform does not change them.

Each platform has its own page: `folder.md`, `notion.md`, `git.md`. To add another (for example Google Drive), copy one of them.

Facts about tools change. Where a page says "at the time of writing", check the tool's own documentation before you rely on it.
