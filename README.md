<div align="center">

<img src="docs/images/brim-logo.png" width="128" alt="BRIM AI logo">

# BRIM AI 3.2

### Think Beyond. Build Anything.

**A terminal-first AI agent for Windows.** Tell it what you want in plain English.<br>
It runs real commands on your PC and shows you the real output.

[![Download for Windows](https://img.shields.io/badge/Download_for_Windows-82.3_MB-22d3ee?style=for-the-badge&labelColor=0A0B0D)](https://drive.google.com/file/d/1rbHlCFI8tpbDyUvqo0O0P7XxFJO7cj3n/view?usp=sharing)

Windows 10 / 11 · 64-bit · No administrator password needed · Bring your own API key

[Downloads](#downloads) · [Quick start](#quick-start) · [Features](#what-it-does) · [Safety](#safety-read-this-first) · [Full guide](docs/HOW-TO-USE.md)

<img src="docs/images/chat-inter.png" width="900" alt="BRIM Chat Inter, the conversation-only view, with the workspace sidebar">

</div>

## Downloads

| Version | Installer | All files |
| --- | --- | --- |
| **BRIM AI 3.2** (latest, recommended) | [Download 3.2](https://drive.google.com/file/d/1rbHlCFI8tpbDyUvqo0O0P7XxFJO7cj3n/view?usp=sharing) | [Open the 3.2 folder](https://drive.google.com/drive/folders/1kc-01GpJRb9EmUaIIDlFyA4qr27DAXgn?usp=sharing) |
| BRIM AI 3.0 (older) | [Download 3.0](https://drive.google.com/file/d/1WVdePtNa2gWwd7YLzKwBaq-5hOuDQfrA/view?usp=sharing) | [Open the 3.0 folder](https://drive.google.com/drive/folders/19Xnc0w7MPp9Pj-jcPB-G6YUFEyVwpg56?usp=sharing) |

No Google account needed. Each folder has the installer, its guide and its checksum. Read the [safety notes](#safety-read-this-first) before you run either version.

## What it does

- **Runs real commands.** Each command card shows the command, a risk badge, the time taken, the exit code and the actual output.
- **Works inside your projects.** BRIM Code puts the agent beside a code editor, a file tree and a terminal.
- **Connects to the AI you choose.** Use a cloud provider, or run models locally with Ollama and no key.
- **Makes images and files.** Ask for a picture or a document and save it where you want.
- **Keeps a record.** Agent actions go into an audit log you can review.
- **Shows its instructions.** Read the full operating prompt in **Settings → AI**.

## Three ways to work

| Mode | Best for | Uses your terminal? |
| --- | --- | :---: |
| **BRIM Chat Inter** | Talking, images and files | No |
| **Chat** | Getting things done on your PC | Yes |
| **BRIM Code** | Working in a project folder | Yes |

## Quick start

1. **[Download the installer](https://drive.google.com/file/d/1rbHlCFI8tpbDyUvqo0O0P7XxFJO7cj3n/view?usp=sharing)** from Google Drive. Drive may say the file is too large to scan for viruses.
2. **Check the file** in PowerShell or Command Prompt, from your download folder:

   ```
   certutil -hashfile BRIM-AI-3.2-Setup-3.2.0.exe SHA256
   ```

   It must print:

   ```
   897683adf62fc5e13a361fc75be0932474fca0747d99fa6a52e4c421293796dc
   ```

3. **Run it.** The installer isn't code-signed yet, so Windows SmartScreen may warn you. If the hash matches, choose **More info → Run anyway**.
4. **Add your API key**, press **Test key**, then **Continue**.
5. **Set the approval mode** to **Ask for every command** while you get to know it.

Try: *"Which folder am I in, and what's inside it?"*

<div align="center">
<img src="docs/images/first-launch.png" width="820" alt="BRIM AI first launch, asking for an API key">
</div>

## Your key, your choice of AI

BRIM ships with **no API key inside**. Yours is encrypted by Windows on your PC and sent only to the provider you connect. Your provider may charge you for usage.

**Supported:** Notrack AI · OpenAI · Anthropic · Google Gemini · OpenRouter · Groq · DeepSeek · Together AI · Mistral · xAI · Cohere · Experiential Labs · Ollama · any OpenAI-compatible endpoint

<div align="center">
<img src="docs/images/providers.png" width="760" alt="Some of the AI providers available in BRIM AI">
</div>

## Safety: read this first

BRIM acts on your real computer, and AI models make mistakes.

- **Use "Ask for every command" to start.** The default mode, "Acts, asks when risky", only stops commands that match its high-risk rules. Ordinary deletes, installs and PowerShell commands such as `Remove-Item` can run without asking.
- **File reads and writes don't ask** in any mode, so the agent can overwrite a file.
- **"Approved folders" is not a sandbox.** It limits where the agent starts, but a command can still name a path elsewhere.
- **Back up important files** before giving BRIM work to do.
- **Know where your data goes.** Chats go to the AI provider you choose. Image prompts go to Pollinations, a third-party service.
- **Only use it on systems you own** or have written permission to work on.

## New in 3.2

- One merged operating prompt, sent with every request on every provider
- Fixed Anthropic and Gemini silently dropping the system prompt
- Installs beside BRIM 2.x and 3.0, and copies over your existing chats and settings

## Help and feedback

Start with the **[full guide](docs/HOW-TO-USE.md)**. Found a bug or have an idea? [Open an issue](https://github.com/Patrineu22/HHH/issues). Include your Windows version, what you asked for and what happened. Never post your API key.

If BRIM is useful to you, **star this repository** and tell people what you built with it.

<sub>This repository holds the download page and documentation, not the source code. Screenshots show the 3.2 interface in a browser preview before a key is added.</sub>
