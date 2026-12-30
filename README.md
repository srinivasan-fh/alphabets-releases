<p align="center">
  <img src="assets/icon.png" width="128" alt="Alphabets icon">
</p>

<h1 align="center">Alphabets</h1>

<p align="center"><b>Dictate anywhere on your Mac.</b><br>Hold Fn, speak, release, and your words are typed where the cursor is.</p>

<p align="center">
  <a href="https://github.com/srinivasan-fh/alphabets-releases/releases/latest"><img src="https://img.shields.io/github/v/release/srinivasan-fh/alphabets-releases?label=latest&color=7c3aed&style=for-the-badge" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/macOS-14%2B-0a84ff?style=for-the-badge&logo=apple&logoColor=white" alt="macOS 14+">
  <img src="https://img.shields.io/badge/Apple%20silicon-M1%2B-ff9f0a?style=for-the-badge" alt="Apple silicon">
  <img src="https://img.shields.io/badge/updates-automatic-30d158?style=for-the-badge" alt="Automatic updates">
  <img src="https://img.shields.io/github/downloads/srinivasan-fh/alphabets-releases/latest/Alphabets.zip?label=downloads&color=ec4899&style=for-the-badge&logo=github" alt="Downloads">
</p>

<p align="center">
  <a href="https://github.com/srinivasan-fh/alphabets-releases/releases/latest/download/Alphabets.zip"><b>⬇️ Download Alphabets</b></a>
</p>

---

## 📦 Install

### Option 1: Terminal (recommended)

Open **Terminal** and paste:

```sh
curl -fsSL https://github.com/srinivasan-fh/alphabets-releases/releases/latest/download/install.sh | sh
```

It downloads the latest version, copies it to **Applications** and opens it.

### Option 2: Download

1. Download **[Alphabets.zip](https://github.com/srinivasan-fh/alphabets-releases/releases/latest/download/Alphabets.zip)** and open it. An **Alphabets** folder appears in Downloads.
2. Double-click **install.command**. macOS blocks it the first time, because the app isn't notarised by Apple.
3. Open **System Settings › Privacy & Security**, scroll down, click **Open Anyway** next to "install.command", and confirm.

Or run it from Terminal instead of steps 2 and 3:

```sh
sh ~/Downloads/Alphabets/install.command
```

## ⚙️ First-time setup

1. Alphabets appears in the menu bar (top right).
2. Allow **Microphone**, **Speech Recognition** and **Accessibility** when asked.
3. In **System Settings › Keyboard**, set **Press 🌐 key to** › **Do Nothing**.

If Fn does nothing, open **System Settings › Privacy & Security › Accessibility** and turn Alphabets off and on again.

## 🎙️ Use

| Action | How |
|---|---|
| Dictate | Hold **Fn**, speak, release |
| Hands-free | Double-tap **Fn**; tap again to stop |
| Live Typing | Menu bar icon › **Live Typing** (on/off) |
| Notes (with Stats), Meeting notes | Menu bar icon |
| Apps (write books, resumes, letters, reports…) | Menu bar icon › **Apps** |
| Names and work terms | Menu bar icon › **Vocabulary…** |
| Noise Filter (on by default) | Menu bar icon › **Noise Filter** |
| Fix a problem | Menu bar icon › **Voice Doctor…** › **Save Diagnostics** |

## 🚀 Advanced Engine (optional)

Alphabets works straight after install with Apple's speech engine. For more accurate dictation and Live Typing, download the **Advanced Engine**: NVIDIA's speech models, about 1.1 GB, running on your Mac.

- **Download it:** say **Download** when Alphabets offers it after install, or choose menu bar icon › **Download Advanced Engine…** at any time.
- **While it downloads:** keep dictating with Apple's engine. A green wave in the dictation bar shows the progress, then green stripes while it loads.
- **When ready:** it is used automatically and the menu item disappears.
- Works on **macOS 14 or later**.

## 🎧 Noise Filter

Clears fan, AC and hum noise from your mic (about a fifth fewer mistakes in testing) and doesn't change clean speech. It works only on the mic: music or calls in your speakers or headset stay at full volume and quality. Turn it off from the menu bar icon › **Noise Filter** if people talking right next to you get typed.

## ✍️ Apps: a built-in writer

Write books, poems, stories, resumes, letters, reports, contracts, invoices and more. Hold Fn and speak: your words go straight onto the page, and stay out of Notes.

- **200+ templates** in 19 categories (careers, academic, business, legal, finance, marketing, tech, medical, creative…), with search.
- **Favourites:** star any template. The start screen shows your favourites and most-used templates first.
- **Books, page by page:** start on the cover, then use **+ Add Page** for copyright, contents, chapters, conclusion, appendix, index, back cover… Each part lands in the right place on its own page.
- **Real pages:** paper-white A4/Letter pages on screen. PDF and print match page for page.
- **Rich editing:** styles, fonts, colours, highlight, alignment, lists, line spacing, pictures, find and spell check. Word count and reading time.
- **8 app families:** each kind of document looks and works like its own app.
  - Writer, Script, Poetry, Legal, Finance, Business, Medical, Academic.
  - Each has its own paper, font and colour, plus tools in the sidebar: word goals, scene list, syllable count, numbered clauses, live invoice totals, action items, section checklist, citations.
- **Edit by voice:** "select the second paragraph, third line", "make the first paragraph centred", "bold and italic", "make the title bigger", "delete the third paragraph", "undo that", "scratch that", "new section", "new scene".
- **Fill in the blanks:** Tab or "next" jumps to the next [placeholder].
- **AI helpers:** rewrite a selection ("make it formal"), compare 3 versions, turn a brain dump into summary, tasks and draft, or copy the header from your last document.
- **Speak first:** on the start screen, say what you need and matching templates are suggested.
- **Export:** Word (.docx), PDF, RTF, Markdown or plain text, or print. A quick check warns about blanks and personal details first.
- Documents save automatically on your Mac.

## ⌨️ Live Typing

Watch your words appear in any app **while you speak**, not after you release Fn.

- **Smooth:** words are added one after another and never jump or rewrite themselves.
- **Accurate:** with the Advanced Engine, uses NVIDIA's streaming speech model on your Mac (about 1.5% wrong words in testing).
- **Pauses:** stop for a moment and the last word is typed straight away.
- **Numbers written properly:** "five hundred and twenty dollars" → **$520**, "three thirty pm" → **3:30 PM**, "two point five gigabytes" → **2.5 GB**. Everyday words like "one of the team" stay as words.
- **Release:** only the last words are added, about 0.3 s after you let go.
- **Safe:** if you switch app, click or type while dictating, typing stops and the dictation goes to the clipboard (paste with ⌘V). It never types into password fields.

Turn it on from the menu bar icon › **Live Typing**. It works with Apple's engine, and becomes far more accurate with the Advanced Engine.

## 🔄 Updates

Alphabets updates itself. It checks every 6 hours and installs only when you aren't dictating. To check now: menu bar icon › **Check for Updates…**

## 🔒 Privacy & Security

- Speech is recognised on your Mac; audio is never uploaded or saved. On macOS before 26, Apple's speech service may be used when on-device recognition isn't available for your language.
- The optional AI rewrite runs on your Mac (Apple Intelligence, Ollama), or sends the text to the provider you choose (Claude, OpenAI, Gemini, Grok).
- Code-signed with Hardened Runtime; updates are signature-checked. Not notarized by Apple, so approve it once with **Open Anyway**.
- Meeting transcription records other people: get their consent where the law requires it.

**Please read [SECURITY.md](SECURITY.md) before installing:** permissions, data handling, open-source components, known vulnerabilities and disclaimer. Licences: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## 💻 Requirements

- Mac with Apple silicon (M1 or later)
- macOS 14 or later
- About 2 GB of free disk space with the Advanced Engine

## 🗑️ Uninstall

Quit Alphabets from its menu, then delete **Alphabets** from Applications. To remove its data and speech models too:

```sh
rm -rf ~/Library/Application\ Support/voice-function ~/Library/Logs/voice-function
cd ~/Library/Application\ Support/FluidAudio/Models && rm -rf parakeet-tdt-0.6b-v3 nemotron-streaming silero-vad
defaults delete dev.local.voice-function
```
