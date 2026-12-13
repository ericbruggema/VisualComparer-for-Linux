# Changelog

All notable changes to VisualComparer for Linux. Downloads are on the [Releases](https://github.com/ericbruggema/VisualComparer-for-Linux/releases) page.

## 1.1.1

* Fixed: with the older ffmpeg of Ubuntu 22.04 (4.x) every video was reported as unreadable. The program now reads the video details from ffmpeg itself when ffprobe is older than version 5.
* Tested on Debian 12, Ubuntu 22.04 and 24.04, Fedora 44, openSUSE Tumbleweed and Arch Linux.

## 1.1.0, first Linux release

The same program as [VisualComparer for Windows](https://github.com/ericbruggema/VisualComparer-for-Windows) 1.1.0, now for Linux:

* Photos and videos in one scan, the same matching, results, comparer, libraries, quarantine and undo log as on Windows.
* Free, without built-in limits. Optional scan limit under *Settings → Scan → Scan size limit*.
* Packages: `.deb` (amd64, arm64), AppImage (x86_64) and portable `.tar.gz` (x64, arm64). .NET is included; ffmpeg comes from your distribution.
* Removed files go to the desktop Trash (freedesktop.org) or to quarantine; notifications through `notify-send`; "Show in folder" opens your file manager.
* English, Dutch and German.
