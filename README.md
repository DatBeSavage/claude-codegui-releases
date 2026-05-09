# Phosphor

A desktop GUI for [Claude Code](https://docs.claude.com/en/docs/claude-code) — chat tiles, file tree, terminal, slash-command intellisense, all in a green-phosphor command-center aesthetic.

This repo only hosts release artifacts. The source is private; updates land here automatically when shipped.

## Install

**[↓ Download the latest release](https://github.com/DatBeSavage/claude-codegui-releases/releases/latest)**

Pick the **`.exe`** (NSIS installer, recommended — preserves your shortcuts on update) or the **`.msi`** if you prefer Windows Installer.

### "Windows protected your PC" warning

Phosphor isn't Authenticode-signed (no $200/yr code-signing cert for a free side project). On first install you'll see SmartScreen warn you. Click **More info → Run anyway**. The auto-updater handles all subsequent versions silently.

## What it does

- **Free-form canvas** of chat tiles. Drag, resize, zoom, pan. Layout persists.
- **Three view modes per chat** — stream, chat, terminal — switchable mid-session.
- **File tree** beside every chat. Click files to tag them, shift-click to range-select, right-click for a menu (copy `@ref`, hide via `.gitignore`, open in OS, etc.). Hit `insert ↵` to attach all tagged files as `@-mentions`.
- **Drag files from Explorer** straight into the composer.
- **Paste images** from clipboard — saved to a local temp dir and attached as `@<path>`.
- **Footer controls** per chat: click `📁 cwd`, `🌿 branch`, `🤖 model`, or `🧠 effort` to switch on the fly.
- **Slash-command intellisense** for `/model`, `/permissions`, `/effort`, `/add-dir`, `/agent`, `/tools`, `/compact`, `/clear` — locally intercepted so they actually work in stream mode.
- **Auto-updater** baked in. The next release downloads and installs with one click.
- **Themes** — green / blue / synthwave presets plus a fully custom palette (pick an accent + background, the rest derives).

## Requirements

- **Windows 10/11 x64.** macOS / Linux not supported yet.
- **[Claude Code CLI](https://docs.claude.com/en/docs/claude-code/quickstart) installed separately.** Phosphor finds it on `PATH` or in common install locations (`~/.local/bin`, `%APPDATA%\npm`, `~/.claude/local`, `%LOCALAPPDATA%\Programs\claude`). If it can't find it, a banner walks you through pointing the app at it manually.
- **An Anthropic account** — whatever your Claude Code CLI is configured with (API key, Pro/Max subscription, etc.).

## Quick start

1. Install Phosphor (download above).
2. Make sure `claude` works from a regular cmd/PowerShell prompt. If not, install [Claude Code](https://docs.claude.com/en/docs/claude-code/quickstart) first.
3. Launch Phosphor. Hit `Ctrl+N` to open the new-chat picker. Pick a directory and a model.
4. Type. Press `Enter`. Drag in some files. Right-click them. Have fun.

## Known limits

- **Windows-only** for now.
- **Changing a tile's cwd mid-conversation resets context.** Claude's `--resume` is cwd-scoped on disk, so a fresh process spawns in the new directory. The visible chat above stays for reference.
- **Conversation continuity across version updates** depends on Claude Code's own JSONL transcripts, not Phosphor's.
- **The app talks to a local Python sidecar** over a localhost WebSocket. If you ever see "connection lost" persistently, restart Phosphor.

## Reporting issues / requesting features

**[Open an issue](https://github.com/DatBeSavage/claude-codegui-releases/issues/new)** — bug report, feature request, "this is broken on my machine," all welcome.

## License

[MIT](LICENSE) — do what you want, no warranty.

## Not affiliated with Anthropic

Phosphor is a third-party desktop UI for Claude Code. Anthropic doesn't endorse, maintain, or support it. "Claude" and "Claude Code" are trademarks of Anthropic, used here only to describe what the app does.
