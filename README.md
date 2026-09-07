# HeyReach CLI

The HeyReach CLI lets you manage your HeyReach workspace directly from your terminal or through an LLM coding assistant. You can control campaigns, leads, lead lists, the blacklist, inboxes, LinkedIn accounts, webhooks, and workspace settings — all without leaving the command line.

The CLI also ships with a built-in **AI skill** that teaches LLM coding assistants (Claude Code, Cursor, Windsurf, Copilot, and others) how to use HeyReach. Once installed, you can instruct your AI assistant in plain language and it will issue the right CLI commands on your behalf.

---

## Quick Start

**1. Install the CLI**

macOS (Homebrew):
```bash
brew tap heyreach/heyreach && brew install heyreach
```

Windows (Scoop):
```powershell
scoop bucket add heyreach https://github.com/heyreach/heyreach-scoop && scoop install heyreach
```

Linux / macOS (one-liner):
```bash
curl -sfL https://github.com/heyreach/heyreach-cli-releases/releases/latest/download/install.sh | bash
```

> See [full installation instructions](#installation) for all platforms and manual download options.

**2. Authenticate**

```bash
export HEYREACH_API_KEY=YOUR_API_KEY   # macOS / Linux
$env:HEYREACH_API_KEY="YOUR_API_KEY"   # Windows PowerShell

heyreach auth check
```

Find your API key in the HeyReach app under **Settings → API Keys**.

**3. Install the AI skill** *(optional — for LLM assistant integration)*

```bash
# Claude Code
heyreach skill install --tool claude-code --global

# All tools at once
heyreach skill install --all
```

> See [full skill installation instructions](#install-the-ai-skill-for-your-llm-tool) for all supported tools and options.

After installing the skill in Claude Code, type `/heyreach` inside a Claude Code session to activate it.

---

## Installation

### macOS

**Option A — Homebrew (recommended)**

```bash
brew tap heyreach/heyreach
brew install heyreach
```

**Option B — one-liner**

```bash
curl -sfL https://github.com/heyreach/heyreach-cli-releases/releases/latest/download/install.sh | bash
```

The binary is installed to `~/.local/bin`. If that directory is not on your PATH, the script will tell you what to add to your shell profile.

---

### Linux

```bash
curl -sfL https://github.com/heyreach/heyreach-cli-releases/releases/latest/download/install.sh | bash
```

The binary is installed to `~/.local/bin`. To customise the install directory:

```bash
INSTALL_DIR=/usr/local/bin curl -sfL https://github.com/heyreach/heyreach-cli-releases/releases/latest/download/install.sh | bash
```

---

### Windows

**Option A — Scoop (recommended)**

```powershell
scoop bucket add heyreach https://github.com/heyreach/heyreach-scoop
scoop install heyreach
```

**Option B — one-liner (PowerShell)**

```powershell
irm https://github.com/heyreach/heyreach-cli-releases/releases/latest/download/install.ps1 | iex
```

The binary is installed to `%LOCALAPPDATA%\heyreach` and added to your user PATH automatically. Restart your terminal after installation.

---

### Manual download

Prefer to install manually? Download the archive for your platform from the [releases page](https://github.com/heyreach/heyreach-cli-releases/releases/latest), extract it, and place the `heyreach` binary anywhere on your PATH.

| Platform | File |
|----------|------|
| macOS (Apple Silicon) | `heyreach_darwin_arm64.tar.gz` |
| macOS (Intel) | `heyreach_darwin_amd64.tar.gz` |
| Linux (x86-64) | `heyreach_linux_amd64.tar.gz` |
| Linux (ARM64) | `heyreach_linux_arm64.tar.gz` |
| Windows (x86-64) | `heyreach_windows_amd64.zip` |
| Windows (ARM64) | `heyreach_windows_arm64.zip` |

---

## Verify the installation

```bash
heyreach version
```

---

## Authenticate

Every command requires your HeyReach API key. You can pass it inline or set it as an environment variable so you don't have to repeat it.

```bash
# Inline
heyreach auth check --api-key YOUR_API_KEY

# As an environment variable (recommended)
export HEYREACH_API_KEY=YOUR_API_KEY   # macOS / Linux
$env:HEYREACH_API_KEY="YOUR_API_KEY"   # Windows PowerShell

heyreach auth check
```

Find your API key in the HeyReach app under **Settings → API Keys**.

Some workspace management commands (listing workspaces, managing users) require a separate **organisation-level key**:

```bash
export HEYREACH_TENANT_KEY=YOUR_TENANT_KEY
```

---

## Install the AI skill for your LLM tool

The CLI ships with a built-in AI skill — documentation and examples that teach your LLM coding assistant how to use the HeyReach CLI. Run one command to install it for whichever tool you use.

### Claude Code

Installs the full multi-file skill, available as `/heyreach` inside Claude Code.

```bash
# Project level (only active in this project)
heyreach skill install --tool claude-code

# Global (available in every project)
heyreach skill install --tool claude-code --global
```

Files are written to `.claude/skills/heyreach/` (project) or `~/.claude/skills/heyreach/` (global).

---

### Cursor

Adds a rule file that Cursor loads automatically whenever you work on a project.

```bash
# Project level
heyreach skill install --tool cursor

# Global
heyreach skill install --tool cursor --global
```

Files are written to `.cursor/rules/heyreach.mdc` (project) or `~/.cursor/rules/heyreach.mdc` (global).

---

### Windsurf

Appends the skill to your Windsurf rules file.

```bash
# Project level (appends to .windsurfrules)
heyreach skill install --tool windsurf

# Global
heyreach skill install --tool windsurf --global
```

---

### GitHub Copilot

Appends the skill to `.github/copilot-instructions.md` in your project.

```bash
heyreach skill install --tool copilot
```

This is project-level only. Copilot reads instructions from that file automatically when you open the project.

---

### Gemini CLI

Appends the skill to `GEMINI.md` in your project, or to `~/.gemini/GEMINI.md` globally.

```bash
# Project level
heyreach skill install --tool gemini

# Global
heyreach skill install --tool gemini --global
```

---

### OpenAI Codex and other agents

Appends the skill to `AGENTS.md` in your project. This file is read by Codex and most other general-purpose agent frameworks.

```bash
heyreach skill install --tool codex
```

---

### Install for all tools at once

```bash
heyreach skill install --all
```

---

### List supported tools

```bash
heyreach skill install --list
```

---

## Examples

Use `--help` on any command or subcommand to see all available flags and options, for example `heyreach campaigns --help` or `heyreach campaigns list --help`.

**List your campaigns (paginated)**

```bash
heyreach campaigns list --page 1 --page-size 10
```

**Get stats for a specific campaign over a date range**

```bash
heyreach stats by-campaign --campaign-id 4821 --start-date 2025-01-01 --end-date 2025-01-31
```

**Add leads to a campaign**

```bash
heyreach campaigns add-leads --campaign-id 4821 --linkedin-url https://www.linkedin.com/in/janedoe --first-name Jane --last-name Doe --custom-field role=CTO --custom-field company=Acme
```

**List recent inbox conversations**

```bash
heyreach inbox conversations --page 1 --page-size 20
```

**Look up which campaigns a lead is part of**

```bash
heyreach campaigns campaigns-for-lead --linkedin-url https://www.linkedin.com/in/johndoe
```

---

## Documentation

Full documentation for every command and resource type is available in [docs.md](./docs.md).

For a quick reference at any time, append `--help` to any command:

```bash
heyreach --help
heyreach campaigns --help
heyreach campaigns list --help
```

---

## Updating the CLI

```bash
heyreach update
```

This downloads the latest binary and replaces the current one in place. After updating, re-run the skill install command for your tool to get the latest skill content:

```bash
heyreach skill install --tool claude-code
```

---

## Uninstalling

Remove the binary from wherever it was installed:

```bash
# Homebrew
brew uninstall heyreach

# Scoop
scoop uninstall heyreach

# Manual (macOS / Linux)
rm ~/.local/bin/heyreach

# Manual (Windows PowerShell)
Remove-Item "$env:LOCALAPPDATA\heyreach\heyreach.exe"
```

To remove the AI skill files, delete the relevant directory or file that was created by `heyreach skill install`.
