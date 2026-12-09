# CHANGELOG — Nio

All notable changes to this project will be documented in this file.

## [Unreleased] - 2026-12-09

### Changed
- **Memory system migrated to archive.jsonl** — Nio now uses the same one-file memory system as ismini v24. All conversations, facts, and memories are stored in a single `archive.jsonl` file instead of separate memory.md/session-notes.md/sessions.json files.
- **Installation method updated** — Nio now uses ismini's installation pattern: proper `install.sh` script with desktop icon creation, proper uninstall messages, and completion dialogs.
- **Session management simplified** — No more sessions button or session archive UI. Nio maintains one continuous conversation, preserving the current session across restarts. Users can start a fresh chat with "+ New chat" but there's no session list.
- **Memory-silence behavior** — Nio saves memories quietly without announcing "let me save that" or "I've saved that" before/after each save. Friends just remember.

### Fixed
- **Desktop icon creation** — Fixed install.sh to properly create desktop icon during installation.
- **Installation/uninstall messages** — Added proper completion dialogs and console messages.
- **Console log leak** — Added `[conversation]` tag to stdout filter to prevent internal logs from appearing in chat.
- **Web search on greetings** — Added Tool Calling Discipline section to system prompt to prevent unnecessary web searches when user says hello.
- **AppImage extraction space issue** — Fixed install-nio.sh to try multiple extraction locations (`~/.cache`, `/var/tmp`, `/tmp`) in order, preventing "no space left on device" errors when `/tmp` (tmpfs) is full.

### Technical
- Removed old memory files: `sessions.js`, `user-memory.js`
- Added `memory/memory-manager.js` (from ismini v24)
- Updated `agent.js` with memory_add, memory_search, recall tools
- Updated `web.js` for conversation persistence and archive.jsonl integration
- Updated `system-prompt.md` with archive.jsonl references and Tool Calling Discipline
- Updated `config.json` with new memory tools

---

## Previous versions

*See HANDOFF.md for detailed history before this changelog was started.*