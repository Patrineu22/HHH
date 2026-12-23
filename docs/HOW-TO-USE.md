# BRIM AI 3.2 — start here

Thank you for choosing BRIM AI 3.2. This page gets you from a fresh install to a working
agent in about two minutes.

---

## 1. Install

[Download the installer](https://drive.google.com/file/d/1rbHlCFI8tpbDyUvqo0O0P7XxFJO7cj3n/view?usp=sharing), then run **BRIM-AI-3.2-Setup-3.2.0.exe**.

- Per-user install: **no administrator password needed.**
- Installs to your own profile and adds a Start-menu shortcut and a desktop icon.
- It installs **side by side** with older BRIM versions, so nothing you already have is
  overwritten. Uninstall 2.x from *Add or remove programs* whenever you like.
- Windows SmartScreen may warn you because the installer is not signed with a paid
  code-signing certificate yet. Choose **More info → Run anyway**. If you prefer, check the
  SHA-256 in [`SHA256SUMS.txt`](../SHA256SUMS.txt) first (section 6).

## 2. Add your API key — this is the only setup step

**BRIM 3.2 ships with no API key inside it.** You bring your own. That is deliberate: the
key is yours, it is billed to your account, and nothing about your usage goes through me.

On first launch you will see a single screen asking for a key.

1. Press **Get a key from Notrack AI** (opens `notrack.ai` in your browser) and create a key.
2. Paste it into the key field.
3. Press **Test key**. BRIM sends one tiny request and tells you *"Key works — 1 model
   available"* or exactly what the provider said if it does not.
4. Press **Continue**. Your key is stored **encrypted by Windows** (DPAPI, via Electron
   `safeStorage`) in your own user profile. It never leaves this PC except as the
   `Authorization` header of your own model calls.

Prefer a different provider — OpenAI, Anthropic, Gemini, OpenRouter, Groq, xAI, DeepSeek, or
a local **Ollama** (no key needed)? Open **Models** in the left sidebar, pick the provider,
paste its key, then **Test** and **Discover models**. You can keep several connected and
switch per conversation with the model pill at the top right.

> If you skip this step, the app tells you so instead of pretending: Chat shows
> *"Add your API key to start"* and Models shows *"No API key yet — BRIM has no model to
> talk to."* Nothing is silently borrowed, and nothing is billed to anyone but you.

## 3. The three surfaces

| Where | What it is | Touches your computer? |
| --- | --- | --- |
| **BRIM Chat Inter** | Conversation only. Talk, ask for an image, ask for a file. | **No terminal, by design** — it says so. |
| **Chat** (default) | The agent. Real commands, real output, real exit codes. | **Yes** |
| **BRIM Code** | The same agent, pinned to the **project folder** you opened, next to the editor. | **Yes** — working directory = that folder. |

Chat and Code are the same engine; Code simply hands it the folder you are editing.

## 4. What BRIM is told — its brain prompt

Every request carries a **two-part brain prompt** before your message. It is the same for
every provider and every key you add — Notrack, OpenAI, Anthropic, Gemini, OpenRouter, Groq,
xAI, DeepSeek, or a local Ollama.

| Part | What it is | Size |
| --- | --- | --- |
| **PART I — BRIM OPERATING PROMPT** | One merged document, 14 sections: core principles; understanding the task; adapting effort, planning and reasoning; the 8-step operating loop (define → investigate → plan → execute → observe → adapt → verify → deliver); tool and environment discipline; knowledge and uncertainty; missing dependencies; troubleshooting; real implementation standards; verification and quality gates; safety and change control; communication; long-task context; definition of done and final self-check. | ~13,300 chars (~3,300 tokens) |
| **PART II — this machine** | Added per call: your shell, working directory, hostname, local time, approval mode, reach (full computer vs approved folders), and the `brim:run` / `brim:read` / `brim:write` / `brim:list` / `brim:image` protocol that lets it act. | ~1,500 chars |

**You can read it inside the app:** Settings → **AI** → *BRIM's brain prompt*, with a Copy
button. Nothing is hidden from you.

What this buys you in practice: it verifies before it claims, it does not fabricate command
output, it fixes the cause instead of hiding the symptom, it keeps working through ordinary
obstacles, and it tells you what is untested instead of pretending. What it does **not** do
is make a small model into a large one — the prompt raises discipline and reliability, not
raw capability. A weak model with a great prompt is still a weak model.

3.2 first shipped this as two overlapping prompts (~19,200 chars). They were merged into one
document that keeps every distinct rule — the test suite samples 44 of them from both originals
and fails the build if any disappears. Cost now: ~13,300 characters (~3,300 tokens) on every
request, roughly 30% less than the pair, and it is not duplicated anywhere.

## 5. What it actually does

- **Real shell, real output.** Every command card shows the command, a risk badge, elapsed
  time, exit code and the real stdout/stderr. No CLIXML, no PowerShell XML noise.
- **Approval gate.** In the default *"Acts, asks when risky"* mode, commands that match BRIM's
  high-risk rules stop and wait for **Approve**. The rules are pattern-based and do not catch
  everything: ordinary deletes, package installs and PowerShell commands such as `Remove-Item`
  can run **without asking**. Choose **Ask for every command** to approve each one. File
  reads and writes by the agent do not ask in any mode. Check **Terminal** or
  **BRIM Control** for the audit trail.
- **Full computer, or only approved folders.** You choose the reach in Settings. *Approved
  folders* limits the folder the agent starts in. It is not a sandbox: a command can still
  name a path somewhere else.
- **Images and files.** Ask for a picture and it generates one; ask for a file and it writes
  it where you can open it. Chat Inter can do both without any terminal access. Image prompts
  are sent to Pollinations, a free third-party image service.
- **It does what you ask.** A greeting gets a greeting. Only a request becomes work.

## 6. Verify what you downloaded

```
SHA-256   897683adf62fc5e13a361fc75be0932474fca0747d99fa6a52e4c421293796dc
size      86,250,657 bytes  (82.3 MB)
```

On Windows: `certutil -hashfile BRIM-AI-3.2-Setup-3.2.0.exe SHA256`
On macOS/Linux: `sha256sum BRIM-AI-3.2-Setup-3.2.0.exe`

The installer also contains no API key of any kind — you can confirm that without running
it by unpacking it with 7-Zip and looking inside `resources/app.asar`.

## 7. If something goes wrong

- **"Key was rejected"** — the provider refused it. Re-copy the key; make sure you did not
  paste a key from a different provider into the Notrack field.
- **"No model connected"** — press **Test** in Models; if it fails, the key or the network
  is the problem, not BRIM.
- **A command was refused** — read the card: it names the reason (for example a risky command,
  a starting folder outside your approved list, or the terminal being switched off in Settings).
- **Everything else** — [open an issue](https://github.com/Patrineu22/HHH/issues) with your Windows version,
  what you asked for and what happened. Never post your API key.

---

### Honest limits of this release

- The installer is **not code-signed**, so SmartScreen will warn once. The SHA-256 above is
  how you check the file is the one I built.
- Verified on Windows 10 and 11 x64 in per-user mode. Windows ARM and 32-bit are not built.
- The agent runs commands *for real*. Start with **Ask for every command**, keep backups, and
  loosen the setting only when you trust how it behaves.
