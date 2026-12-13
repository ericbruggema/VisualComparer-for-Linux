# Third-party components (Linux)

VisualComparer for Linux itself is proprietary freeware. It uses the components below, each under its own licence.
The licences of these components apply to them only; nothing in VisualComparer's own licence restricts the rights they give you.

| Component | Used for | Licence |
|-----------|----------|---------|
| **.NET 10** runtime | Program environment (self-contained) | MIT |
| **Avalonia** 12 (incl. Fluent theme, DataGrid) | User interface | MIT |
| **Inter** font (Avalonia.Fonts.Inter) | Interface font | SIL Open Font License 1.1 |
| **SkiaSharp** / Skia, **HarfBuzzSharp** / HarfBuzz | Drawing the interface, reading photos | MIT / BSD-3-Clause / MIT ("Old MIT") |
| **Microsoft.Data.Sqlite**, SQLitePCLRaw, SQLite | Fingerprint cache and action log | MIT / Apache-2.0 / public domain |

## FFmpeg

VisualComparer for Linux does **not** include FFmpeg. It starts the `ffmpeg` and `ffprobe` programs of your system
(installed with your package manager, for example `sudo apt install ffmpeg`) as separate programs and is not linked with them.
FFmpeg is licensed under the LGPL v2.1+ or GPL v2+/v3 depending on how your distribution built it; see <https://ffmpeg.org/legal.html>.
