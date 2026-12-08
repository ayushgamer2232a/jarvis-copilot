<div align="center">
  <img src="assets/header.svg" alt="JARVIS" width="100%" />
</div>

<p align="center">
  <a href="https://readme-typing-svg.demolab.com?font=Fira+Code&pause=900&color=60A5FA&center=true&width=640&lines=Voice-first+AI+copilot;Opens+any+app+by+voice;Clips+live+streams+automatically;Edits+video+%26+images;Face+swap+locally">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&pause=900&color=60A5FA&center=true&width=640&lines=Voice-first+AI+copilot;Opens+any+app+by+voice;Clips+live+streams+automatically;Edits+video+%26+images;Face+swap+locally" alt="Typing animation" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%2F11-2563EB?style=for-the-badge&logo=windows&logoColor=white" alt="Windows" />
  <img src="https://img.shields.io/badge/Electron-47848F?style=for-the-badge&logo=electron&logoColor=white" alt="Electron" />
  <img src="https://img.shields.io/github/downloads/ayushgamer2232a/jarvis-copilot/total?style=for-the-badge&color=1d4ed8" alt="Downloads" />
  <img src="https://img.shields.io/github/v/release/ayushgamer2232a/jarvis-copilot?style=for-the-badge&color=2563EB" alt="Latest release" />
</p>

<p align="center">
  <a href="https://github.com/ayushgamer2232a/jarvis-copilot/releases/latest/download/JARVIS.exe">
    <img src="https://img.shields.io/badge/⬇_DOWNLOAD_JARVIS_FOR_WINDOWS-2563EB?style=for-the-badge&logo=windows&logoColor=white" alt="Download JARVIS for Windows" />
  </a>
</p>

<p align="center"><b>Portable EXE · No install · Free Gemini key · Auto-updates from GitHub Releases</b></p>

---

## ⚡ Quick start

1. Download **JARVIS.exe** from the button above (or [latest release](https://github.com/ayushgamer2232a/jarvis-copilot/releases/latest)).
2. Double-click it. If SmartScreen warns, click **More info → Run anyway** (personal build, unsigned).
3. Get your **free** brain key at [aistudio.google.com/apikey](https://aistudio.google.com/apikey) (Google account, no card) → paste it in **Settings → Save & connect**.
4. Talk: tap **Ctrl** once, speak, tap again to send — works even in the background.

## ✨ Features

| Area | What JARVIS does |
|---|---|
| 💬 Chat (ChatGPT-style) | Multiple saved conversations, sidebar with search, **+ New chat**, tap to reopen |
| 🎙️ Voice | Tap **Ctrl** anywhere to talk (system-wide), synced replies (text appears as he starts speaking — not seconds late) |
| 🖥️ Open anything | “open roblox”, “open discord and obs”, “search tecno gamers”, any installed app / Start Menu / Store app |
| 🎬 Clipper | Paste a live link → manual clip by timestamp, or **auto-find best highlights** from a 3–4 hr stream — captions only for the streamer’s voice (game/music captions filtered out) |
| ✂️ Advanced editor | Trim, crop/resize (9:16 vertical for Shorts!), speed/slow-mo, reverse, rotate/flip, fades, color (B&W, brightness…), volume/mute, text & watermark overlays, GIF, extract audio, compress, convert, join clips, frame capture |
| 😀 Face swap | Attach source video + your selfie, say “remove his face and add mine” — swaps locally with OpenCV (nothing uploaded) |
| 🎨 Create | Generate images & videos from text (Pollinations / LTX — no watermark routes), previews in chat |
| 📎 Attachments (like Claude) | Drag & drop or paste videos, images, PDFs, audio, text/code — JARVIS analyzes them |
| 📱 Mobile | Same Wi-Fi link **or** public internet link (Settings → Media) — full mobile UI, perfect-fit ratio, big touch buttons |
| 🔄 Auto-update | Checks GitHub Releases on startup; one click downloads + installs + restarts |

## 🛠️ Tech stack

| Layer | Tech |
|---|---|
| Desktop shell | Electron (portable Windows build) · Node.js main process |
| AI brains | Google Gemini (free tier) · Anthropic Claude · OpenCode Zen free models — your own keys, stored locally |
| Voice | Gemini speech-to-text · Microsoft Edge neural TTS · system-wide Ctrl-tap hook (Win32 low-level keyboard) |
| Video | yt-dlp (bundled) · ffmpeg (bundled) — clipping, editing, thumbnails |
| Face swap | Python + OpenCV + YuNet face detection (local, CPU) |
| Image / video gen | Pollinations (keyed, watermark-free) · LTX-Video Space (free) · Gemini image |
| Mobile | Responsive web UI served by the PC (LAN + optional public tunnel), installable PWA |
| Updates | GitHub Releases API — `releases/latest` check, portable self-replace + restart |

## 📱 Phone access

1. Keep this PC on with JARVIS open.
2. **Settings → Media → Share to phone (internet link)** → copy the link + pairing code.
3. Open the link on your phone (any network), tap Continue on the warning page if shown, enter the code once, then **Add to Home Screen**.

## 🔐 Privacy

- API keys live only in the app’s config on your PC (and, for the mobile web version, on that device).
- Face swap and editing run locally. AI chat sends your prompt to the provider you configured.
- No telemetry. No account needed for JARVIS itself.

## 📋 Requirements

- Windows 10/11 (64-bit), internet for AI/cloud features
- A free Google Gemini key (or Claude/OpenCode key) — your choice in Settings
- Optional: Python 3.12 + `pip install opencv-python numpy` **only** for face swap
- Optional: free Pollinations key for instant clean images; a free Hugging Face token also works

## 🔄 Auto-updates

JARVIS checks `releases/latest` on this repository at startup. When a newer version exists you’ll get a toast — open **Settings → App updates → Download & install**, and JARVIS updates itself and restarts. No reinstalling by hand.

---

<p align="center">Made for gamers & creators 🎮 · Press <b>Ctrl</b> and talk to JARVIS anywhere</p>
