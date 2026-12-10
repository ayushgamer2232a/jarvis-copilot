<div align="center">
  <img src="assets/header.svg" alt="JARVIS" width="100%" />
</div>

<p align="center">
  <a href="https://readme-typing-svg.demolab.com?font=Fira+Code&pause=900&color=60A5FA&center=true&width=640&lines=Voice-first+AI+copilot;Opens+any+app+by+voice;Clips+live+streams+automatically;Edits+video+%26+images;Face+swap+locally;Now+on+Windows+%2B+Linux">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&pause=900&color=60A5FA&center=true&width=640&lines=Voice-first+AI+copilot;Opens+any+app+by+voice;Clips+live+streams+automatically;Edits+video+%26+images;Face+swap+locally;Now+on+Windows+%2B+Linux" alt="Typing animation" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%2F11-2563EB?style=for-the-badge&logo=windows&logoColor=white" alt="Windows" />
  <img src="https://img.shields.io/badge/Linux-x64-FACC15?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Electron-47848F?style=for-the-badge&logo=electron&logoColor=white" alt="Electron" />
  <img src="https://img.shields.io/github/downloads/ayushgamer2232a/jarvis-copilot/total?style=for-the-badge&color=1d4ed8" alt="Downloads" />
  <img src="https://img.shields.io/github/v/release/ayushgamer2232a/jarvis-copilot?style=for-the-badge&color=2563EB" alt="Latest release" />
</p>

<p align="center">
  <a href="https://github.com/ayushgamer2232a/jarvis-copilot/releases/latest/download/JARVIS.exe">
    <img src="https://img.shields.io/badge/⬇_DOWNLOAD_FOR_WINDOWS-2563EB?style=for-the-badge&logo=windows&logoColor=white" alt="Download JARVIS for Windows" />
  </a>
  <a href="https://github.com/ayushgamer2232a/jarvis-copilot/releases/latest/download/JARVIS-linux-x64.tar.gz">
    <img src="https://img.shields.io/badge/⬇_DOWNLOAD_FOR_LINUX-FACC15?style=for-the-badge&logo=linux&logoColor=black" alt="Download JARVIS for Linux" />
  </a>
</p>

<p align="center"><b>Portable EXE / Linux tarball · No install · Free Gemini key · Auto-update checks from GitHub Releases</b></p>

<p align="center">📱 Phone-only version (no PC needed): <a href="https://ayushgamer2232a.github.io/jarvis-mobile/app.html">JARVIS Mobile</a></p>

---

## ⚡ Quick start

**Windows**
1. Download **JARVIS.exe** from the button above (or [latest release](https://github.com/ayushgamer2232a/jarvis-copilot/releases/latest)).
2. Double-click it. If SmartScreen warns, click **More info → Run anyway** (personal build, unsigned).
3. Get your **free** brain key at [aistudio.google.com/apikey](https://aistudio.google.com/apikey) (Google account, no card) → paste it in **Settings → Save & connect**.
4. Talk: tap **Ctrl** once, speak, tap again to send — works even in the background.

**Linux (x64)**
1. Download **JARVIS-linux-x64.tar.gz** from the button above and extract it.
2. Run `chmod +x run-jarvis.sh jarvis && ./run-jarvis.sh` — or `chmod +x install-jarvis.sh && ./install-jarvis.sh` to add a menu entry and the `jarvis` command.
3. Paste your free Gemini key in **Settings**.
4. From any app, press **Ctrl+Space** to talk, and **Ctrl+Space** again to send.

## ✨ Features

| Area | What JARVIS does |
|---|---|
| 💬 Chat (ChatGPT-style) | Multiple saved conversations, sidebar with search, **+ New chat** (also in the title bar / phone header), tap to reopen |
| 🎙️ Voice | Windows: tap **Ctrl** anywhere. Linux: **Ctrl+Space** anywhere. Synced replies (text appears as he starts speaking) |
| 🖥️ Open anything | “open roblox”, “open discord and obs”, “search tecno gamers” — installed apps, Start Menu on Windows, `.desktop` apps on Linux, websites |
| 🎬 Clipper | Paste a live link → manual clip by timestamp, or **auto-find best highlights** from a 3–4 hr stream — captions only for the streamer’s voice (game/music captions filtered out) |
| ✂️ Advanced editor | Trim, crop/resize (9:16 vertical for Shorts!), speed/slow-mo, reverse, rotate/flip, fades, color (B&W, brightness…), volume/mute, text & watermark overlays, GIF, extract audio, compress, convert, join clips, frame capture |
| 😀 Face swap | Attach source video + your selfie, say “remove his face and add mine” — swaps locally with OpenCV (nothing uploaded) |
| 🎨 Create | Generate images & videos from text (Pollinations / LTX — no-watermark routes), previews in chat |
| 📎 Attachments (like Claude) | Drag & drop or paste videos, images, PDFs, audio, text/code — JARVIS analyzes them |
| 📱 Mobile | **Phone-only web app** (no PC) or same-Wi-Fi / public link from the PC app (Settings → Media) — perfect-fit ratio, big touch buttons |
| 🔄 Updates | Checks GitHub Releases on startup; Windows downloads + replaces itself, Linux opens the new tarball |

## 🐧 Linux notes

- Portable **tar.gz** for x64 distributions with glibc 2.28+ (Ubuntu 20.04+, Debian 11+, Fedora 33+, Mint 20+, Pop!_OS 20.04+).
- Launcher uses `--no-sandbox` so it starts without extra setup. If you prefer the sandbox, run the installed copy as a normal user with a properly owned `chrome-sandbox`.
- Apps are found through `.desktop` entries and `PATH`; websites open in Chrome, Edge, Firefox, or your default browser.
- Optional tools for clipper/editor/face swap/share tunnel:
  `sudo apt install ffmpeg yt-dlp python3-opencv python3-numpy openssh-client`
- Chat, voice, local app/site commands, screenshots and the phone server work without those extras.

## 🛠️ Tech stack

| Layer | Tech |
|---|---|
| Desktop shell | Electron · Node.js main process · portable Windows build + Linux x64 tarball |
| AI brains | Google Gemini (free tier) · Anthropic Claude · OpenCode Zen free models — your own keys, stored locally |
| Voice | Gemini speech-to-text · Microsoft Edge neural TTS · Win32 low-level keyboard hook (Windows) / global accelerator (Linux) |
| Video | yt-dlp · ffmpeg — bundled on Windows, system packages on Linux |
| Face swap | Python + OpenCV + YuNet face detection (local, CPU) |
| Image / video gen | Pollinations (keyed, watermark-free) · LTX-Video Space (free) · Gemini image |
| Mobile | Responsive PWA served by the PC, plus a standalone GitHub Pages app that runs fully on the phone |
| Updates | `releases/latest` redirect check (no API rate limits), portable self-replace + restart on Windows |

## 📱 Phone access

**No PC needed:** [ayushgamer2232a.github.io/jarvis-mobile/app.html](https://ayushgamer2232a.github.io/jarvis-mobile/app.html) — chat, voice, search, images and saved chats run on the phone with a free Gemini key. Add to Home Screen.

**From this PC:** keep JARVIS open → **Settings → Media → Share to phone (internet link)** → copy the link + pairing code → open on any network, enter the code once.

## 🔐 Privacy

- API keys live only in the app’s config on your computer (and, for the mobile web app, on that device).
- Face swap and editing run locally. AI chat sends your prompt to the provider you configured.
- No telemetry. No account needed for JARVIS itself.

## 📋 Requirements

- Windows 10/11 (64-bit) **or** Linux x64 (glibc 2.28+), internet for AI/cloud features
- A free Google Gemini key (or Claude/OpenCode key) — your choice in Settings
- Optional on Windows: Python 3.12 + `pip install opencv-python numpy` **only** for face swap
- Optional on Linux: `ffmpeg yt-dlp python3-opencv python3-numpy openssh-client`
- Optional: free Pollinations key for instant clean images; a free Hugging Face token also works

## 🔄 Auto-updates

JARVIS checks `releases/latest` at startup. On Windows a newer version shows a toast — **Settings → App updates → Download & install** replaces the app and restarts it. On Linux the same check opens the release page so you can grab the new tarball.

---

<p align="center">Made for gamers & creators 🎮 · Press <b>Ctrl</b> (Windows) or <b>Ctrl+Space</b> (Linux) and talk to JARVIS anywhere</p>
