# VisualComparer for Linux

**Find duplicate photos and videos by what you see, not by their name.**

VisualComparer for Linux finds copies that were resized, re-saved, re-encoded, rotated or cropped, lets you compare them side by side, and cleans up safely.
Free, without limits, ads or accounts. Everything runs on your own computer: no account, no telemetry, nothing is uploaded.

> 🪟 📱 **Also for Windows and Android**: **[VisualComparer-for-Windows](https://github.com/ericbruggema/VisualComparer-for-Windows)** and **[VisualComparer-for-Android](https://github.com/ericbruggema/VisualComparer-for-Android)**.

<p align="center">
  <img src="docs/images/linux-results-videos.png" alt="VisualComparer for Linux: a group of videos with the matching part shown on a shared timeline" width="860">
</p>

| | |
|---|---|
| **Latest version** | 1.1.0 (first Linux release) |
| **Platform** | 64-bit Linux with a graphical desktop (X11 or XWayland): x86_64 and arm64. .NET is included |
| **Needs** | `ffmpeg` from your distribution (`sudo apt install ffmpeg`, `sudo dnf install ffmpeg`, `sudo pacman -S ffmpeg`) |
| **Download** | [Releases](https://github.com/ericbruggema/VisualComparer-for-Linux/releases/latest): `.deb`, AppImage or `.tar.gz` |
| **Limits** | none. You can set a scan limit yourself, or let the program suggest one for your computer |
| **Languages** | English, Dutch, German |
| **License** | Proprietary freeware, see [LICENSE.txt](LICENSE.txt). The source code is not published |

## Download and start

Go to the **[latest release](https://github.com/ericbruggema/VisualComparer-for-Linux/releases/latest)** and pick one:

| File | For | How |
|---|---|---|
| `visualcomparer_<version>_amd64.deb` / `_arm64.deb` | Debian, Ubuntu, Linux Mint, Pop!_OS and other Debian-based systems | `sudo apt install ./visualcomparer_<version>_amd64.deb`, then start *VisualComparer for Linux* from the menu or run `visualcomparer`. ffmpeg is installed with it |
| `VisualComparer-for-Linux-<version>-x86_64.AppImage` | Any distribution (x86_64) | `chmod +x VisualComparer-for-Linux-*.AppImage` and start it. Needs FUSE 2 (`libfuse2`) |
| `VisualComparer-for-Linux-<version>-linux-x64.tar.gz` / `-linux-arm64.tar.gz` | Any distribution, portable | Unpack anywhere and start `./VisualComparer`. Settings and cache stay in the `data` folder next to it |

Then accept the terms, read the short guide, drop a folder on the window and press **Start scan**.
Read [Installation](docs/installation.md) for the details: dependencies per distribution, where your data lives, checking your download, updating and removing.

## What makes it different

Most duplicate finders compare file names, sizes or checksums, so they only catch exact copies. VisualComparer looks at the picture itself.

| Situation | Typical finder | VisualComparer |
|---|:---:|:---:|
| The exact same file, copied twice | ✓ | ✓ (SHA-256 checked) |
| A photo saved smaller, in another format or quality | ✗ | ✓ |
| A video re-encoded with another resolution, bitrate or container | ✗ | ✓ |
| Rotated, mirrored or cropped; added black bars | ✗ | ✓ |
| A clip cut from a longer video, or the same video with another intro | ✗ | ✓ |
| Different speed (24 ↔ 25 fps), a watermark or burned-in subtitles | ✗ | ✓ |
| Photos and videos in one scan, in one result list | often separate tools | ✓ |
| Compare two files yourself: wipe slider, flicker, difference view, PSNR, SSIM, VMAF | ✗ | ✓ |
| Change the sensitivity afterwards without scanning again | ✗ | ✓ (uses the cache) |
| Undo a clean-up through a quarantine folder and a log | rarely | ✓ |

## How it works in four steps

| 1. Pick folders | 2. Scan |
|:---:|:---:|
| <img src="docs/images/linux-start.png" alt="Start screen" width="420"> | <img src="docs/images/linux-scanning.png" alt="Scanning with live statistics" width="420"> |
| Choose what to compare (everything against everything, folder A against folder B, or new files against your library), what to look for and how strict to be. | Every photo and video is analysed once and fingerprinted. You see each phase live, can cancel at any time, and what was analysed is kept in the cache. |

| 3. Compare | 4. Clean up safely |
|:---:|:---:|
| <img src="docs/images/linux-video-compare.png" alt="Comparing two videos side by side" width="420"> | <img src="docs/images/linux-cleanup-done.png" alt="Files moved to quarantine" width="420"> |
| Every group is one picture or video in several versions, with the reason for each match. Open any pair in the comparer: side by side, wipe slider, flicker, difference view, and for videos PSNR, SSIM and VMAF. | Move the ticked files to quarantine or the Trash. A log lets you undo. Protected folders are never touched. |

The program works the same as on Windows, so the **[Windows guides](https://github.com/ericbruggema/VisualComparer-for-Windows/blob/main/docs/getting-started.md)** (getting started, photos, videos, results and clean-up, settings, FAQ) apply here too. The differences are listed below.

## Differences from the Windows version

* **ffmpeg comes from your system** and is not bundled. The `.deb` installs it for you; with the AppImage or `.tar.gz` install it with your package manager.
* **Trash**: removed files go to the desktop Trash (the freedesktop.org Trash that GNOME, KDE and other desktops use), or to quarantine. On network shares there is no Trash: use quarantine.
* **Photos** are read with the built-in reader (SkiaSharp) for JPEG, PNG, WebP, BMP and GIF; HEIC, AVIF, TIFF and anything else go through ffmpeg.
* **Graphics card**: NVIDIA CUDA decoding works when your ffmpeg supports it. GPU alignment (DirectX 12) is Windows-only; on Linux the processor does that part, with the same result.
* **Notifications** use `notify-send` (package `libnotify-bin`); "Show in folder" opens your file manager.

## Status of this first Linux release

1.1.0 is the first Linux release. It was tested on Ubuntu 26.04 (x86_64), including installing and removing the `.deb`, the AppImage and the `.tar.gz`; the arm64 builds were tested under emulation. It has not yet been used much on other distributions and desktops, so problems with drag and drop, file dialogs or notifications on your desktop are welcome as [issues](https://github.com/ericbruggema/VisualComparer-for-Linux/issues).

## Free, without limits

The program is free and has **no built-in limits**. If you want to keep scans short, you can set a **scan limit** yourself under *Settings → Scan → Scan size limit*: no limit (the default), automatic (suggested for your computer from its processor threads, memory and graphics card) or your own numbers.

If it saves you time, a **star on GitHub** is the nicest thank you: use the *★ Star on GitHub* button under *Settings → About* (or the star at the top of this page).

## Safety and disclaimer

VisualComparer helps you find files that look alike. It can make mistakes: files may be grouped that are not the same, and copies may be missed. **You decide what is removed, and you are responsible for it.** Look at a group before you delete, use quarantine first, and keep a backup of everything you cannot afford to lose. See [LICENSE.txt](LICENSE.txt) for the full terms; the same terms are shown in the program on first start.

## Support and feedback

* **Bugs and questions**: open an [issue](https://github.com/ericbruggema/VisualComparer-for-Linux/issues). Please mention the version, your distribution and desktop, which package you used, what you did and what you expected. A `crash.log` (in `~/.local/share/VisualComparer`, or in the `data` folder of the portable version) helps a lot. Do not attach photos or videos you want to keep private.
* There is no guaranteed support or response time.
* **Source code**: the source is closed. This repository only contains documentation, release downloads and an issue tracker.

## Third-party components

VisualComparer for Linux uses .NET, Avalonia, SkiaSharp, HarfBuzz, SQLite and the Inter font, and starts your system's FFmpeg as a separate program. See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

© 2026 Eric Bruggema. All rights reserved.
