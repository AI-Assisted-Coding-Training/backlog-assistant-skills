# Backlog Assistant Skills

A GitHub Copilot plugin marketplace containing the **Backlog Assistant** skill — a lightweight, Markdown- and `gh`-CLI-based workflow for turning requirements into a ready-for-implementation backlog in GitHub Issues and GitHub Projects.

No VS Code extension, no Personal Access Token (PAT), and no Jira/ADO setup required.

## What it does

- **Create & Refine Epics** — interviews you in structured rounds to capture business goals, scope, out-of-scope boundaries, materials, and dependencies.
- **Break Down Epics** — slices an Epic into vertical, INVEST-compliant **Draft Stories** (value statements + dependencies) and links them as native GitHub sub-issues.
- **Create & Refine Stories** — turns Draft Stories into **Refined Stories** with business-friendly acceptance criteria (`AC01`, `AC02`, ...), technical notes, and testing notes.
- **Fetch Tickets** — pulls an existing Ticket (`#N`) or an Epic and all its Stories from GitHub into `.backlog/` as Markdown files.
- **Human-in-the-loop** — shows every ticket and a plain-English summary of the GitHub change, and waits for you to type `approve` before writing anything to GitHub.

## Prerequisites

1. **GitHub CLI (`gh`)** installed and signed in with the `project` permission:
   ```bash
   gh auth login
   gh auth refresh -s project
   ```
2. Write access to your team's GitHub repository and the shared GitHub Project.
3. A `.backlog/config.json` file in your team's repository:
   ```json
   {
     "projectName": "Planning Poker",
     "organisation": "AI-Assisted-Coding-Training",
     "projectNumber": 101
   }
   ```
   *(If it is missing, the skill will ask you for these values and create it for you.)*

## Installation

### VS Code (GitHub Copilot Chat)

1. Open **Settings** (`Cmd+,` on macOS or `Ctrl+,` on Windows/Linux).
2. Search for `chat.plugins.marketplaces`.
3. Add:
   ```text
   AI-Assisted-Coding-Training/backlog-assistant-skills
   ```
4. Open **Chat: Open Customizations** → **Browse** → install **backlog-assistant**.

Alternatively, click **Chat: Open Customizations → Browse → Configure Marketplaces → Add Marketplace** and enter `AI-Assisted-Coding-Training/backlog-assistant-skills`.

### GitHub Copilot App / CLI

```bash
copilot plugin marketplace add AI-Assisted-Coding-Training/backlog-assistant-skills
copilot plugin install backlog-assistant@backlog-assistant-skills
```

Or in the GitHub Copilot App, open **Customize → Plugins**, add the marketplace `AI-Assisted-Coding-Training/backlog-assistant-skills`, and install **backlog-assistant**.

## Usage

Open Copilot Chat in your workspace and type `/backlog-assistant` (or describe what you want to do):

- `/backlog-assistant Create an epic based on transcripts/out/meeting-summary.md`
- `/backlog-assistant Break down epic #4 into stories`
- `/backlog-assistant Refine story #7`
- `/backlog-assistant Fetch epic #4 and its stories`

> **Tip:** Make sure `.backlog/` ticket Markdown files are gitignored (keep `.backlog/config.json` tracked, ignore `.backlog/*.md` and `.backlog/tickets/`). GitHub Issues is the source of truth.
