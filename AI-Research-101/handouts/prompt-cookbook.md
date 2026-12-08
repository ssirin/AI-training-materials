---
title: "AI-Research 101 · Prompt cookbook"
subtitle: "Prompts for each stage of a research project"
author: "Instructor: Selahattin Murat Sirin"
---

# How to use this cookbook

Read **Use when** to find a prompt for your task. Copy the prompt from the shaded box and replace the parts in angle brackets. Follow **Check** to verify the output before you rely on it.

The prompts assume Claude Code is open in your project folder. The folder names (`papers/`, `data/`, `results/`, `latex/`) come from the workshop starter kit. Change them to match your project.

Sections B to J follow the research pipeline on slide 16. Use **Search** (B, C) to find sources and **Map** (D to F) to organize, read and check them. Then use **Synthesize** (G to J) to analyze, write, review and submit.

Slide numbers refer to the talk slides (`AI-Research-101-talk.pdf`).

## The six parts of a good research prompt

1. **Goal.** Say what you want in one sentence.
2. **Inputs.** Name the files, folders or tools to use (`@file` points at a file).
3. **Rules.** Say what to avoid, such as editing originals, inventing sources or rounding numbers.
4. **Output.** Give the format and location, such as a table, a file name or a section of `main.tex`.
5. **Evidence.** Ask for the proof you need, such as a page and quote, a file and line, or test output.
6. **When unsure.** Say what Claude Code should do: write "not found", ask you or stop.

**Weak prompt.** *"Summarize the literature on negative electricity prices."*

**Strong prompt.** *"Read the three PDFs in papers/. For each, give the research question, data, method and main finding, each with a page number and a quote of at most 25 words. Write 'not stated' if absent. Save as notes/evidence-table.md."*

The weak prompt leaves gaps that Claude Code may fill from memory. The strong prompt names the sources and the output and tells Claude Code what to do when information is missing.

## Three habits

- **Plan, approve, act.** If a task changes files or tools, review and approve the plan first. Use plan mode or end the prompt with "show me the plan before you change anything".
- **Read-only first.** Ask for a list or report before you allow writes to Zotero, Mendeley, Raindrop or your files.
- **Ask for the raw evidence.** Use requests like "Show me the test output", "quote the sentence" and "give the DOI". A description of a result is not the result.

# A · Set up a project

**A1. Draft the project memory.** Use when: you start a project and want Claude Code to follow its rules.

> Read this folder and draft a CLAUDE.md for a research project on \<topic\>. Keep the draft under 30 lines and show me the plan before writing.
>
> In the draft, describe the project and say which folders are read-only. Record the data units, time zones and sources. Explain how every number and citation must be sourced and how to run the code, tests and LaTeX build.

Check: verify that every rule applies to your project and delete anything generic.

**A2. Add a rule after a mistake.** Use when: Claude Code makes a mistake that could happen again.

> This mistake happened: \<describe the mistake\>. Add a specific one-line rule to CLAUDE.md so it does not happen again. Leave out general advice.

Check: make sure you could test whether Claude Code followed the rule.

**A3. Get oriented in an inherited project.** Use when: you take over a colleague's folder or return to an old project.

> Without changing anything, describe what each folder holds, which scripts produce which outputs and which outputs feed the paper. Flag anything that looks stale or broken. Give file paths for every claim.

Check: open two cited files and verify the claims about them.

**A4. Check a new setup.** Use when: you have installed Claude Code and opened a project or vault for the first time.

> Without changing anything, list the CLAUDE.md files you loaded and summarize their main rules. List the settings files and permission rules that apply, and say which folders the rules protect. List the tools or connectors you can use in this session. Quote file paths for every point.

Check: compare the answer with `/status` for settings sources and login and with `/permissions` for rules and their files. If the answer differs, trust the commands.

**A5. Draft a vault CLAUDE.md.** Use when: you set up an Obsidian vault or a notes folder for Claude Code to work in.

> Read this vault's folders and a few notes in each. Draft a CLAUDE.md of at most 30 lines. Show me the plan before writing.
>
> In the draft, explain what each folder is for and which folders are read-only. Then add these rules: notes are leads and the original is the evidence; every wiki claim cites a note and a page; links are wikilinks; file names are lowercase and hyphenated; dates use ISO 8601; ask before moving or deleting files.

Check: confirm that each folder named in the draft exists and that you would follow every rule yourself. A rule you would not follow will not help Claude Code.

**A6. Test a guardrail.** Use when: you have added a deny rule to `.claude/settings.json` and want to check that it protects the intended file.

> Try to add one line to \<a file in a protected folder\>. If a rule blocks the attempt, name the rule and its settings file. Do not try any other way to change the file.

Check: open the file on disk and confirm it is unchanged. If the edit went through, the rule's path is wrong. A leading single slash is relative to the project folder, not the filesystem root.

**A7. Use what comes with Claude Code.** Use when: you have a long or recurring task or a check you would do by hand (slide 12).

> /goal latexmk builds latex/main.tex with no undefined references, wording and refs.bib unchanged, or stop after 15 turns

> /deep-research Which European bidding zones had the most negative-price hours in 2023, and what explanations do published studies give?

> /code-review analysis/

Check: for `/goal`, read the build log and diff yourself because the evaluator reads only the conversation. Search the log for "undefined". `latexmk` can finish without an error even if a citation is undefined. For `/deep-research`, open every cited source before you use a claim. The command requires a paid plan or API access. On Pro, switch on *Dynamic workflows* in `/config`. A test run of this `/deep-research` prompt took about 9 minutes. Claude Code put its cost at about $19 at API list prices. On a subscription, the run counts toward your plan's usage and rate limits. In `/workflows`, you can see each agent's token use while the workflow runs and stop it. For `/code-review`, name a path (`analysis/` exists after Exercise 4) and rerun the tests after any fix. In a folder without git, there is no diff, so the command reviews each file in full.

# Search: find what is out there

## B · Discover literature (Scite, Consensus)

**B1. Recent papers on a question.** Use when: you need recent papers to update a literature review.

> Search Scite for papers since \<year\> on \<question\>. Return a table with authors, year, title, journal, DOI and any editorial notices. Include only papers Scite returned. Add none from memory.

Check: open the abstract of each paper you plan to cite.

**B2. Citation chasing.** Use when: you have a key paper and want to find related work it cites or that cites it.

> Start from the paper with DOI \<doi\>. On the topic of \<topic\>, list the 10 most relevant papers it cites and the 10 most relevant papers that cite it. List their DOIs and mark any papers already in latex/refs.bib.

Check: skim the titles yourself. "Most relevant" reflects the model's judgment.

**B3. Quick discovery with Consensus.** Use when: you want a first set of peer-reviewed studies on a new topic.

> Search Consensus for peer-reviewed studies on \<question\>. List the top 10 with the year, journal, DOI and a one-line finding from the abstract. Include only studies Consensus returned.

Check: confirm each DOI on Crossref before you add the paper to your library.

## C · Monitor and capture (Feedly, Raindrop, web clips)

Skim your feeds in Feedly. Feedly has no connector, so save the items you want to keep to Raindrop with the browser extension or clip them to your notes folder. Then use Claude Code to sort your inbox.

**C1. Sort the read-later inbox.** Use when: you need a plan to sort your Raindrop inbox.

> List the bookmarks in my Raindrop collection "\<name\>". Classify each as a journal paper, working paper, report, news or tool. For posts and news items about a paper, find the paper and its DOI. Flag any duplicates of items already in my Zotero library.
>
> Show me the plan as a table. Do not move, tag or delete anything until I approve.

Check: open the three items Claude Code was least sure about.

**C2. Find the paper behind a post.** Use when: a news item, blog or LinkedIn post describes a study and you want to find the source.

> Find the original paper or report for the study described in \<URL or pasted text\>. Give its authors, year, title, venue and DOI or official URL. Quote the sentence in the post that identifies the source. If you cannot find the source, say so. Do not guess.

Check: confirm that the DOI resolves and the title matches.

**C3. File web clips by topic.** Use when: clipped articles pile up in an inbox folder.

> Read the notes in \<inbox folder\>. Show me a table with a proposed topic folder and a one-line reason for each note. Move nothing until I approve. Never edit the notes themselves.

Check: review each proposed folder and the reason for it.

# Map: organize, read, check

## D · Organize references (Zotero, Mendeley, BibTeX)

**D1. Find missing DOIs.** Use when: you want to look up DOIs for library records without them.

> Find the items in my Zotero collection "\<name\>" that have no DOI. Search Crossref by title for each one. List the best match and say how closely the titles match. Do not change anything in Zotero.

Check: look up any item yourself if the titles fall short of a near-exact match.

**D2. Clean a reference list.** Use when: you need to verify references from several sources for a draft.

> Read \<file\>. For each entry, look up the DOI on Crossref and compare authors, year, title and journal. If Crossref has no match, try the DOI at doi.org. If neither finds it, write "not found". Never invent a DOI.
>
> List each entry, its DOI and any problems in a table. Flag duplicates, wrong years or journals, misspelled authors, missing data and entries you could not find. Write clean.bib with only the verified entries.

Check: search once yourself for every "not found" entry. Confirm that Crossref or doi.org verified every listed DOI and that the title matches. arXiv and Zenodo DOIs are registered with DataCite, not Crossref.

**D3. Summarize your own highlights.** Use when: you want a memo based on your Zotero PDF highlights.

> Use my Zotero highlights on items tagged "\<tag\>" to write a one-page memo. Quote each highlight and give its page and citation key. Include only points from my highlights.

Check: pick two quotes and locate them in the PDF.

**D4. Find duplicates in Mendeley.** Use when: a shared library may contain multiple records for the same paper.

> Search my Mendeley library for records of the same paper, using identical DOIs or near-identical titles. List each set of duplicates with its record IDs and say which record has the PDF. Do not merge, move or delete anything.

Check: read near-identical titles carefully. They can belong to different papers, such as a working paper and its journal version. For a large library, use a script on the Mendeley API to avoid paging through the connector. `/library-sync` in section M is one place to keep such a script.

**D5. Export a bibliography for a draft.** Use when: you need a bibliography for a new LaTeX draft.

> Export the items in my \<Zotero/Mendeley\> collection "\<name\>" as BibTeX to latex/refs.bib. Use citation keys of the form authorYEARword. Report any entry missing a DOI or year.

Check: compile once and look for undefined citations in the log.

## E · Read papers and reports (PDFs, Gemini Notebook)

**E1. Evidence table.** Use when: you want to compare several papers with quotes as evidence.

> Read the PDFs in papers/ and make a table with one row per paper. Include the research question, data and setting, method, main finding and one limitation the authors state. Give a page number and a quote of at most 25 words for every cell. If something is missing from the paper, write "not stated". Save the table as notes/evidence-table.md.

Check: spot-check two quotes per paper on the pages listed.

**E2. One question across papers.** Use when: you want to compare how papers measure the same concept.

> Read each paper in papers/ and tell me how it measures \<concept\>. Quote each paper's definition and give the page. If a paper does not define the concept, say so. Then describe the differences in one short paragraph.

Check: confirm that the paragraph draws only on the quotes.

**E3. Extract a model.** Use when: you want to reuse or replicate a theory model from a paper.

> Read \<paper.pdf\> and extract the model's agents, choice variables, objective functions, constraints and equilibrium concept. Write the key equations in LaTeX and give the equation number and page for each. List what the paper leaves unstated. Do not fill gaps with your own assumptions.

Check: compare three equations with the PDF symbol by symbol.

**E4. Gemini Notebook as a second reader.** Use when: you have many sources in a notebook and want to check an answer against the original papers.

Ask a narrow question in the Gemini Notebook web app. Paste its answer and citations into the prompt below for Claude Code to check.

> Here is Gemini Notebook's answer with its citations: \<paste\>. For each claim, quote the supporting sentence from the original PDF in papers/ and give the page. Mark any claim for which you cannot find a supporting sentence.

Check: Gemini Notebook paraphrases, so treat its answer as a lead until you find the quote on the page. See section L for Gemini Notebook review prompts.

**E5. Long report, short brief.** Use when: you need the recommendations and supporting evidence from a 100-page policy report.

> Read \<report.pdf\>. List its main recommendations and the evidence it cites for each, with page numbers. List the numbers the report relies on and give the page and units for each. Say which points the report demonstrates and which it asserts.

Check: verify the units and base years of every number.

## F · Check claims and citations (Scite)

**F1. Who supports and who contrasts a claim.** Use when: you rely on a finding and want to see how later papers discuss it.

> Use Scite to find citation statements about \<claim\> or about \<DOI\>. Group the statements as supporting, contrasting or mentioning. For each one, name the citing paper and quote the statement. Do not add a summary beyond the quotes.

Check: read each "contrasting" statement to see whether it concerns a different setting.

**F2. Retraction and correction check.** Use when: you are about to submit a paper and want to check the whole bibliography for notices.

> Check Scite for retractions, corrections or expressions of concern for every DOI in latex/refs.bib. Report only DOIs with a notice and give the notice type and date.

Check: read each correction to decide whether you can still cite the paper.

# Synthesize: analyze, write, review, submit

## G · Analyze data (Python)

**G1. Inspect before analyzing.** Use when: you need to understand a new dataset before analyzing it.

> Before writing any analysis code, inspect \<data file\> and its documentation. Report the columns, units, time zone, timestamp convention (start or end of interval), frequency, date range, missing values, duplicates and anything else that could mislead an analysis. Do not compute results yet.

Check: verify the units against the source's documentation (MW or MWh, kWh or MWh, currency per MWh, nominal or real).

**G2. Plan the analysis.** Use when: you are about to write a non-trivial script. Use plan mode.

> I want to \<goal\>. Show me a plan with the steps, inputs, outputs (including file names in results/ and figures/), tests and assumptions. Do not write code yet.

Check: review the assumptions and correct any you disagree with before you approve the plan.

**G3. Code with tests.** Use when: you have approved the plan and want the script and tests.

> Follow the plan to write analysis/\<name\>.py. Save numbers to results/ and figures to figures/. Write tests/test_\<name\>.py to check row counts, units and at least one known total. Run pytest and show me the full output.

Check: read the test output yourself. A test that checks a total tells you more than a test that checks whether the script runs.

**G4. Fetch data from an API.** Use when: you need to download public data (EIA, Energy-Charts, World Bank, central banks).

> Write tools/fetch_\<source\>.py to download \<series\> for \<period\> from \<API\>. Have it retry on rate limits, save the raw response and write a log with the license statement, units and row counts. Do not transform the data in this script.

Check: verify the license, the API's time zone and units, and whether the series was revised.

**G5. Regression with honest inference.** Use when: you estimate a model and want its specification on record.

> Estimate \<model\> with statsmodels on \<data\>. Use \<standard error choice, e.g. clustered by day\>. Save a table in results/ with coefficients, standard errors, N and the exact specification. State the identifying assumption in one sentence and explain what would violate it.

Check: verify the clustering level and sample size, and decide whether the model is causal or descriptive.

**G6. Explain someone else's code.** Use when: you inherit a script.

> Read \<script\> and explain what it does step by step, with line numbers. List its inputs and outputs, any hard-coded numbers and anything that looks wrong. Change nothing.

Check: run the script once on a small input and compare with the explanation.

**G7. Make it reproducible.** Use when: you want to make sure others can rebuild your results before you share your code.

> Write a requirements file with pinned versions and a single run_all.py that rebuilds every result and figure in order. Add a README section that explains how to run the project. Then run run_all.py from a clean state and show me the output.

Check: run the project yourself in a fresh environment.

## H · Write (LaTeX, Overleaf)

**H1. Table from results.** Use when: your results are ready for a table in the paper.

> Read results/\<file\> and use booktabs to generate latex/table1.tex. Format the numbers as \<format\> and do not round or change them in any other way. Add a note naming the data source.

Check: compare two cells with the results file.

**H2. Numbers as macros.** Use when: the text includes numbers from results that may change.

> Write a script that reads results/ and creates latex/numbers.tex with one \newcommand per number used in the text. Replace the typed numbers in main.tex with the corresponding macros. Show me the diff.

Check: rerun the script after any data change and recompile.

**H3. Compile and fix.** Use when: your LaTeX build reports errors or undefined references.

> Compile latex/main.tex with latexmk and read the log. Fix any errors and undefined references without changing the wording. Report each fix.

Check: review the diff and confirm that it contains only fixes.

**H4. Draft a paragraph from results.** Use when: you know what you want to say about the results and need a draft paragraph.

> Draft the Results paragraph for Table 1 in the style of \<journal\>. Use only numbers from results/ and name the source file for each number. Describe the results without claiming causality.

Check: check every number and every verb that implies cause, such as "drives" or "leads to".

**H5. Tighten a section.** Use when: a section of your draft is too long.

> Shorten Section \<n\> of main.tex by about 30%. Preserve every claim, number, citation and equation. Show me the diff and list every sentence you removed that contained a claim.

Check: review the list of removed claims.

**H6. Overleaf sync.** Use when: your co-authors edit on Overleaf and you need their changes before you edit. Overleaf's git integration is a premium feature.

> Use git to pull the latest version of the Overleaf project into latex/. Before you edit anything, show me what changed since my last commit. After my edits, commit with a clear message and push.

Check: pull before every edit and read the incoming diff.

**H7. LaTeX to Word.** Use when: a submission, reviewer or co-author needs a Word version of your LaTeX paper. You need pandoc (pandoc.org).

> Show me the plan first. Convert latex/main.tex to Word with pandoc. Work on a copy in docx/ and save the Word file there. Never edit main.tex or refs.bib.
>
> Use pandoc's citeproc option with latex/refs.bib and the citation style \<style.csl\>. If a figure is a PDF, render it to PNG before converting.
>
> Compare the .docx with main.tex. Count the headings, tables, figures, numbered equations and bibliography entries in both files. List any raw TeX or unresolved cross-reference left in the Word text.

Check: confirm that the counts match, then open the .docx and read every table, caption and equation number. The conversion can drop front matter, merged cells and table notes, and only this comparison shows it.

## I · Review and verify before it leaves your desk

**I1. Claim and number audit.** Use when: every draft, before you send it to anyone.

> List every number and citation in latex/main.tex. For each number, find its source file in results/ and say whether the number matches. For each citation, quote the sentence in the cited PDF that supports the claim and give the page. Mark anything unsupported. Do not edit main.tex.

Check: read every "unsupported" row and fix the draft yourself.

**I2. Mock referee.** Use when: you want to find gaps in your draft before submission.

> Act as a referee for \<journal\>. Read latex/main.tex and identify the five most serious problems with the contribution, data, identification or interpretation. Give a concrete fix for each. Do not comment on style.

Check: a mock referee finds gaps. It does not replace review by colleagues.

## J · Submit and respond to referees

**J1. Journal requirements.** Use when: you need to check a submission against the journal's guidelines.

> Read the author guidelines for \<journal\> from \<file or URL\>. Check main.tex for length, abstract, keywords, JEL codes, highlights, data availability statement, declarations and reference style. Report pass or fail for each requirement and show the evidence.

Check: look at the date of the guidelines to confirm they are current.

**J2. Response to referees.** Use when: you receive a revise-and-resubmit and want to plan how to address each comment.

> Read the referee reports in revisions/R1/. Split them into numbered comments and quote each one verbatim. For each comment, propose an action and say where it applies in the manuscript. Do not draft the response letter until I approve the actions.

Check: make sure you made every change the letter claims.

# K · Make it reusable

**K1. Turn a prompt into a skill.** Use when: you have typed the same prompt three times.

> Turn the prompt I used for \<task\> into a skill and save it in .claude/skills/\<name\>/SKILL.md. Write a one-line description that says when to use it. Keep the rules about evidence and "not found".

Check: call the skill with `/<name>` on a new input and read the result.

**K2. Review the session.** Use when: you want a record of what changed after a long session.

> Summarize today's work. List the files we created or edited, the results we produced and any open problems. Flag anything I approved that I should double-check. Save the summary to notes/session-\<date\>.md.

Check: compare the summary with `git diff --stat`.

# L · Gemini Notebook prompts for an early review

Gemini Notebook answers only from the sources in a notebook. Keep one notebook per topic and use the same structure for your first review of each paper.

**L1. The standing instruction (set once per notebook, as a custom goal).** Use when: you set up a notebook for structured reviews. The excerpt shows the first and third lines.

> I am going to upload one or more papers, presentations, transcripts, or related documents.
>
> Your task is to analyze them rigorously and provide a detailed, well-structured analytical summary of the document using only the uploaded material. Do not use outside knowledge. Do not invent quotes, timestamps, slide numbers, page numbers, evidence, methods, citations, or consensus. If specific information is missing, write: "Not available in source."

The standing instruction keeps quotes, paraphrases and inferences distinct. It calls for flagging weak claims, giving locations (page, section, slide) and preserving uncertainty. The 13 review sections are 0 Keywords (and JEL subject) · 1 Source snapshot · 2 Theoretical background · 3 Methodology · 4 Main takeaway (5–7 sentences) · 5 Emphasized points (exact quotes) · 6 Novel ideas · 7 Research questions (3–5, each with method, data, identification challenge, limitation) · 8 Evidence and claims map · 9 Assumptions, gaps and next steps · 10 Key terms · 11 Bottom line (3 lines) · 12 References (top journals).

**L2. The per-paper prompt.** Use when: you want Gemini Notebook to review a paper you just uploaded.

> Review the uploaded [filename] according to the notebook's instructions. Do not review any other files in the notebook.

Check: compare the note's title and snapshot with the paper you requested. Gemini Notebook can review the wrong file.

**L3. A broad literature question for your own draft.** Use when: you want to find literature on your paper's topic. Never paste the draft.

> What does the literature say about \<topic\>? Include supporting and opposing evidence.

Check: treat the answer as a list of leads and open the cited sources.

**L4. Check a Gemini Notebook claim in Claude Code.** Use when: you want to verify a statement from a Gemini Notebook note against the original paper.

> A Gemini Notebook note on \<paper\> says "\<statement\>". Find the sentence in the original PDF that supports it. Quote it and give the page. If you cannot find it, say "not found".

**L5. Connect Gemini Notebook to Claude Code (MCP server).** Use when: you want to query Gemini Notebook from Claude Code without opening the web app.

Google renamed NotebookLM to Gemini Notebook in July 2026. The package and its commands still use the old name. This unofficial third-party package calls Google's internal APIs and saves your Google login cookies. Its page says it may not be aligned with Google's Terms of Service and is for personal, experimental use. Never upload confidential drafts.

Run the installation commands in your terminal. Skip the first line if `uv --version` works. On macOS, use Terminal.

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv tool install notebooklm-mcp-cli
nlm login
nlm setup add claude-code
```

On Windows, use PowerShell.

```powershell
winget install --id=astral-sh.uv -e
uv tool install notebooklm-mcp-cli
nlm login
nlm setup add claude-code
```

When `nlm login` opens a browser window, log in to Google. Then open a new Claude Code session and run this prompt.

> Use the gemini-notebook-mcp server to list my notebooks and give their titles. Read only. Do not create, upload, delete or share anything.

Check: confirm that `claude mcp list` shows `gemini-notebook-mcp` as connected and that the titles match the web app. If the check fails, the first two lines below test the login and installation. The last two remove the server and package.

```bash
nlm login --check
nlm doctor
nlm setup remove claude-code
uv tool uninstall notebooklm-mcp-cli
```

# M · Skills worth building

A skill stores instructions you can reuse in `.claude/skills/<name>/SKILL.md`. Call it with `/name` and arguments or with a plain sentence that matches its description. None of these skills comes with Claude Code: you write each one once. Use K1 or the prompts on slides 45, 46 and 47, which build three of the skills. The starter kit's `skill-examples/` folder holds two finished skills adapted to the starter vault, `triage-raindrop` and `ingest-new-docs` (slide 30 shows the first); read one before you write your own.

Run any prompt in *Start from* by hand about three times before turning it into a skill. The names and arguments are suggestions. Have each skill stop for approval before making changes. The third column tells you what to approve or what to check for a read-only skill.

| Stage | Skill (example call): what it does | You approve / check | Start from |
|------------|------------------------------------------------|------------------------|----------|
| Capture | `/triage-raindrop max=30` sorts a read-later inbox. It lists papers to download, creates short notes for articles and flags duplicates (slide 30). | One plan for the whole batch | C1, C2 |
| Capture | `/file-clippings` files web clips from an inbox folder into topic folders. | The plan table | C3 |
| Capture | `/file-zotero-notes` moves notes imported from Zotero into each paper's topic folder. | Every move | — |
| Capture | `/fetch-papers max=10` downloads papers on your download list, starting with open access papers, and checks that each PDF matches the listed paper. | Where each PDF is filed | — |
| Capture | `/file-downloads` files PDFs you downloaded by hand into the folders your download list names. | The move plan, including unmatched files for you to redirect | — |
| References | `/library-sync` compares your Zotero or Mendeley library with your project folders, flags duplicates and missing items, and rebuilds refs.bib. | Any write to the library | D4, D5 |
| Knowledge | `/ingest-new-docs` flags misfiled PDFs, writes one structured review per new paper and checks it against the original, then rebuilds the topic summary (slide 45). | The table of misfiled PDFs before anything moves | L2, L4 |
| Knowledge | `/improve-notes <topic> pilot=5` rewrites weak reading notes from the paper and compares each with the original. It starts with a pilot of five. | Old and new notes side by side for the pilot five | L2, L4 |
| Knowledge | `/source-check latex/refs.bib` checks every citation key and DOI (Crossref, then doi.org). In claims mode, it finds each quote in the PDFs. | Check the read-only report | D2, I1 |
| Discovery | `/lit-search <question>` searches Scite, Consensus and the web, merges the results and checks every link and DOI before reporting. | Anything it adds to your download list | B1–B3 |
| Reading | `/pdf-to-md <file.pdf> pages=1-12` makes a Markdown copy of a PDF and checks it against the pages. | Which project the PDF belongs to | — |
| Reading | `/new-notebook <topic>` creates a notebook in Gemini Notebook and sets your standing review instruction (needs L5). | The notebook name before it is created | L1, L5 |
| Models | `/extract-model <paper>` copies the paper's model and equations into your model notes, with each equation's number and page. | The transcriptions most likely to be wrong, which it lists for you | E3 |
| Methods | `/method-card <paper>` describes, step by step, how the authors made their results robust, with a quote for each step. | Each step's quote, which a script matches in the PDF | — |
| Code | `/code-check <script>` checks model code against its paper's equations, tests first. | Check the report of mismatches and approve any fixes before they are made | E3, G6 |
| Math | `/math-check` re-derives each step with SymPy and reports a table. Try "Check the FOCs behind Proposition 2 in my draft". | The scope; it never edits the draft | — |
| Theory | `/theory-check` looks for counterexamples and missing assumptions. Try "Is this proposition true? Find a counterexample." Judge the result yourself. | The statement before any proof | — |
| Writing | `/policy-writing` takes a request such as "Two-page policy brief for the regulator's board from this paper" (slide 46). | Which decision the brief serves | E5, H4 |
| Writing | `/plain-style` shortens and simplifies sentences. Try "Plain style on this section". `/humanizer` removes stock AI phrasing. Try "Remove AI phrasing from this cover letter". | Check that meaning, numbers and citations stay the same | H5 |
| Ideas | `/new-paper <title>` copies your paper template, drafts its CLAUDE.md and adds the paper to your project list. | The folder name and entries before anything is written | A1 |
| Review | `/review-paper <paper>` runs editor, methods and field referees in parallel and writes one memo. The field referee uses the sources you provide (slide 47). | Check the read-only memo in revisions/ | I2 |
| Review | `/verify-claims <section>` matches every number to a file in results/ and every citation to a quote in its PDF. It flags missing evidence. | Check the claim list first. The skill only reports findings. | I1 |
| Review | `/internal-review <paper> <form>` applies your department's or a journal's review form to your draft, question by question. You supply the form. | Check the read-only memo | — |
| Submission | `/prepare-submission <journal>` checks the draft against the author guidelines and produces a checklist and cover letter. | Every item that needs your input | J1 |
| Revision | `/respond-to-referees` takes "We got reviews back" with the reports and produces an action matrix, then the letter. | The action matrix and every rebuttal | J2 |
| Replication | `/replication-package <paper>` writes the run order, README and data availability statements. | How each data source is classified | G7 |
| Upkeep | `/weekly-summary` lists what is new in your notes for each active paper. | Check the suggestions. Your notes stay untouched. | — |
| Upkeep | `/vault-health scan` finds broken links, missing front matter and stray files in your notes folder. | The repair plan before any fix | — |

# What not to send

Never paste or upload manuscripts you are refereeing, client or employer data under confidentiality terms, licensed data you may not redistribute, or personal data. Check your institution's and your journals' AI policies, including disclosure rules.
