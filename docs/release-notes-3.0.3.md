# FluxFetch 3.0.3

This release fixes torrents disappearing after quits or PC restarts, adds file recheck/verification for resuming existing downloads, and switches archive extraction from 7-Zip to HatchZip so large archives do not require double the disk space.

## What's changed

- **Reliable torrent persistence across restarts:**
  - Resume data is now saved with `save_info_dict` and paired with each torrent's `.torrent` metadata file on restore, preventing restored torrents from failing or disappearing when `.fastresume` lacks an embedded info dictionary.
  - `jobs.json` is never overwritten mid-restore; any torrent that cannot be restored immediately (for example, an unavailable drive right after boot) is preserved instead of dropped.
  - Added UTF-8 encoding, `fsync`-backed atomic writes, and a `jobs.json.bak` backup fallback to protect torrent lists against crashes and sudden power loss.
  - Raw `.torrent` bytes are written immediately when added, periodic checkpoints now run every 15 seconds, and app shutdown waits for pending resume-data writes to drain before exiting.
- **Torrent file recheck / verification:**
  - Added a **Recheck files** action on torrent cards, inside **Torrent details**, and in the Downloads Library right-click menu to verify existing files on disk and resume matching data (useful after a fresh Windows install).
  - Rechecking a paused torrent now clears errors and reports **Checking files** with live verification progress.
- **HatchZip archive backend:**
  - Replaced 7-Zip with [HatchZip](https://github.com/xevrion/hatchzip) for archive extraction, testing, and entry preview.
  - Full archive extractions run **in place** (`--yes`), progressively freeing space inside the archive as files are extracted so large game archives do not require double the disk space.
  - Selective/partial extractions and single-file previews continue to keep the original archive (`--keep-archive --only`).
  - Archive passwords are passed via `HATCHZIP_PASSWORD` instead of command-line arguments, with clear handling for disk-space, corruption, and password errors.

These changes affect FluxFetch for Windows. The browser extension packages are unchanged; Firefox users can install the approved add-on through [Mozilla Add-ons](https://addons.mozilla.org/en-US/firefox/addon/fluxfetch-integration-module/).

## Windows installer

Download `fluxfetch-3.0.3-setup.exe` from the release assets (built on Windows 10/11 x64 with `npm run build:win`). Replace `resources/archive-tools/7z.exe` and `7z.dll` with `hatchzip.exe` from the [HatchZip releases](https://github.com/xevrion/hatchzip/releases) when packaging. The installer is not Authenticode-signed.
