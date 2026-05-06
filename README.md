# Installing the HeyReach CLI

The HeyReach CLI lets you manage campaigns, leads, inboxes, and more directly from your terminal or through an LLM coding assistant.

---

## Installation

### macOS

**Option A — Homebrew (recommended)**

```bash
brew tap heyreach/heyreach-homebrew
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
