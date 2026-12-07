# 4 free AI apps that run on your own computer

From the [@iqan.io](https://www.instagram.com/iqan.io/) reel *"Stop paying for AI apps every month."*
All four are open source: the code is public on GitHub and the desktop apps cost nothing.
Facts and links checked on **7 December 2026**.

| App | What it replaces | Licence | GitHub stars* |
| --- | --- | --- | --- |
| [Ollama](#1-ollama--chat-with-ai-offline) | a monthly AI chat subscription | MIT | 189,469 |
| [Handy](#2-handy--talk-and-it-types) | paid dictation apps | MIT | 41,676 |
| [Upscayl](#3-upscayl--make-blurry-photos-sharp) | paid photo upscalers | AGPL-3.0 | 53,946 |
| [Voicebox](#4-voicebox--text-to-natural-speech) | paid text-to-speech | MIT | 61,951 |

\*Read from the GitHub API on 2026-12-07. Together: over 346,000.

**Honest notes before you start**
- Free means the local, open-source app. Ollama, Upscayl and Voicebox also sell optional cloud extras. You don't need them for anything below.
- These run on *your* computer, so bigger AI models need more memory and a decent graphics card. Start with the smallest model and work up.
- Download only from the official links below.

---

## 1. Ollama: chat with AI offline

Runs open AI models (like Google's Gemma) on your machine, so your chats never leave it.

1. Download it from **[ollama.com/download](https://ollama.com/download)** (Windows, macOS, Linux).
   - Windows in PowerShell: `irm https://ollama.com/install.ps1 | iex`
   - macOS / Linux in a terminal: `curl -fsSL https://ollama.com/install.sh | sh`
2. Open a terminal and run:
   ```
   ollama run gemma4
   ```
   The first run downloads the model, then you can type and chat. Type `/bye` to leave.
3. Want a chat window instead of a terminal? Open the Ollama app from your Start menu or Applications.

Source: [github.com/ollama/ollama](https://github.com/ollama/ollama) · [model library](https://ollama.com/library)

## 2. Handy: talk, and it types

Press a shortcut, speak, and your words appear in any text box: email, docs, chat. Speech-to-text runs offline.

1. Download it from **[handy.computer](https://handy.computer)** or the [releases page](https://github.com/cjpais/Handy/releases).
   - macOS: `brew install --cask handy` · Windows: `winget install cjpais.Handy` (community packages)
2. Install and open it. Allow microphone access (and accessibility access on macOS) when asked.
3. Pick a model in Settings: Parakeet V3 runs well on a normal CPU; Whisper models use your graphics card if you have one.
4. Click into any text box, hold your shortcut, talk, let go.

Source: [github.com/cjpais/Handy](https://github.com/cjpais/Handy)

## 3. Upscayl: make blurry photos sharp

Makes small, low-resolution images bigger and cleaner with AI.

1. Download it from **[upscayl.org](https://upscayl.org/#download)** or the [latest release](https://github.com/upscayl/upscayl/releases/latest).
   - Windows 10+, macOS 12+, Linux (Flathub, AppImage, deb, rpm). macOS: `brew install --cask upscayl`
2. Open it, choose an image, pick a model, choose where to save, and press **Upscayl**.

Needs a Vulkan-compatible graphics card. Many built-in laptop GPUs don't work, but it's worth a try.

Source: [github.com/upscayl/upscayl](https://github.com/upscayl/upscayl)

## 4. Voicebox: text to natural speech

Type a script and it reads it out loud in a natural voice, in 23 languages. Models and voice data stay on your machine.

1. Download from **[voicebox.sh](https://voicebox.sh)**: [Windows](https://voicebox.sh/download/windows) · [Mac (Apple Silicon)](https://voicebox.sh/download/mac-arm) · [Mac (Intel)](https://voicebox.sh/download/mac-intel) · [Linux](https://github.com/jamiepine/voicebox/releases/latest)
2. Open it, let it download a voice model (Kokoro is small and fast on a normal CPU).
3. Type your script, pick a voice, press generate.

It can also clone a voice from a short sample. Only clone your own voice, or one you have clear permission to use.

Source: [github.com/jamiepine/voicebox](https://github.com/jamiepine/voicebox) · [pricing (app free, optional cloud sync)](https://voicebox.sh/pricing)

---

Not affiliated with any of these projects. Follow [@iqan.io](https://www.instagram.com/iqan.io/) for one AI tool like this, every day.
