---
title: "AI-Research 101 · Before the workshop"
subtitle: "At least two days before the session"
---

The workshop is hands-on. Please complete this list on the laptop you will bring. If a step fails, email the instructor with a screenshot before the day.

# 1 · VS Code, terminal, Claude Code and Obsidian (required)

Install these before the day. Part 0 of the workshop checks and fixes your setup; it is not long enough to install everything from scratch.

**Account.** Claude Code needs a Pro, Max, Ultra, Team or Enterprise plan, or a Claude Console account. The free claude.ai plan does not include Claude Code.

**System.** Claude Code supports macOS 13.0 or later and Windows 10 1809 or later (64-bit).

| Step | macOS | Windows |
|---|---|---|
| **VS Code** (code.visualstudio.com) | Open the `.dmg`, drag the app to Applications. Then `Cmd+Shift+P`, type `shell command`, run *Install 'code' … in PATH*. | Run the **User setup** (no administrator rights). Keep **Add to PATH** ticked on *Select Additional Tasks*. |
| **Terminal** | Terminal: press `Cmd+Space`, type *Terminal* (zsh is the default shell). | PowerShell: open the Start menu, type *Windows PowerShell* (built in). Git for Windows is optional; with it Claude Code can use Bash. |
| **Claude Code** | The install command below, in Terminal. | The install command below, in PowerShell (no administrator rights needed). |
| **Obsidian** (obsidian.md/download) | The `.dmg`. | The `.exe` installer. |

**Claude Code install commands.**

macOS (Terminal):

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Windows (PowerShell):

```powershell
irm https://claude.ai/install.ps1 | iex
```

Windows (Command Prompt, if you use it instead of PowerShell):

```
curl -fsSL https://claude.ai/install.cmd -o install.cmd
install.cmd
del install.cmd
```

**Extensions.** In VS Code open the Extensions view (`Cmd+Shift+X` on macOS, `Ctrl+Shift+X` on Windows) and install these four. Check the publisher before you click **Install**.

| Extension | ID | Publisher |
|---|---|---|
| Claude Code for VS Code | `anthropic.claude-code` | Anthropic |
| Python | `ms-python.python` | Microsoft |
| Jupyter | `ms-toolsai.jupyter` | Microsoft |
| LaTeX Workshop | `James-Yu.latex-workshop` | James Yu |

The Claude Code extension needs VS Code 1.94.0 or later. It does not put `claude` on your PATH, so install the command-line version as well (the table above).

**Test, in a new terminal window:**

1. `claude --version` prints a version number. If the command is not found, open a new terminal; if it still fails, run `claude doctor` and bring the output.
2. `code --version` prints a version number.
3. Unzip the starter kit (section 4), `cd` into `research-vault/` and run `claude`. A browser window opens to log in. Then type: *What files are in this folder?* You should get a list of the vault's files.
4. Open `research-vault/` in Obsidian as an existing folder. You should see `index.md`.

**If a step fails**

| Problem | Fix |
|---|---|
| `command not found: claude` or `'claude' is not recognized` | Open a new terminal. Still missing: add `~/.local/bin` (macOS) or `%USERPROFILE%\.local\bin` (Windows) to the PATH. |
| `irm` is not recognized, or `&&` is not a valid separator | Wrong shell: `irm` is for PowerShell; Command Prompt has its own install line (above). |
| `code` is not found | macOS: run the *Shell Command* step again. Windows: rerun the installer with **Add to PATH** ticked. |
| Windows: Claude Code requires Git for Windows or PowerShell | Install a shell (Git for Windows, or use PowerShell). Git installed but not found: set `CLAUDE_CODE_GIT_BASH_PATH` in Claude Code's settings. |
| Login fails | In Claude Code type `/status`: an `ANTHROPIC_API_KEY` may be active. Type `/login` and use your claude.ai account. |
| Vault files missing or odd in OneDrive | Mark the folder *Always keep on this device*. |

If a step still fails, email the instructor with a screenshot of the error.

# 2 · Python and LaTeX (required for Exercises 4 and 5)

- **Python 3.10 or later** with `pandas`, `matplotlib`, `statsmodels` and `pytest`. Test: `python -c "import pandas, matplotlib, statsmodels, pytest"` prints nothing.
- **LaTeX.** A local TeX distribution (MacTeX, MiKTeX or TeX Live) with `latexmk`. If you cannot install one, you can do Exercise 5 in Overleaf instead.
- **pandoc (optional).** Converts LaTeX to Word (Part 5); no exercise needs it. Use the package installer from <https://pandoc.org/installing.html>, or one command:
  - macOS: `brew install pandoc`
  - Windows:

    ```
    winget install --source winget --exact --id JohnMacFarlane.Pandoc
    ```

  - Test: `pandoc --version` prints the version.
- Claude Code can install missing Python packages for you during the workshop, but a working setup saves time.

# 3 · Research tools (optional, for the advanced tracks)

Connect only the tools you already use. None is required.

| Tool | What to do |
|---|---|
| Zotero | Install the current Zotero from zotero.org/download (Zotero 10 on 18 November 2026). A Zotero MCP server lets Claude read your library; ask the instructor if you want help setting one up. |
| Mendeley, Raindrop, Scite, Consensus | If you use them, connect them as connectors in claude.ai (claude.ai/customize/connectors); check that each one appears in your connector list. They appear in Claude Code when you log in with your claude.ai account (not with an API key). |
| Gemini Notebook | Use the web app. The consumer app has no public API (an API exists only for NotebookLM Enterprise on Google Cloud, in preview). |
| Feedly | Nothing to install. Keep using it as your reading feed. |
| `/deep-research` (built into Claude Code) | Nothing to install. It needs a paid plan; on Pro, turn on *Dynamic workflows* in `/config`. |

Test a connector: in Claude Code, type `/mcp`. Connected tools are listed there.

# 4 · Starter kit (required)

- Download `starter-kit.zip` from the workshop folder and unzip it somewhere you can find it, for example `Documents/ai-research-101/`. On Windows, right-click the zip and choose **Extract All…**; do not open files from inside the zip.
- It contains three open-access papers, one public dataset, a messy reference list, a LaTeX skeleton and `research-vault/`, a small Obsidian vault for Exercise 0. Nothing in it is confidential.

# 5 · On the day

- Bring your laptop charged, with the charger.
- Do not bring confidential material to work on: no manuscripts you are refereeing, no client data.
