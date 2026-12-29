 # ytmax

A fast, zero-setup YouTube video & audio downloader for Windows (CLI + Windows Forms GUI) built around **yt-dlp**, **aria2c**, **ffmpeg**, and **deno**.

It automatically downloads and caches all required binaries on the first run and downloads videos in maximum available quality at maximum connection speed, with a real-time progress bar and live speed telemetry.

## Features

- **Real-Time Progress Bar & Telemetry (GUI)** — Displays live percentage (0.1% precision), current download speed (MB/s), peak speed, downloaded/total file size, ETA, current stage (downloading / ffmpeg merging), and live progress directly in the Windows title bar & taskbar.
- **Maximum Download Speed** — Multi-threaded acceleration with automatic `aria2c` integration (up to 16 connections per server / 32 split segments), parallel DASH/HLS fragment downloading (`--concurrent-fragments 16` or `32`), and YouTube throttling bypass (`--http-chunk-size 10M`).
- **Four Speed Modes** — `max16` (16 threads + aria2c, default), `ultra32` (32 threads + aria2c), `fast16` (native yt-dlp 16 fragments), and `normal` (single stream).
- **Maximum Quality & Format Control** — Download `best`, `2160p (4K)`, `1440p`, `1080p`, `720p`, or `480p` into `mp4`, `mkv`, or `webm`, extract audio-only tracks, and automatically embed metadata, thumbnails, and subtitles.
- **Zero Manual Setup** — Automatically fetches `yt-dlp.exe`, `ffmpeg.exe`, `ffprobe.exe`, `deno.exe`, and `aria2c.exe` into the local `bin\` folder.
- **Persistent Settings** — Remembers your last output folder, quality, format, and speed mode in `ytmax-gui.cfg`.

## Requirements

- Windows 10 / 11 with PowerShell 5.1+
- Internet connection (for first-run binary bootstrap and downloads)

## Quick Start

### GUI (No Commands Required)
Double-click **`ytmax-gui.bat`**, paste a YouTube video or playlist URL, pick your speed mode and quality, and click **Download**.

### CLI Usage
```powershell
# Download in maximum quality & speed (16 threads + aria2c)
.\ytmax.bat "https://youtu.be/VIDEO_ID"

# 4K MKV in Ultra mode (32 threads) with subtitles
.\ytmax.bat "https://youtu.be/VIDEO_ID" -Quality 2160 -Format mkv -SpeedMode ultra32 -Subtitles

# Audio only
.\ytmax.bat "https://youtu.be/VIDEO_ID" -AudioOnly

# Batch download from a text file (one URL per line)
.\ytmax.bat -FromFile links.txt

# Update yt-dlp, ffmpeg, and aria2c
.\ytmax.bat -Update
