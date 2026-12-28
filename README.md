# Alphabets

**Dictate anywhere on your Mac. Hold Fn, speak, release, and your words are typed where the cursor is.**

[![Latest release](https://img.shields.io/github/v/release/srinivasan-fh/alphabets-releases?label=latest&color=7c3aed)](https://github.com/srinivasan-fh/alphabets-releases/releases/latest)
![macOS 14+](https://img.shields.io/badge/macOS-14%2B-black)
![Apple silicon](https://img.shields.io/badge/Apple%20silicon-M1%20or%20later-black)

This repository hosts Alphabets downloads and its automatic update feed. It contains no source code.

---

## Install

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

## First-time setup

1. Alphabets appears in the menu bar (top right).
2. Allow **Microphone**, **Speech Recognition** and **Accessibility** when asked.
3. In **System Settings › Keyboard**, set **Press 🌐 key to** › **Do Nothing**.

If Fn does nothing, open **System Settings › Privacy & Security › Accessibility** and turn Alphabets off and on again.

## Use

| Action | How |
|---|---|
| Dictate | Hold **Fn**, speak, release |
| Hands-free | Double-tap **Fn**; tap again to stop |
| Notes, Stats, Meeting notes | Menu bar icon |
| Names and work terms | Menu bar icon › **Vocabulary…** |
| Fix a problem | Menu bar icon › **Voice Doctor…** › **Save Diagnostics** |

The first time, Alphabets downloads its accurate speech engine (about 470 MB) in the background. You can dictate straight away; accuracy improves once it is ready.

## Updates

Alphabets updates itself. It checks every 6 hours and installs only when you aren't dictating. To check now: menu bar icon › **Check for Updates…**

## Privacy

- Speech is recognised on your Mac. On macOS before 26, Apple's speech service may be used when on-device recognition isn't available for your language.
- The optional AI rewrite uses Apple Intelligence on your Mac, or Claude if you choose it (then the text is sent to Anthropic).

## Requirements

- Mac with Apple silicon (M1 or later)
- macOS 14 or later; macOS 26 recommended for the accurate speech engine
- About 1 GB of free disk space

## Uninstall

Quit Alphabets from its menu, then delete **Alphabets** from Applications.

## Acknowledgements

- [NVIDIA Parakeet](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3): speech recognition model (CC BY 4.0)
- [FluidAudio](https://github.com/FluidInference/FluidAudio): runs Parakeet on the Mac (Apache 2.0)
- [Sparkle](https://sparkle-project.org): automatic updates (MIT)
