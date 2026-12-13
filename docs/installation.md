# Installation

VisualComparer for Linux comes in three forms. All of them include .NET, so you only need a graphical desktop and `ffmpeg`.

| Package | Installs to | Your data (settings, libraries, cache, log) |
|---|---|---|
| `.deb` (amd64, arm64) | `/opt/visualcomparer`, command `visualcomparer`, menu entry and icons | `~/.local/share/VisualComparer` |
| AppImage (x86_64) | nothing: one file you start | `~/.local/share/VisualComparer` |
| `.tar.gz` (x64, arm64) | the folder where you unpack it | the `data` folder next to the program (portable) |

## Debian, Ubuntu and related (`.deb`)

```
sudo apt install ./visualcomparer_1.1.0_amd64.deb
```

Use `apt install ./file.deb` (with `./`) rather than `dpkg -i`: apt also installs what the program needs, such as `ffmpeg`.
Start *VisualComparer for Linux* from the applications menu, or run `visualcomparer` in a terminal.

Recommended (installed automatically when your system installs recommended packages): `fonts-dejavu-core` and `fonts-noto-color-emoji` for all symbols, `libnotify-bin` for the "scan complete" notification, `xdg-utils` for opening files and folders.

## AppImage (any distribution, x86_64)

```
chmod +x VisualComparer-for-Linux-1.1.0-x86_64.AppImage
./VisualComparer-for-Linux-1.1.0-x86_64.AppImage
```

AppImages need FUSE 2. If it does not start, install it (`sudo apt install libfuse2`, `sudo dnf install fuse-libs`, `sudo pacman -S fuse2`), or start it without FUSE:

```
APPIMAGE_EXTRACT_AND_RUN=1 ./VisualComparer-for-Linux-1.1.0-x86_64.AppImage
```

Install `ffmpeg` with your package manager. For a menu entry, use a tool such as *Gear Lever* or *AppImageLauncher*.

## Portable (`.tar.gz`, any distribution)

```
tar -xzf VisualComparer-for-Linux-1.1.0-linux-x64.tar.gz
cd VisualComparer-for-Linux-1.1.0
./VisualComparer
```

Everything stays in the `data` folder next to the program, so you can keep it on a USB drive. Delete the `data` folder to make the program use `~/.local/share/VisualComparer` instead.
Install `ffmpeg` with your package manager, or put `ffmpeg` and `ffprobe` in a folder named `ffmpeg` next to the program.

### Libraries the program needs

Most desktops already have them. If the program does not start, install: `libfontconfig1 libx11-6 libice6 libsm6 libicu libssl3` (names differ per distribution; on Fedora `fontconfig libX11 libICE libSM libicu openssl-libs`).

## Checking your download

Every release has a `SHA256SUMS.txt`. Put it in the same folder as your download and run:

```
sha256sum --check --ignore-missing SHA256SUMS.txt
```

Your file must show `OK`.

## Updating

* `.deb`: install the new `.deb` the same way; it replaces the old version and keeps your data.
* AppImage: replace the file.
* `.tar.gz`: unpack the new version and move the `data` folder from the old folder into the new one.

## Removing

* `.deb`: `sudo apt remove visualcomparer`
* AppImage and `.tar.gz`: delete the file or folder.

Your data stays in `~/.local/share/VisualComparer` (or the portable `data` folder) until you delete it yourself. Files you moved to quarantine stay in the quarantine folder you chose.
