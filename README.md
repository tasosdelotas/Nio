<p align="center">
  <img src="web/nio-avatar.png" alt="Nio" width="96" height="96">
</p>

<h1 align="center">Nio</h1>
<p align="center">
  <strong>One file. A local AI friend, entirely on your own machine.</strong><br>
  <em>Simple. Light. And it's a friend.</em>
</p>

<p align="center">
  <img alt="Linux" src="https://img.shields.io/badge/Platform-Linux-2E9EFF?style=flat-square&logo=linux&logoColor=white" />
  <img alt="Local" src="https://img.shields.io/badge/Runs-100%25%20Locally-2ea44f?style=flat-square" />
  <img alt="License" src="https://img.shields.io/badge/License-MIT-6ee7b7?style=flat-square" />
</p>

<p align="center"><sub>🐧 <strong>Built for Linux</strong> — Ubuntu, Mint, Fedora, Arch, and friends.</sub></p>

Nio is your loyal friend. Just click on the Nio.AppImage and chat with him.
His mind and his memory of you — **all of him in one file.**
No cloud, no accounts, no server, no separate model to carry.
Nothing about him phones home.

Not a tool, not a pipeline — a companion.
Just download Nio, run it, and start talking.

---

## Why Nio is different

Everything about Nio points at one idea: **the whole friend in one file.**

- **A friend, not a toolbox.** Nio is for *everyone*, not power users. Warm, light, a little playful. He wants to talk, not to be configured.
- **One file, all of him.** No pieces to assemble, no model to fetch, nothing to wire up. One download, one click, done.
- **His mind is 100% local.** Your chats, your memory, and Nio himself never leave your machine — no cloud, no accounts, no sign-up. The only time anything goes out is when *you* ask him to look something up: that query goes to the web, just like a browser.
- **He's his own mind.** No model manager, no hunting for weights. You don't plug a brain into Nio — Nio *is* his own mind.
- **He remembers you — forever.** Every detail you share — your name, your family, your hobbies, your stories — lives in one file, one system, forever. Close Nio, reopen it tomorrow: the conversation is still there, and so is everything he knows about you.
- **He's gentle by design.** Nio reads, looks things up, and talks. He doesn't write, edit, delete, or run shell commands — the only file he ever writes is his own `archive.jsonl` (his memory of you). He's a friend, not an admin.

---

## What Nio can do

- 💬 **Chat** — a clean Web UI with streaming text and markdown.
- 🧠 **Remember you** — tell him something about yourself and he keeps it across restarts.
- 🔎 **Look things up** — search the web and read pages, then answer you in his own words.
- 🎙️ **Talk** — dictation, Text-to-Speech, and a continuous **Live** hands-free mode. *(Voice uses your browser's built-in speech features, so Edge or Chrome works best.)*
- 📄 **Read files** — point him at a file and he'll read it. *(Read-only.)*
- 🎨 **One calm look** — Nio's own marble theme.

---

## Getting Nio (2 minutes)

1. Download Nio.AppImage
2. Click on the Nio.AppImage. Done.

> 🐧 **Nio is built for Linux** (Ubuntu, Mint, Fedora, Arch, etc.).

**You need only:**

- A Linux computer (Ubuntu, Mint, Fedora, Arch, etc.).
- A modern browser — **Microsoft Edge** is recommended (best TTS voices), **Google Chrome** works too. Nio picks one automatically.
- *(Optional)* A GPU with Vulkan support for faster replies. Without one, Nio falls back to your CPU gracefully.

**That's it.** No Node.js, no npm, no pip, no docker.

> 💡 **Troubleshooting:** If the AppImage won't open, right-click it → *Properties* → *Permissions* → allow executing. On newer Ubuntu versions that complain about FUSE, run it from a terminal with `./Nio.AppImage --appimage-extract-and-run` (or install `libfuse2`).

---

## Talking to Nio

1. Click the **Nio** desktop icon.
2. Your browser opens to `http://127.0.0.1:8791`.
3. Say hello. **Tell Nio your name — he'll remember.**
4. That's it. Talk to your friend.

### The buttons

| Button | What it does |
|---|---|
| ＋ New chat | Start a fresh conversation. Chats aren't saved — only his memory of you persists |
| 🎤 Mic | Toggle voice dictation |
| 🔊 TTS | Toggle Text-to-Speech |
| 🎤 Live | Continuous hands-free voice conversation |
| ⏸ Pause | Stop Nio mid-answer and redirect him |
| **N,NNN ctx** | Click to set how much context Nio keeps in mind (low on a light PC) |
| ❓ Help | Help & shortcuts |
| ⚙️ Settings | TTS voice, speech-recognition language |

### Keyboard

| Keys | Action |
|---|---|
| `Enter` | Send the message |
| `Shift + Enter` | Add a new line |
| `Escape` | Close an open window |

---

## Memory — the new era of "memory forever"

Nio remembers **everything** — not just your name and location, but every detail you share: your family, your hobbies, your stories, your preferences. All of it lives in one file (`archive.jsonl`), one system, forever.

**How it works:**
- Tell Nio something about yourself — he saves it quietly (no announcements, no "let me save that" spam)
- Close Nio, reopen it the next day — the conversation is still there, and so is everything he remembers about you
- Ask him "what do you know about me?" — he'll tell you everything, in seconds
- Ask him about past conversations — he remembers what you talked about, even if it wasn't in his core profile

**It's your memory.** The file is plain text, on your machine. You can open it, read it, edit it, or delete it anytime. Nio never phones home — everything stays local.

**One continuous conversation.** Nio doesn't have a session list or archive browser. He keeps one ongoing conversation with you. If you want a fresh start, click "+ New chat" — but he'll still remember everything about you from before.

---

## Privacy & safety

- **100% local AI.** The model, your chats, and your memory never leave your PC. Two things can go out if you use them: a web search (when you ask him to look something up — that query goes to the web, like any browser), and voice — dictation 🔊 and speech use your *browser's* speech services (Edge/Chrome), which may send audio to the cloud; turn voice off for fully offline use.
- **Read-only.** Nio reads files but never writes, edits, or deletes anything on your system — except his own `archive.jsonl` (his memory of you). No shell, no `sudo`.
- **No network.** The server binds to `127.0.0.1` only — nothing about Nio is reachable from outside your machine.
- **No accounts, no telemetry.** There's nothing to sign in to and nothing Nio phones home.

---

## Uninstall

Just delete the Nio.AppImage and the `Nio` folder in your Home folder.

---

## 👤 Made by Tasos Delotas

Nio — one file, one friend, no cloud. Made for the people I used to be.

Licensed under the [MIT License](LICENSE).

---

<p align="center">
<small>
<em>
Nio is fully on-device. Under the hood he carries his own mind —
<b><code>Nio.gguf</code></b>, the open-weights Qwen3.5-4B (Q4_K_M),
run by a bundled llama.cpp engine —
no cloud, no external servers. If you'd like the internals:
<code>llama-backend.js</code> drives the bundled <code>llama-server</code>,
<code>agent.js</code> runs the conversation loop and tools,
and <code>web.js</code> is a zero-dependency Node.js server.
Node.js and llama.cpp ship inside the same file.
</em>
</small>
</p>
