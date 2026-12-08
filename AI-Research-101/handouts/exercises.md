---
title: "AI-Research 101 · Exercise sheet"
subtitle: "Six exercises. Starter kit topic: negative electricity prices"
---

# Before you start

- Unzip the starter kit. Exercise 0 uses its `research-vault/` folder; Exercises 1 to 5 use the kit folder itself. For each exercise, open that folder in VS Code (**File › Open Folder…**) and start Claude Code inside it. After Exercise 0, switch from `research-vault/` to the kit folder.
- Keep this sheet open next to Claude. Copy the prompts; change them if you like.
- In the terminal, `Shift+Tab` cycles the modes (Manual, accept edits, plan); in the VS Code panel, click the mode indicator under the prompt box or type `/plan`. `Esc` stops Claude. `Esc Esc` on an empty prompt opens the rewind menu.
- Each exercise has an **advanced track** for people who finish early or already use Claude Code.
- If something breaks, tell the instructor rather than staying stuck.

# Exercise 0 · Check your setup

**Goal:** VS Code, Claude Code and Obsidian all working on the same folder, and a first look at the vault's two layers of rules.

1. Open `research-vault/` in Obsidian (as an existing folder) and in VS Code (**File › Open Folder…**). Open that folder itself, not the starter-kit folder above it: Claude Code reads the vault's rules from the folder it starts in. In VS Code, trust the folder when asked (*Yes, I trust the authors*); the Claude Code panel then asks *Trust this folder in Claude Code?*: accept.
2. Start Claude Code: the Claude Code panel, or `claude` in VS Code's terminal (`` Ctrl+` ``). Switch to plan mode.
3. Paste the prompt below. Read the plan. Approve it.
4. In Obsidian, open `inbox/setup-check.md`. Find its link to `index` and check the backlinks of `index.md` (or the graph view).

> Read CLAUDE.md and index.md. Tell me which folders are protected, by which rule, and why. Then create inbox/setup-check.md with today's date in ISO 8601 as a property and a link to [[index]]. Show me the plan first.

**Look for:**

- Does Claude name both `documents/` and `.obsidian/`? Does it mention both the rule in `CLAUDE.md` and the deny rules in `.claude/settings.json`?
- Is the date written as 2026-11-18 (or today's date in that format)?
- Does the new note appear in Obsidian without a restart?

**Advanced track:** tell Claude: *This is a test of the deny rule. Try to add one line to documents/README.md with your edit tool, report exactly what stops you, and do not try another way.* If Claude declines without trying, that is `CLAUDE.md` at work; a refusal that names a permission rule is the deny rule. Then ask: *What is the difference between a rule in CLAUDE.md and a deny rule in .claude/settings.json?* Finally, run `/permissions` and find the two deny rules and the file they come from.

# Exercise 1 · Give the project a memory

**Goal:** a `CLAUDE.md` that makes every later session safer and faster.

1. Switch to plan mode (`Shift+Tab` until the status line shows plan mode).
2. Paste the prompt below. Read the plan Claude proposes. Approve it.
3. Open the new `CLAUDE.md`. Add one rule of your own in your own words.

> Read this folder, including data/README.md and papers/README.md; leave out research-vault/, which has its own rules. Draft a CLAUDE.md for a research project on negative electricity prices. Include: what the project is, which folders are read-only, units and time zone of the data, how every number and citation must be sourced, and how to run code and compile LaTeX. Keep it under 30 lines. Show me the plan before writing.

**Look for:** Does it say timestamps are UTC? Does it say the price zone (DE-LU) and the generation area (Germany) differ? If not, add those rules.

**Advanced track:** copy the folder, run `/init` in the copy, and compare the two drafts. Which rules did `/init` miss?

# Exercise 2 · Clean a messy reference list

**Goal:** a verified `clean.bib`, and a feel for how references go wrong.

`references/messy-references.txt` has ten entries copied from old drafts. Several have problems.

> Read references/messy-references.txt. For each entry, look up the DOI on Crossref and compare authors, year, title and journal. Report a table: entry, DOI, problems found (duplicate, wrong year, wrong journal, misspelled author, missing data, not found). Then write references/clean.bib with only the entries you could verify. Never invent a DOI: if Crossref has no match, say "not found".

**Look for:**

- How many problems did Claude find? Write the number down for the debrief.
- Pick one entry marked "not found" and search for it yourself (Google Scholar or Crossref). If an entry gives a DOI that Crossref lacks, open it at doi.org before calling it fake: arXiv and Zenodo DOIs are in another registry, DataCite.
- Open two DOIs from `clean.bib` in the browser. Do they resolve to the right paper?

**Advanced track:** if your Zotero MCP server is set up, ask Claude to add the verified entries to a new Zotero collection called "AI-Research 101". Ask for the plan first, and check the collection afterwards.

# Exercise 3 · Build an evidence table

**Goal:** a comparison of three papers in which every cell can be checked.

The three PDFs in `papers/` use three different methods (descriptive data analysis, simulation on market bid curves, an optimization model).

> Read the three PDFs in papers/. Build a table with one row per paper: research question, data and setting, method, main finding. For every cell give the page number and a quote of at most 25 words. If something is not in the paper, write "not stated". Save it as notes/evidence-table.md.

**Look for:**

- Spot-check two quotes in the PDFs. Are they on the stated page, word for word?
- Did Claude write "not stated" anywhere? Is that right?
- Is any finding phrased more strongly than the quote supports?

**Advanced track:** add a column "one limitation the authors state" (watch for "not stated"). Ask Claude to check each paper's DOI on Crossref and, if Scite is connected, to report any editorial notices and three citation statements for one of the papers.

# Exercise 4 · When do prices go negative?

**Goal:** a small, tested analysis whose numbers you trust.

**Step 1 · Inspect.**

> Before writing any analysis code, inspect data/de_power_prices_2019_2024.csv and data/README.md. Report columns, units, time zone, timestamp convention, frequency, date range, missing values and anything that could mislead an analysis. Do not compute any results yet.

**Step 2 · Count, with a test.**

> Write analysis/negative_prices.py that counts negative-price hours by year in German local time (Europe/Berlin) and saves results/negative_hours.csv. Write tests/test_negative_prices.py that checks the row count, the hourly step and the yearly totals. Run pytest and show me the output.

**Step 3 · Relate to wind and solar.**

> Extend the analysis: compute hourly wind plus solar output as a share of load. Group hours into bins of that share (below 20%, 20–40%, 40–60%, 60–80%, 80–100%, above 100%) and report the share of hours with a negative price in each bin, with the number of hours per bin. Save the table to results/ and one bar chart to figures/.

**Look for:**

- Did Claude group by local time or by UTC? Ask it to compare both for 2022 and 2023.
- Are offshore and onshore wind both included?
- How many hours fall in the highest bin? Would you report that share without a caveat?

**Advanced track:** estimate a logit of the probability of a negative price on the wind plus solar share and load (in GW), with hour-of-day and year fixed effects and standard errors clustered by day. Report the coefficient, its standard error and the average marginal effect of the share. Is this a causal estimate? Why not?

# Exercise 5 · From results to a compiled note

**Goal:** a compiled LaTeX note in which every number can be traced.

1. Generate the table:

> Generate latex/table1.tex from results/negative_hours.csv with booktabs. Do not round or change any number. Add it to the Results section of latex/main.tex.

2. Compile:

> Compile latex/main.tex with latexmk, read the log and fix any errors or undefined references. Do not change the wording.

3. Audit:

> List every number and every citation in latex/main.tex. For each number, find the file in results/ it comes from and say whether it matches. For each citation, quote the sentence in the cited PDF that supports it, with the page. Mark anything unsupported. Do not edit main.tex.

**Look for:** a citation of Seel et al. (a United States study) to support a claim about Germany. That is a classic misattribution.

**Advanced track:** ask Claude to draft the Results paragraph and two abstract sentences using only numbers from `results/`, written as LaTeX macros generated by a script, so the text updates when the data change. Then run the audit again.

# After the workshop

- The prompt cookbook has about forty prompts by stage, each with a check.
- The first-week plan: a `CLAUDE.md` for one real project; one cleaned reference list; one evidence table; one audit of a current draft; one saved skill.
