---
title: "backfill: keep every Claude Code and Codex session in your project"
description: "Free, open-source command-line tool that saves every Claude Code and Codex session in the project itself, so you can search it, continue it and keep what it taught you. Nothing leaves your machine."
url: "/backfill/"
htmlTitle: "backfill: save every Claude Code and Codex session | Dausuva"
companyHeader: true
translationKey: "backfill"
software: {"name": "backfill", "category": "DeveloperApplication", "operatingSystem": "macOS, Linux, Windows", "version": "0.4.0", "license": "https://www.apache.org/licenses/LICENSE-2.0", "downloadUrl": "https://pypi.org/project/backfill/", "installUrl": "https://pypi.org/project/backfill/", "codeRepository": "https://github.com/focsd/backfill", "price": "0"}
faq: [{"q": "What is backfill?", "a": "A free command-line tool that saves every Claude Code and Codex session of a project into that project's own folder (.claude-logs/ or .codex-logs/), as a readable history, a raw transcript and a summary of each turn."}, {"q": "Does it send my sessions anywhere?", "a": "No. backfill needs no account, has no telemetry and makes no network connections. The one exception is a local Ollama server on your own computer, if you choose to set one up. Secrets are stripped from the logs by default, and the log folders ignore themselves in git."}, {"q": "Can it break or slow down my agent sessions?", "a": "No. Its hooks always exit successfully and write any problem to a log file instead of interrupting the session. backfill uninstall removes the hooks and leaves your logs in place."}, {"q": "How do I continue yesterday's work in a new session?", "a": "Run backfill digest and paste the result into the new session, or run backfill handoff to have the agent write a handoff note from the git state, commits and sessions. backfill search and backfill show find anything older."}, {"q": "Which agents, systems and Python versions does it support?", "a": "Claude Code and Codex, on macOS, Linux and Windows, with Python 3.11 or later and no third-party Python packages. It is tested in CI on all three systems, and macOS is the one used day to day."}, {"q": "What does it cost, and what licence is it under?", "a": "It is free and open source under the Apache License 2.0. Install it with pipx, uv or Homebrew."}]
---
AI coding agents do a lot of real work in a session. They make decisions, try things that fail, and run commands. When the session ends, most of that is hard to find again. It sits in a vendor's transcript folder, spread across machines and projects, in a format nobody reads.

**backfill fixes that.** Install it once. After that, every **Claude Code** and **Codex** session in any repository is saved to that repository's own `.claude-logs/` or `.codex-logs/` folder. You get a readable history of every prompt, answer and tool call, plus a per-turn summary and the raw transcript. It also helps you keep what those sessions taught you.

It stays on your machine. The folders ignore themselves in git. Secrets are stripped by default. The hooks can never block or break a session.

{{< backfill-status >}}

## Why use it

- **Never lose a session.** Decisions, dead ends and commands stay with the project, not in a hidden vendor folder.
- **Continue instead of restarting.** `backfill digest` gives a new session the context of the last one.
- **Find out why.** `backfill search` answers "why did we do it this way?" without scrolling through chat.
- **Nothing to remember.** Install it once per computer. It runs by itself in every repository, for both agents.
- **Safe by default.** Local only, secrets removed, never in your commits, never in the way of a session.

## Install

```bash
pipx install backfill            # or: uv tool install backfill
brew install focsd/tap/backfill  # Homebrew alternative
backfill install                 # once per computer: hooks into Claude Code and Codex
backfill doctor                  # everything green? you are done
```

Restart open Claude Code or Codex sessions. Upgrade with `pipx upgrade backfill` or `brew upgrade backfill`, then run `backfill install` once more. `backfill sync` saves the history your agents already have for a project, so older work is covered too, and it is safe to repeat.

### Windows, from zero

Nothing is assumed to be installed. Use a normal (not administrator) PowerShell window. [Scoop](https://scoop.sh) is the simplest route because it installs Python and pipx for you. You can skip it: install Python from python.org or the Microsoft Store (tick "Add to PATH"), then continue at step 3.

1. **Scoop**, a command-line installer for Windows that needs no admin rights:

   ```powershell
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
   Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
   ```

2. **Python** 3.11 or newer:

   ```powershell
   scoop install python
   python --version
   ```

3. **pipx**, which installs command-line tools in their own environment:

   ```powershell
   scoop install pipx          # without Scoop: py -m pip install --user pipx
   pipx ensurepath
   ```

   Close PowerShell and open a new window so the updated PATH is picked up.

4. **backfill**. The package is called `backfill` on PyPI, so this is the same command as on macOS and Linux:

   ```powershell
   pipx install backfill
   backfill install
   backfill doctor
   ```

Then restart any open Claude Code or Codex sessions. If `backfill` is not found after step 4, run `pipx ensurepath` again and open a new window. `uv tool install backfill` works in place of pipx. The Windows install is covered by automated tests but has not yet been walked through on a real Windows machine, so tell us if anything differs.

## A typical day

```bash
backfill status            # what is saved for this project
backfill search "retry"    # find the session where you fixed the retry bug
backfill digest            # paste this into a new session to continue where you stopped
backfill handoff           # at the end of the day: have the agent write the handoff note
```

## What it does

### Save and read every session

- **Readable history:** every prompt, answer and tool call as Markdown, plus the agent's raw transcript, an event journal and one summary per turn.
- **Search and recap:** `backfill search`, `backfill show`, `backfill recap` and `backfill summary` bring yesterday's work into a new session. `backfill digest` prints a hand-off of the latest sessions to paste in.
- **Presets:** `minimal`, `standard` or `everything`, with a monthly layout, tool filters and a history cap per project, set in `.agents/backfill.toml`.
- **Export:** `backfill export` zips a project's logs.

### One memory for both agents

- **Per project:** Claude Code and Codex read and write the same `.agents/memory/` folder in the repository. It ignores itself in git, uses no symlinks, and backfill points Claude Code at it for you.
- **Across projects:** a machine-wide memory in `~/.backfill/memory/` holds facts every project should know. `backfill memory pull` mirrors them into a project, and `backfill memory promote` publishes a project fact to all of them.

### Turn sessions into lasting knowledge

- **Mining:** `backfill mine` finds what should not be lost: prompts where you asked for knowledge to be captured, post-mortem letters and handoffs or plans, across one project or all of them. A ranked mode orders the candidates by signals such as corrections and the same instruction in several projects, and `--review` lets you accept, promote or reject each one. Nothing is accepted for you.
- **Post-mortem letters:** a mistake, what it cost and how to prevent it, kept in `.claude-letters/` or `.codex-letters/`, named after the agent in use. `backfill letters search` finds earlier ones before a task starts, and `letters check` keeps their format.
- **Handoffs:** `backfill handoff` prints a prompt with a context pack filled in: git state, commits, sessions and where each ended, letters and tasks that changed. Paste it into a session, or say "run `backfill handoff` and do what it says", and the agent writes the handoff into your knowledge folder. By default the pack starts at your previous handoff. `backfill handoff --check` then verifies the result: required sections, no leftover placeholders or secrets, and that every path and commit it names exists.
- **Other agent tasks:** `backfill agent` prints ready prompts for capturing lessons, writing a dated digest, diagnosing a setup and writing a letter, and the tests check that every command those prompts name exists.
- **Digests on a schedule (experimental):** `backfill schedule` writes a digest of what is new daily or weekly with launchd on macOS or Task Scheduler on Windows. No agent is started. An optional reminder (`[nudge]`, off by default) asks an agent to capture lessons after a long session.

### Keep it healthy

- **Check and repair:** `backfill doctor` checks that logging will really happen, and `doctor --fix` repairs what has a known safe repair. For anything else, `backfill repair` prints a redacted diagnosis inside a prompt for an agent, or, if you set up a local Ollama model, asks it on your machine (experimental).
- **Older loggers:** `backfill loggers` finds home-made loggers still running in a project, such as old hooks and command loggers, and `--fix` copies their logs into backfill, backs the setup up, switches them off and notes it in the repository.
- **See how it connects:** `backfill status --map` shows the hooks, memory, letters, digests and what the project's artifacts cost in disk space, in the agents' folders and in the repository.
- **Clean up safely:** `backfill clean` shows what the agents keep on your machine, and with `--apply` moves old transcripts to a trash folder you can restore from, only when backfill holds a complete copy. `backfill retain` removes old journals, and nothing is removed without `--apply`.
- **Secrets:** `backfill audit` looks for keys and tokens in the logs, redacts them with `--fix`, and with `--strict` can stop a commit.
- **Commit only its own files:** `backfill files` lists what backfill put into a repository, and `backfill commit` commits those files in groups, never pushes, and never uses `--no-verify`.

## Private by design

- Nothing leaves your machine: no account, no telemetry, no network access. The one exception is a local Ollama server on your own computer, if you choose to set one up.
- Secrets are stripped from the logs by default, and from the local search index backfill builds for mining.
- Log folders and the memory folder ignore themselves in git, so they are never committed by accident.
- backfill never starts an agent and never pushes to a remote. Prompts are printed for you to paste, and the results are checked by commands you run.
- Hooks never fail or block an agent session. A problem is written to a log and the session goes on.
- Written with the Python standard library only. `backfill uninstall` removes the hooks and leaves your logs.

## Questions

{{< faq >}}

## Documentation

Every command and option has a man page: `backfill man install`, or `backfill man` for the overview. The same manual is available as web pages and Markdown, and as `llms.txt` and `commands.json` for agents, in the [manual folder of the repository](https://github.com/focsd/backfill/tree/main/manual). `backfill completion bash`, `zsh` or `fish` prints a tab-completion script.

## Requirements

Python 3.11 or later, and Claude Code, Codex or both. Logging and the commands run on macOS, Windows and Linux; scheduled digests are for macOS and Windows.

## Availability

Version 0.4.0 is on [PyPI](https://pypi.org/project/backfill/) and in the [Homebrew tap](https://github.com/focsd/homebrew-tap). The source is on [GitHub](https://github.com/focsd/backfill). backfill is open source under the Apache License 2.0; earlier versions were released under the MIT license. Questions are welcome at {{< contact >}}.
