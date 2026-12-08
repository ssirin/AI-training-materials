---
name: triage-raindrop
description: "Sort a Raindrop.io collection in one planned batch: subagents classify every bookmark (a post about a paper is resolved to the paper itself, duplicates are checked), one plan, one approval, then papers go to inbox/download-list.md, articles become short notes in inbox/, and the processed bookmarks are deleted. Use for 'triage Raindrop', 'go through my read-later list', or /triage-raindrop [collection] [max=N]."
---

# Triage a Raindrop collection

Three stages: (1) classify everything, read-only; (2) show one plan and wait for one approval; (3) carry it out with no further questions. Nothing is written and no bookmark is deleted before the approval.

Needs the Raindrop connector (claude.ai login). Works in the starter vault: `inbox/`, `documents/`, `notes/`.

## Arguments

- `collection`: a collection name or id. Default: Unsorted (id -1). If several collections match, ask.
- `max=N`: plan at most N bookmarks this run, papers first. The rest stay in Raindrop for the next run.

## Stage 0: check (read-only)

1. List the collections with the Raindrop connector. If it fails, tell me to reconnect Raindrop in claude.ai and stop.
2. If the collection is empty, say "Nothing to triage" and stop.

## Stage 1: classify (read-only)

1. List every bookmark in the collection; page until a short page comes back.
2. Split the bookmarks into at most three groups and give each group to one subagent, all in one message. Tell each one to read only: no Raindrop changes, no file writes. Subagents keep the connector's tools, so this rests on the instruction; check their rows before the plan.
3. Each subagent returns one row per bookmark: `id | title (authors, year) | best link | action | one-line summary | confidence | duplicate of`.

Actions:

| Action | When | Goes to |
|---|---|---|
| Paper | a journal article, working paper, report or book | a row in `inbox/download-list.md` |
| Article | a substantive news story, blog post or column | a short note in `inbox/` |
| Delete | a duplicate, event page, call for papers, promotion, or a headline with no content | nothing |

Rules:
- A post that announces a paper is the paper: find the DOI or the publisher's page, never keep the post's link.
- Decode redirect links (Google Scholar alerts, LinkedIn `lnkd.in`) to the real target.
- Duplicates: search `documents/`, `notes/`, `inbox/` and `inbox/download-list.md` for the title's distinctive words. A hit means Delete, with the path it duplicates. If the match rests on a file name only, say so.

## Stage 2: one plan, one approval

Show:
- a totals line: `N papers · N articles · N deletes`;
- a table of papers: `# | title (authors, year) | link`;
- a list of articles and of deletes, each delete with its reason;
- flags: low-confidence rows, missing DOIs, file-name-only duplicates.

Then ask once: Approve, Adjust, or Cancel. Cancel leaves every bookmark as it was.

## Stage 3: carry it out

1. **Papers:** append one row per paper to `inbox/download-list.md`: `| <date> | <title> | <link> | raindrop <id> |`. Create the file with a header row if it does not exist.
2. **Articles:** write one new note per article in `inbox/`, named in lowercase with hyphens. Start it with properties (`title`, `source`, `created`, `tags: [raindrop]`), then a two- or three-sentence summary and the excerpt. If the page cannot be fetched, report the item as failed and write nothing.
3. **Raindrop:** delete the bookmarks of every item done in steps 1–2 and of every Delete row, in batches of at most 150 (the connector's limit per call). Deleted bookmarks go to Raindrop's Trash and can be restored. A failed item keeps its bookmark and returns in the next run.

One item's failure never stops the batch.

## Stage 4: check and report

List the collection again: only the failed items should remain. Report:

```
Done: P papers added to inbox/download-list.md · A article notes · D deleted.
Failed (still in Raindrop): … | none
Collection now: K bookmarks.
```

## Never

- Write, move or delete anything before the approval.
- Edit an existing file other than appending rows to `inbox/download-list.md`.
- Touch `documents/` (read-only).
- Move bookmarks between collections: processed bookmarks are deleted.
