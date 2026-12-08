# Skill examples

Two skills from the workshop, adapted to the starter vault. They are examples, not installed: Claude Code only loads a skill from a `.claude/skills/` folder.

| Skill | What it does | Needs |
|---|---|---|
| `triage-raindrop/` | Sorts a Raindrop collection: papers to `inbox/download-list.md`, articles to short notes in `inbox/`, processed bookmarks deleted after one approval | The Raindrop connector (claude.ai login) |
| `ingest-new-docs/` | Uploads new PDFs from `documents/` to Gemini Notebook, saves one review per paper in `notes/`, checks each review against the PDF, then updates `wiki/topics/` | The `nlm` command-line tool and a Google login |

## Install one

1. Read its `SKILL.md` first, and change the folder names if your vault is laid out differently.
2. Copy the skill's folder into your vault's `.claude/skills/`, for example `research-vault/.claude/skills/triage-raindrop/`.
3. Start a new Claude Code session in the vault and type `/triage-raindrop max=10`, or describe the job in a sentence.

`triage-raindrop` stops for your approval before it writes or deletes anything. `ingest-new-docs` has no approval step: it never touches `documents/`, but it uploads files and writes notes and wiki pages as it goes. Run each one on a small batch first (one or two PDFs, `max=10` bookmarks), and read what it did.
