# Cloud cleanup — iCloud & Google Drive

Cloud drives have their own traps: files may be online-only placeholders, deletions sync everywhere, and "folders" may be app projections. FDA (see `macos-gotchas.md`) is required for terminal access to both.

## iCloud Drive

iCloud's free tier is small (5 GB) — **minimize aggressively**, but never lose the user's real documents.

- **Real path:** `~/Library/Mobile Documents/com~apple~CloudDocs/`. The user-facing folders (resumes, books, Downloads) live here.
- **Move large files local.** A 46 MB book or a big PDF in iCloud → move to `~/Documents/03_Resources/` to free cloud space. Moving it out of CloudDocs removes it from iCloud.
- **Dedupe.** Same doc in `.numbers` + `.xlsx`, or `plan`, `plan-1`, `plan-1 2` versions → keep one, Trash the rest (syncs to iCloud "Recently Deleted", recoverable 30 days).
- **App projection folders** (TextEdit, Keynote, Shortcuts, Shadowrocket…) → remove via **System Settings → iCloud → See All → toggle off** the empty/unused ones. Don't toggle apps holding real docs (Numbers, Pages). Don't toggle apps the user relies on for cross-device sync (e.g. a proxy app's config).
- **Game saves & app data** can be huge (a single game's iCloud saves can be 100 MB+). Surface the size; let the user decide — deleting = losing progress.

## Google Drive

- **Real path:** `~/Library/CloudStorage/GoogleDrive-<email>/My Drive/` (the localized name may differ — e.g. `我的云端硬盘`; if a path lists empty, check for a localized "My Drive").
- **App-created folders** (`Colab Notebooks`, `Google AI Studio`, Gemini/Earth data) are managed by Google apps. If unused, gather them into one `app-data/` folder ("out of sight"); the apps recreate empty ones if launched. Don't expect a moved app folder to stay linked to its app.
- **Versioned notes** (`Notes (1)`, `Notes (2)`, `Notes_old`…) → keep one canonical copy, Trash the rest (→ Google Drive trash, recoverable).
- **`.gdoc`/`.gsheet`** are 193-byte *pointers* to Google Docs/Sheets. Moving the pointer reorganizes the doc in Drive; deleting it trashes the actual doc. Treat with the same care as the real file.

## Hard stops (cloud edition)

- **Legal / financial / ID documents** in the cloud: never move or delete without explicit, specific confirmation. Court files, bank statements, scanned IDs — surface them and stop.
- **`.env` / credential files** synced to the cloud: don't touch.
- Confirm before any bulk cloud delete — the deletion propagates to every device.
