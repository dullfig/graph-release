# graph

**Your software team at your desk — own your team, swap your models.**

`graph` is a universal, multi-provider AI agent platform for Windows. It organizes multiple AI agents into a project org chart where each agent has its own folder, permissions, and job card, coordinates through a Post Office and shared Pin Bank, and submits work through pull requests that you review and merge.

![graph workspace showing the agent org chart on the left and a live agent tab on the right](images/hero.png)

Mix and match models per agent — and hot-swap models mid-conversation without losing a beat:

- **Subscriptions:** Claude Code (`claude-cli`) and Google Antigravity (`agy-cli`, Google AI Pro/Ultra/Team — Gemini 4 Neon/Carbon/Hydrogen).
- **Direct cloud APIs:** OpenRouter, Anthropic, Google Gemini, OpenAI, and custom OpenAI-compatible endpoints (via the built-in native API runtime, with ordered failover **Model Pools**).
- **Local GGUF inference:** Bundled **MultiSlice + Cortex + Ternary-rs** (`File → Model Providers… → Local models`), running locally on your own GPU or CPU.

> **Beta.** `graph` is used every day to build `graph` itself and several sibling projects. Installers are Authenticode code-signed (Public Trust, **General Research, Inc.**) and verified with an RFC 3161 timestamp. This repository holds `graph`'s public installers, update feed, documentation, and issue tracker; `graph`'s source code is not public.

## Install and Update

1. **[Download the latest Windows installer](https://github.com/dullfig/graph-release/releases/latest)** (`graph-setup-<version>.exe`).
2. Run it — per-user install (no admin rights required) into `%LOCALAPPDATA%\Programs\graph`. It bundles its own Node.js runtime, Claude Agent SDK, AppContainer box tools, and local inference binaries (**MultiSlice + Cortex + Ternary-rs**). If Git for Windows or the GitHub CLI (`gh`) is missing, the installer offers to install them via `winget`.
3. Open **graph** from the Start menu (launches as an app window in Edge or Chrome on port **`4545`**).
4. **Configure models & providers:** Open **File → Model Providers…** to connect your own subscriptions, cloud API keys (stored locally in `data\provider-keys.json`, excluded from backups and agent reads), **Model Pools**, or local `.gguf` models.
5. **Updates:** Open **Help → Check for Updates** anytime (default feed: `github:dullfig/graph-release` — downloads anonymously over HTTPS with no GitHub sign-in required, verifies SHA-256, waits for active agent turns to finish, installs, and relaunches cleanly).

To uninstall, use Windows **Settings → Apps**. Your projects, Pin Banks, transcripts, and settings stay safely on your computer in `%LOCALAPPDATA%\graph`, `%LOCALAPPDATA%\graph-work`, and `%LOCALAPPDATA%\graph-pins` until you choose to remove them.

## Quickstart

1. **Create a project.** On a fresh install you are prompted to create one. Open **Project → Folder & Worktrees…** to pick the project's root folder.
2. **Take a guided tour (zero risk, $0).** Open **Help → Learn…** for 6 interactive sandbox lessons (plus a hands-free **▶ Watch reel** demo) that run completely in-browser without touching your files or spending API credits, or open **Help → Help Topics…** for the built-in guides.
3. **Add agents.** In the **Team** tab, click **+ New agent** and pick a preset:
   - **Coder** (`builder`): Works in its own repo folder (or isolated git worktree) with a shell and no web access.
   - **Researcher** (`researcher`): Uses the web from its own desk and sees nothing else.
   - **Auditor** (`auditor`): Reads everything except secrets, writes only to its `notes/`, read-only shell, no web.
   - **CI / Tests**: Deterministic zero-token script runner (`On commit`, `On PR`, `On turn end`, `Manual`) that only wakes an LLM when checks fail.
   - **Chief**: Leads other agents from its own desk.
4. **Start and chat.** Click an agent to open its tab, press the power button, and send a message. By default, agents ask for your approval (**Allow** / **Allow always** / **Deny…**) before editing or running shell commands.

## Key Features

- **Leads, tubes & job cards:** Drag an agent onto another to assign its lead, wire direct **tubes** between specialists, and give each agent a job card defining what it owns and leaves to others.
- **Post Office & Inbox:** Review, approve, edit, or drop inter-agent mail in the **Post Office**, or set trusted lines to *Deliver at once*. Unled agents ask you plain-language questions in the **Inbox**.
- **Worktrees & pull requests:** Builders sharing a repo work in isolated git worktrees and open pull requests for you to review and merge right inside `graph`. Only you merge.
- **Pin Bank & Features:** Shared project memory (`pins/MEMORY.md` + topic files) readable across every model and runtime, plus a structured **Features** tracker.
- **Multi-project imports & sub-projects:** Version a project's public `API.md` (or `README.md`), import projects into one another, wire head-to-head project tubes, and see chained pulsing **`N held`** badges whenever downstream mail needs your approval.
- **Local-first & private:** Your org charts, canonical SQLite transcripts, Pin Banks, daily backups (`Documents\graph\Backups`), and settings stay 100% on your computer. No account system, no vendor server, and no telemetry.

## Requirements

- **Windows 10 or 11** (64-bit).
- **At least one model source:** Your own Claude subscription, Google Antigravity subscription, cloud API key (OpenRouter / Anthropic / Gemini / OpenAI / custom), or local `.gguf` model weights.
- **Edge or Chrome** (for the app window).
- **Git for Windows** (offered by the installer); **GitHub CLI (`gh`)** optional for GitHub pull requests.

## Problems, Questions, Ideas

Open an issue at **[github.com/dullfig/graph-release/issues](https://github.com/dullfig/graph-release/issues)** (or click **Open GitHub Issue…** on any platform entry in **Help → System Log…**). Please check logs before pasting so you never include private folder paths or project snippets.

## Terms and Third-Party Notices

`graph` is free to use while in beta testing. It is not open source. See [TERMS.md](TERMS.md) for the terms of use and [NOTICES.md](NOTICES.md) for third-party licences (full licence texts also ship with every install in `THIRD-PARTY-NOTICES.txt`, `runtime\LICENSE.txt`, `claude\LICENSE.md`, and `NOTICES\`).

`graph` is an independent project and is not made, endorsed, or supported by Anthropic, Google, OpenAI, OpenRouter, or Microsoft.

---

<sub>**Forward-looking statements.** Any mention of planned features is an intention, not a promise. Plans are made by a person with a day job and a team of AI agents who are very confident about everything. Actual results may differ materially. Past merges are no guarantee of future merges. No agents were harmed in the making of this software, though several were asked to start fresh.</sub>
