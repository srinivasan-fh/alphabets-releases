# Security & Privacy

Please read this before installing Alphabets. It explains what the app can access, where your words go, how it is built and updated, and what it does not promise.

_Last reviewed: 30 December 2026, for Alphabets 1.25._

## What Alphabets can access, and why

| Permission | Why it is needed |
|---|---|
| Microphone | To hear you while you hold the dictation key. The mic is used only while you dictate, and stays warm for 8 seconds afterwards so the next dictation starts instantly. |
| Speech Recognition | To turn your voice into text with Apple's speech engine. |
| Accessibility | To notice the dictation key, to type or paste the text into the app you are using, to check a paste landed, and to read names on screen for better recognition. In Chrome-based browsers it turns on the browser's accessibility mode so web text boxes (and password boxes) can be seen. |
| Screen & System Audio Recording (optional) | Only for meeting transcription, to hear the other people on a call. |

Alphabets does not record keystrokes. It watches only its own dictation key and Option + Enter.

## Where your words go

- **Speech recognition happens on your Mac.** This covers Apple's on-device engine, NVIDIA Parakeet and NVIDIA Nemotron. Audio is not uploaded and not saved.
- **macOS before 26:** Apple's older speech engine may send audio to Apple when on-device recognition isn't available for your language.
- **AI rewrite is optional and off by default.**
  - **Built-in** (Apple Intelligence) and **Ollama** run on your Mac.
  - **Claude, OpenAI, Gemini or Grok** send the dictated text to that company, under its own terms and privacy policy, plus up to 60 names and terms read from the window you are dictating into (to fix misheard names). IDs, codes and key-like strings are left out.
  - API keys are stored in your macOS Keychain.
- **Text dictated into a password field is never saved** to history, and is kept off other devices and out of clipboard managers.
- **Notes and history are saved only on your Mac,** in `~/Library/Application Support/voice-function/`. They are not encrypted beyond your Mac's own protection (FileVault).
- **Logs** (`~/Library/Logs/voice-function/`) record timings and errors, not what you said.
- **The clipboard is used only for a moment to paste.**
  - The text is marked as temporary and kept off Universal Clipboard, so clipboard managers and your other Apple devices don't keep it.
  - Your previous clipboard is put back afterwards.
- **Diagnostics** (Voice Doctor › Save Diagnostics) create a zip on your Desktop with logs and Mac details. Nothing is sent anywhere unless you share the zip yourself.

## Downloads

These are downloaded from Hugging Face over HTTPS and stored in `~/Library/Application Support/FluidAudio/Models/`:

- **Always:** Silero VAD (about 1 MB).
- **Only if you choose Download Advanced Engine:**
  - NVIDIA Parakeet TDT 0.6B v3 (about 470 MB)
  - NVIDIA Nemotron Streaming 0.6B (about 600 MB)

## How the app is built and updated

- **Signing:** the app is code-signed and uses Apple's Hardened Runtime, which blocks code injection.
- **Notarization:** the app is **not notarized by Apple**, so macOS asks you to approve it once in System Settings › Privacy & Security › **Open Anyway**.
- **Installer:** `install.sh` downloads the app from this repository over HTTPS and checks its code signature and developer team before installing. It refuses an app that was changed or signed by anyone else.
- **Updates:** updates use [Sparkle](https://sparkle-project.org) 2.11.1. They are fetched over HTTPS and installed only if their EdDSA signature matches the developer's key.

## Open-source components and known vulnerabilities

Alphabets uses the open-source components listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). They were checked against the GitHub Security Advisory database on 29 December 2026:

| Component | Version | Known vulnerabilities |
|---|---|---|
| Sparkle | 2.11.1 | None open. The advisories against 2.9.x and 2.10.x are fixed in this version. Alphabets also doesn't use the affected features (delta updates, `.pkg` updates, sandboxed hosts). |
| FluidAudio | 0.18.4 | None published |
| NeMo text processing | 0.3.4 | None published |
| Speech models | see notices | Model files are data, not code; they run inside Apple's Core ML. |

If a vulnerability is found in a component, it will be fixed in an update and listed here.

## Disclaimer

- Alphabets is provided **"as is", without warranty of any kind**. Use it at your own risk.
- **Speech recognition and AI rewrite can be wrong.** Always review text before you send it, especially for medical, legal, financial or safety-critical use.
- **Don't dictate passwords or secrets.** Dictated text is typed or pasted like normal typing.
- **Recording other people:** meeting transcription records the other people on a call. Many countries and states require everyone's consent before a conversation is recorded or transcribed. You are responsible for getting that consent and for following the laws and workplace policies that apply to you.
- When you choose an online AI provider, its terms and data practices apply to the text you send.

## Reporting a vulnerability

Please report security issues privately via this repository's **Security › Report a vulnerability** page, not as a public issue. You will get a reply as soon as possible, and fixes are shipped through the automatic updater.
