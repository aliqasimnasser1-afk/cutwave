<div align="center">

<img src="app/icon.svg" width="88" alt="Cutwave logo" />

# Cutwave

**Trim, compress and extract audio from video, right in your browser.**

قص الفيديو والصوت وضغطهم داخل المتصفح، وملفاتك لا تغادر جهازك.

[**Open the app ↗**](https://cutwave-rose.vercel.app)

<img src="docs/screenshot.jpg" width="820" alt="Cutwave home screen with the file drop area" />

</div>

## Features

- **Private:** files are processed on your device and never uploaded
- **Large files:** reads the file straight from disk, so files of several GB can be opened
- **Volume control:** 0% to 300%, with a live preview
- **Drag and drop**, on mobile and desktop
- **Installable (PWA):** keeps working offline after the first use
- **Share** the result directly from your phone
- Dark and light theme, Arabic interface

## Modes

| Mode | What it does | Re-encodes video? |
|---|---|---|
| **Fast** | Cuts in seconds and keeps the original quality; the start can shift slightly to the nearest keyframe | No |
| **Precise** | Cuts exactly where you choose | Yes |
| **Compress** | Fits the clip to a target size: 10, 16, 25 or 50 MB, or your own | Yes |
| **Audio** | Extracts the sound as MP3 | No video output |

## How it works

Cutwave picks the fastest engine your browser supports, and falls back when one fails:

1. **WebCodecs** (through [Mediabunny](https://mediabunny.dev)) uses your hardware encoder for precise cuts and compression.
2. **Multi-threaded [ffmpeg.wasm](https://github.com/ffmpegwasm/ffmpeg.wasm)** takes over if WebCodecs is missing, fails, or misses the target size.
3. **Single-threaded ffmpeg.wasm** works everywhere, and also handles fast cuts and audio.

## Run locally

Requires Node.js 20.9 or newer.

```bash
git clone https://github.com/aliqasimnasser1-afk/cutwave.git
cd cutwave
npm install      # also copies the ffmpeg files into public/
npm run dev      # http://localhost:3000
```

On Windows you can double-click `start.bat` instead.

> **Hosting it yourself?** Keep the `Cross-Origin-Opener-Policy` and `Cross-Origin-Embedder-Policy` headers from `next.config.ts`. Multi-threaded ffmpeg needs them.

## Project structure

| Path | Purpose |
|---|---|
| `components/Cutter.tsx` | Main screen: file input, player, modes and export |
| `components/Timeline.tsx` | Start and end selection |
| `lib/engines.ts` | WebCodecs and ffmpeg engines, with the fallback logic |
| `public/sw.js` | Offline support |
| `scripts/copy-ffmpeg.mjs` | Copies the ffmpeg files after install |

## Built with

Next.js · React · TypeScript · Mediabunny · ffmpeg.wasm
