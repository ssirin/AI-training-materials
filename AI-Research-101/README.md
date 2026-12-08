# AI-Research 101 · Claude Code with your research tools

A practical introduction to using Claude Code with the tools researchers already use: Obsidian, Feedly, Raindrop, Zotero, Gemini Notebook (formerly NotebookLM), Scite, Consensus, Python and LaTeX. The running example is negative electricity prices in Germany–Luxembourg, 2019–2024.

## Files

| File | What it is |
|---|---|
| [slides/AI-Research-101-talk.pdf](slides/AI-Research-101-talk.pdf) | The talk (51 slides) |
| [handouts/pre-workshop-checklist.pdf](handouts/pre-workshop-checklist.pdf) | What to install first: VS Code, a terminal, Claude Code and Obsidian; Python and LaTeX for Exercises 4 and 5; optional research tools |
| [handouts/exercises.pdf](handouts/exercises.pdf) | Six exercises on the starter kit, from a setup check to a compiled LaTeX note |
| [handouts/prompt-cookbook.pdf](handouts/prompt-cookbook.pdf) | Prompts for each stage of a research project, each with a check |
| [starter-kit/](starter-kit/) | The small research project the exercises use |

Each handout is also in Markdown (`.md`) next to its PDF, which makes the prompts easy to copy.

## Starter kit

- `papers/`: three open-access articles on negative electricity prices
- `data/`: hourly German day-ahead prices, load, solar and wind generation, 2019–2024 (CSV); the README gives units and time zone
- `references/`: a messy reference list to clean
- `latex/`: a short paper skeleton and `refs.bib`
- `research-vault/`: a small Obsidian vault for Exercise 0; its hidden `.claude/` folder holds the deny rules that protect `documents/`
- `skill-examples/`: two Claude Code skills adapted to the starter vault

To get the kit as one file, download [starter-kit.zip](https://github.com/ssirin/AI-training-materials/releases/latest/download/starter-kit.zip). It unzips to a folder named `ai-research-101-starter-kit/`. Then follow the pre-workshop checklist and the exercise sheet.

## Notes

- The handouts were written for a hands-on workshop with an instructor. You can also work through them on your own.
- Slide numbers in the prompt cookbook refer to the full 101-slide workshop deck, which is not in this repository.
- Slides 5, 21, 34 and 35 of the talk show placeholders where screenshots will go.

## Licence

CC BY-NC 4.0 for the material written for the course, with the exceptions listed in the [main README](../README.md#licence). Please credit it as: Selahattin Murat Sirin, *AI-Research 101 · Claude Code with your research tools*, https://github.com/ssirin/AI-training-materials.
