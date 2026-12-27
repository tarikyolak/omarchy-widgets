# pins

A home-screen photo slideshow from a phone folder you allow Omalauncher to read.

## Setup

1. Allow a folder in the launcher: **Settings › Permissions › Folders**.
2. Add the widget. It uses `Pictures` when allowed, otherwise the first allowed folder.
3. Tap the tile and choose an allowed folder, or type a subfolder such as `Pictures/Screenshots`.

The widget lists pictures through `omalauncher folders` and `omalauncher ls`, keeping JPG,
JPEG, PNG, GIF, WebP, BMP, HEIC and HEIF files. Up to 1000 images are shown, sorted by name.

## Controls

Tap the tile to open the full-screen view:

- large preview (tap it to advance)
- **prev**, **pause/resume**, **next**
- **mode**: random, in order, or newest first
- **interval**: 5s, 15s, 30s, 1m, 5m, 15m, 1h, or a custom value from 2 to 86400 seconds
- **folder**: allowed folder buttons or a custom folder/subfolder field
- **refresh**

Folder, mode, interval and the current picture are remembered across restarts. While the
next picture is being prepared, the tile keeps showing the previous one.

## How it works

- `jq` filters and parses the `omalauncher ls` listing; it is declared in `requires`.
- The current picture is copied with `omalauncher get` into the Linux cache `/tmp/pins-slide`
  and drawn from there. The cache keeps the 40 most recently shown files.
- The slideshow advances while its home page or full-screen view is active. After being away
  for longer than one interval it advances once when it comes back.
- Only folders the user has allowed in the launcher are read. Nothing is uploaded or sent
  over the network.
