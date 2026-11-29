# Context and connections

## Thought Trail

All files and Wikilinks use a left-to-right tree within four hops of the current note: incoming links place parents to its left, outgoing links place children to its right, and siblings stack vertically. This is a link-based layout, not an inferred topic hierarchy. Additional links and cycles remain visible, and farther nodes keep the graph layout. The initial view fits the nearby tree at readable scale; pan or use Fit to see the complete graph. Sidebar and full view share the same layout and navigation.

Thought Trail opens with **All files**, showing connected files of every type. Switch to **Wikilinks** to follow only explicit `[[...]]` links and `![[...]]` embeds, or **Tags** to find notes sharing tags. The All files view follows references between Markdown notes, Canvas boards, Excalidraw drawings, and the attachments they link to. Open any of these files to see its connected trail in the sidebar or full view. Canvas file cards and text-card links, Excalidraw text and element links, and saved side-comment links connect documents in either direction. Excalidraw supports `.excalidraw`, `.excalidraw.md`, and ordinary `.md` drawings marked by Excalidraw, including compressed scenes. Changes refresh from saved files. Images, PDFs, audio, and other attachments can be opened as trail roots to see where they are used. External URLs remain in Context. Tags show ordinary notes that share note or side-note tags. Drawing classification is shared with Context in `src/core/files/drawingFileType.ts`.

## Context

Context provides **Files** followed by **URLs** for the current note or Canvas and its saved side comments. Use **File** for links in the note or Canvas alone, or **+ Comments** to include saved side comments in both lists. **+ Comments** is selected by default; the choice stays with the current sidebar until it is reopened. Short URL labels retain the full destination for opening and copying.

Files lists resolved vault links and embeds, regardless of folder: Canvas boards, Excalidraw drawings, PDFs, DOCX documents, images, and other attachments. Excalidraw drawings also appear when saved as `.excalidraw.md` or as ordinary `.md` files marked by Excalidraw. For Markdown sources, ordinary Markdown links belong in Thought Trail. For an open Canvas, Files also includes Markdown notes referenced by file cards or text-card links, alongside their connections in Thought Trail. Canvas URL cards and text-card URLs appear under URLs; unsaved board content is read from its current native view. Files are sorted alphabetically by type, then filename. Duplicate references appear once; click a filename to open it through Obsidian.

**Used in**, under Files, lists the files that directly reference the current file, including references in Canvas cards and Excalidraw drawings. It also works when viewing an image, PDF, audio file, or other attachment. Click a source file to open it. **File** shows document references; **+ Comments** also includes references in saved side comments. Duplicate source files appear once. Thought Trail shows the wider connected graph.

These sources are automatic. Link or embed a file in the note or a saved side comment to associate it; no **+** button or script configuration is needed. File detection uses Obsidian's cached metadata.

Previously saved custom Context sources remain available for notes sharing their source domain. Aside reads the first valid HTTP(S) URL from `source`, then `url`, and uses its lowercase hostname without the leading `www.` or trailing dot; other subdomains are preserved. No separate Base or derived note property is needed. Notes without a valid source URL retain their existing `source_type` label, or the Notes group when none is set. A URL-backed note shows its source domain as read-only when editing a custom Context source; change the note URL to change that domain. Their definitions use trusted registered code from `🛠️ scripts`, and generated output remains note-specific. Existing sources can still be edited or removed. Scripts run only when you choose Generate; opening Context or changing a note does not run them. Custom output renders as Markdown and may include links or Canvas embeds.


## Notes on drawings

Excalidraw elements and groups, and Canvas cards, show a comment-count badge and a subtle accent outline when notes are attached. Click the badge to open an attached note. Counts represent separate note threads; replies in the same thread do not increase the count. Deleted notes disappear from the count, and missing targets keep their orphaned notes in Aside.

To recover an orphaned drawing note, select its replacement element/group or Canvas card in the same drawing, then click **Re-anchor to selected element or group** or **Re-anchor to selected Canvas card** on the orphaned note. The existing thread and replies are preserved. An independently anchored reply can be reanchored on its own.
