# AI-Research 101 starter kit

A small research project for the workshop exercises. Topic: **negative electricity prices**.

```
starter-kit/
├── papers/        three open-access articles (PDF) + README with references and licences
├── data/          hourly German prices, load, wind and solar, 2019–2024 (CSV) + README
├── references/    messy-references.txt: a reference list that needs cleaning
├── latex/         main.tex (a short paper skeleton) + refs.bib
├── research-vault/  a starter Obsidian vault for Exercise 0: CLAUDE.md, index.md, inbox/,
│                  documents/ (read-only), notes/, wiki/, templates/, .claude/settings.json
└── skill-examples/  two skills from the workshop, adapted to the starter vault
                   (triage-raindrop, ingest-new-docs); README says how to install one
```

## How to start

1. Unzip the kit into a folder you can find again, e.g. `~/ai-research-101/`.
2. Open the folder in VS Code and start Claude Code (the Claude icon, or type `claude` in the terminal inside the folder).
3. Follow `exercises.pdf` from the workshop handouts. Exercise 0 opens `research-vault/` in Obsidian and in VS Code to check your setup. Exercise 1 asks Claude to write the project's `CLAUDE.md`.

`.claude/` inside `research-vault/` is a hidden folder; keep it when you copy the vault, because it holds the deny rules that protect `documents/`.

## Rules for this project

- Do not change files in `papers/` or `data/`. Write new files to `analysis/`, `results/` and `figures/`.
- Every number in the paper must come from a file in `results/`, produced by code in `analysis/`.
- Every citation must be in `refs.bib` with a DOI that resolves.
