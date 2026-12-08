# Research vault: rules for Claude

This folder is an Obsidian vault for one research topic. Read index.md first.

## Folders
- inbox/: new material waits here until I file it.
- documents/: original sources (PDFs, reports, data notes). Read-only.
- notes/: one reading note per source, made from templates/note-template.md; notes/zotero/ holds notes imported from Zotero.
- wiki/: synthesis pages by topic; wiki/topics-index.md lists them.
- templates/: templates for Obsidian's Templates plugin; zotero-note.md is for the Zotero Integration plugin.
- .obsidian/: Obsidian's own settings. Never touch it.

## Rules
- documents/ is read-only: never edit, move, rename or delete a file there.
- Notes are leads; the original is the evidence. A fact about a source needs a quote and a page from the original.
- Every claim added to a wiki page cites its source: a link to the reading note plus the page.
- Link notes with wikilinks (double square brackets), not Markdown links.
- File names are lowercase with hyphens, for example negative-electricity-prices.md. CLAUDE.md and the README.md files keep their names.
- Dates are ISO 8601, for example 2026-11-18.
- Every new note starts with properties: title, created, tags.
- If something is not in the sources, write "not stated". Do not fill gaps from memory.
- Never delete a file: ask, then move it to _archive/. Ask before moving or renaming any file, and show a plan before changing more than one file.
- .claude/settings.json also blocks edits to documents/ and .obsidian/; do not try to work around it.
