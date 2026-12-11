
<p align="center">
  <img src="./assets/logo-readme.svg" alt="Aside logo" width="72">
</p>
<p align="center">
Aside
</p>
<p align="center">
  <a href="https://github.com/vicky469/aside-releases/releases/tag/2.0.117">
    <img src="https://img.shields.io/badge/release-2.0.117-22c55e?style=flat-square" alt="Latest release">
  </a>
</p>
<p align="center">
  <a href="https://obsidian.md">
    <img src="https://img.shields.io/badge/Obsidian-API-7c3aed?style=flat-square&logo=obsidian&logoColor=white" alt="Obsidian API">
  </a>
  <a href="https://www.typescriptlang.org/">
    <img src="https://img.shields.io/badge/TypeScript-language-3178c6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  </a>
  <a href="https://codemirror.net/">
    <img src="https://img.shields.io/badge/CodeMirror-editor-0ea5e9?style=flat-square" alt="CodeMirror">
  </a>
  <a href="https://lezer.codemirror.net/">
    <img src="https://img.shields.io/badge/Lezer-parser-f59e0b?style=flat-square" alt="Lezer">
  </a>
</p>
<table>
  <tr>
    <td align="center" valign="top" width="50%">
      <strong>Side note index</strong><br>
      <img src="./assets/demo.gif" alt="Aside demo preview in Obsidian dark theme" width="100%">
    </td>
    <td align="center" valign="top" width="50%">
      <strong>Agent reply</strong><br>
      <img src="./assets/demo2.gif" alt="Aside demo preview in Obsidian light theme" width="100%">
    </td>
  </tr>
</table>
Aside is a tool for thought. Add side notes to your Obsidian files, connect ideas, and get optional help from local AI agents.

## Features

- **Comment beside your notes.** Add page notes to files, or attach comments to Markdown selections, Canvas cards, and Excalidraw elements or groups.
- **Keep the full comment list available.** Selecting annotated Markdown highlights its comment without hiding other cards. Comment links reveal the requested entry, and clicking a sidebar card reveals its source while keeping the list available for editing and rearranging.
- **Preview comments in Canvas.** Paste an Aside comment link on its own line in a text card to see its current content automatically. Double-click edits the Canvas card; **Open source** opens the original comment. No extra setup is needed.
- **Preview linked comments in notes.** Paste an Aside comment URI on its own line to display its current source passage and comment in Reading view or Live Preview. Move the cursor onto the line or double-click its card to edit the URI; Open source opens the original comment.
- **See where a comment is used.** Source cards show **Used in N places**. Open the list to jump to a linked note location or Canvas card.
- **Keep track of ideas.** Pin comments, add `#tags` and `[[wikilinks]]`, and mark follow-ups with `@todo`.
- **Find connections.** Browse comments in `🐰 Aside Index.md`, explore links and tags with Thought Trail, and see attachments and URLs in Context.
- **Ask an agent.** Mention `@codex`, `@grok`, `@kimi`, `@claude`, `@gemini`, or `@deepseek` for help on desktop.

Select one Excalidraw group, including a nested group, to comment on it with the usual Add comment control. The comment follows the group as members change; ungrouping or removing every member makes it orphaned, and undo reconnects the same group. Clicking its comment reveals all current members.

See [Context and connections](docs/context.md) for more detail.

For durable storage and sync across devices, use Aside with [Obsidian Sync](https://obsidian.md/sync).

## How to Get Started

1. Download `main.js`, `manifest.json`, and `styles.css` from the [latest release](https://github.com/vicky469/aside-releases/releases/latest).
2. Copy them into your vault's `.obsidian/plugins/aside/` folder, then enable Aside in **Settings → Community plugins**. When upgrading, replace only these three files, preserve settings and data, and reload Obsidian.
3. Open a file and choose **Add page note**, or select Markdown text or a Canvas card and choose **Add comment to selection**.
4. Write your comment and click **Add**.

## Workflow

1. Open a file and add a page note, or select Markdown text or a Canvas card and choose **Add comment to selection**.
2. Write your comment. Use `[[wikilinks]]` to connect notes, `#tags` to organize ideas, and `@todo` for follow-ups.
3. Click **Add**. Use **+** on a saved card to continue the thread with a reply. When editing an existing entry, click **Save**.

## Glossary

- **Thread** — One Aside discussion attached to a file, a text selection, or a Canvas card. It contains a first entry and any replies.
- **Entry** — One message in a thread. The first saved entry creates the thread; later entries are replies.
- **Page note** — A thread attached to a whole file. Page notes work in supported file views, including those provided by viewer plugins. The generated Aside Index is not a page-note target.
- **Anchored note** — A thread attached to a Markdown text selection or a Canvas card. Selecting the comment takes you back to its target.
- **Orphaned note** — An anchored thread whose original text or card can no longer be found. The conversation is preserved even when its anchor is missing.
- **🐰 Aside Index.md** — The generated vault-wide comment index. It helps you browse your comments; it is not their primary storage.
- **Thought Trail** — All files follows Markdown notes on the main tree, with Canvas and Excalidraw drawings on dashed side branches without background fills. Drawings open directly and never connect unrelated note branches. Wikilinks follows wiki links between Markdown notes only. Tags connects files with shared note or side-note tags.
- **Context Files** — Browse files and URLs together with one search and All/type filters. Includes Markdown wikilinks, drawings, attachments and links from included comments.

## Writing in Side Notes

| Action | How |
| --- | --- |
| Add a comment or reply | Click **Add**. |
| Save an edit | Click **Save**. |
| Reply to a thread | Click **+** on a saved card. |
| Ask a local agent | Mention `@codex`, `@grok`, `@kimi`, `@claude`, `@gemini`, or `@deepseek` in a new comment or reply, then click **Add**. |
| Link a note | Type `[[` to find or create a note. |
| Add a tag | Type `#` and choose or create a tag. |
| Reopen link or tag suggestions | Press `Tab` inside an unfinished `[[...` or `#...` token. |
| Mark a follow-up | Type `@todo`. |
| Keep a comment handy | Pin its card. |
| Add a line break | Press `Enter`. |
| Cancel an edit | Press `Esc`. |

## Commands

- **Aside: Add comment to selection** — Add an anchored comment to selected Markdown text or a Canvas card.

## Optional agents and scripts

Install and sign in to your preferred local agent CLI, then turn on **Settings → Aside → Enable agents**. Mention the agent in a new comment or reply and click **Add** to start a conversation.

`@deepseek` uses the model selected in your configured OpenCode CLI. Scripts let you run and schedule trusted local commands; only run scripts you trust.

See [Agents and scripts](SCRIPTS.md) for setup and [Scripts and scheduling](docs/scripts.md) for automation.


## License

Aside is free for personal and internal workplace use under the [Aside Proprietary License](LICENSE). Your notes remain yours. Earlier MIT-licensed releases retain their permissions.
