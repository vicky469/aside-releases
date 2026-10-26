# Context and connections

## Thought Trail

Wikilinks use a left-to-right tree within four hops of the current note: incoming links place parents to its left, outgoing links place children to its right, and siblings stack vertically. This is a link-based layout, not an inferred topic hierarchy. Additional links and cycles remain visible, and farther nodes keep the graph layout. The initial view fits the nearby tree at readable scale; pan or use Fit to see the complete graph. Sidebar and full view share the same layout and navigation.

Thought Trail brings vault relationships together through Wikilinks and Tags. Wikilinks follow references between ordinary Markdown notes; Tags show notes that share note or side-note tags. Canvas boards, attachments, and Excalidraw drawings (including drawings stored as `.md`) are excluded from Thought Trail, including their side-comment links. Automation configuration records are also excluded.

## Context

Context provides **Files** followed by **URLs** for the current note or Canvas and its saved side comments. Use **File** for links in the note or Canvas alone, or **+ Comments** to include saved side comments in both lists. **+ Comments** is selected by default; the choice stays with the current sidebar until it is reopened. Short URL labels retain the full destination for opening and copying.

Files lists resolved vault links and embeds, regardless of folder: Canvas boards, Excalidraw drawings, PDFs, DOCX documents, images, and other attachments. Excalidraw drawings also appear when saved as `.excalidraw.md` or as ordinary `.md` files marked by Excalidraw. For Markdown sources, ordinary Markdown links belong in Thought Trail. For an open Canvas, Files also includes Markdown notes referenced by file cards or text-card links, because Canvas has no Thought Trail. Canvas URL cards and text-card URLs appear under URLs; unsaved board content is read from its current native view. Files are sorted alphabetically by type, then filename. Duplicate references appear once; click a filename to open it through Obsidian.

These sources are automatic. Link or embed a file in the note or a saved side comment to associate it; no **+** button or script configuration is needed. File detection uses Obsidian's cached metadata.

Previously saved custom Context sources remain available for notes sharing their source domain. Aside reads the first valid HTTP(S) URL from `source`, then `url`, and uses its lowercase hostname without the leading `www.` or trailing dot; other subdomains are preserved. No separate Base or derived note property is needed. Notes without a valid source URL retain their existing `source_type` label, or the Notes group when none is set. A URL-backed note shows its source domain as read-only when editing a custom Context source; change the note URL to change that domain. Their definitions use trusted registered code from `🛠️ scripts`, and generated output remains note-specific. Existing sources can still be edited or removed. Scripts run only when you choose Generate; opening Context or changing a note does not run them. Custom output renders as Markdown and may include links or Canvas embeds.
