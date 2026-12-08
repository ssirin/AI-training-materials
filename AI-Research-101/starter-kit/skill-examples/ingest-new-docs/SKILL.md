---
name: ingest-new-docs
description: "Ingest new papers into the vault: upload new PDFs in documents/ to a Gemini Notebook notebook with the nlm CLI, save one structured review per paper in notes/, check each review against the original PDF, then add the reviews that pass to the wiki/topics/ pages. Use for 'ingest new docs', 'process the new papers', or /ingest-new-docs after PDFs land in documents/."
---

# Ingest new documents

Needs the `nlm` command-line tool (`uv tool install notebooklm-mcp-cli`) and a Google login (`nlm login`). Works in the starter vault: `inbox/`, `documents/` (read-only), `notes/`, `wiki/`.

The run log is `notes/ingest-log.json`: the notebook ID, and one row per PDF (`file`, `source_id`, `status`, `note`). Create it after asking me which notebook to use (`nlm notebook list`, or `nlm notebook create "<topic>"`). Before the first run, set the notebook's standing review instruction once (cookbook L1, slide 65): `nlm chat configure <notebook-id> --goal custom --prompt "<instruction>"`.

## Steps

0. **Login.** Run `nlm login --check`. If the login has expired, ask me to run `nlm login` and stop.

1. **Waiting files.** List the PDFs in `inbox/` and anything in `documents/` that does not look like an original. Show one table (`file | what it seems to be | where it belongs`) and move nothing: I file originals into `documents/` myself.

2. **New files.** A PDF in `documents/` with no row in the log is new. If there is none, say "Nothing to ingest" and stop.

3. **Upload, one file per command.** For each new PDF, run `nlm source add <notebook-id> --file "documents/<file>.pdf" --wait --json`. Write its source ID into the log right away (`status: uploaded`).

4. **One review per paper, each in its own conversation.** Run:

   ```
   nlm notebook query <notebook-id> "Review the uploaded <file> according to the notebook's instructions. Do not review any other files in the notebook." --source-ids <source-id> --new-conversation --json --timeout 300
   ```

   Save the answer as `notes/<file-stem>-review.md`, starting with properties (`title`, `created`, `tags: [review]`, `source-file: documents/<file>.pdf`, `source_id`). If that file already exists, ask before writing: it may be your own reading note. If a query fails, query again with the same source ID: **never upload a file twice**.

5. **Check before the wiki.** For each new note:
   - the paper's title and first author must be on the first page of the PDF;
   - at least three quotes in the note must be found on their stated pages.

   A note that fails gets `status: held` in its properties and in the log, with the reason. It does not go to the wiki.

6. **Wiki.** For each note that passed, add its main points to the matching page in `wiki/topics/` (create a page if none fits, and list it in `wiki/topics-index.md`). Every point carries a `[[note]]` link and a page number.

7. **Optional: related top-journal papers.** If the Scite connector is available: at most three searches per paper on its main topics. Check each hit's editorial notices (retractions), and list the hits in the report. Add nothing to the wiki from them.

8. **Last: the log and the report.** Set each row to `reviewed`, `held` or `failed`. Report: files uploaded, notes written, notes held (with reasons), wiki pages changed, and anything left for me.

## Never

- Edit, move or delete anything in `documents/`.
- Upload a file that already has a source ID in the log.
- Ask about two papers in the same conversation: the review must see only its own paper.
- Put a held note's content into the wiki.
- Run uploads or queries in parallel, or run the steps in the background.
