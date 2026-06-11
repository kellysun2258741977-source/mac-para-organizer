# macOS gotchas — the traps that make naive file moves fail

These are the field-tested reasons a plain `mv`/`rm` either errors out or quietly does the wrong thing on macOS. Read this before touching anything outside plain `~/Documents` content.

## 1. `Operation not permitted` = TCC protection

macOS guards certain paths with TCC (Transparency, Consent & Control). A terminal process without **Full Disk Access (FDA)** gets `Operation not permitted` (EPERM) when it tries to move/modify:

- `~/Pictures/Photos Library.photoslibrary` (the system photo library)
- `~/Library/Mobile Documents/com~apple~CloudDocs/…` (iCloud Drive)
- `~/Library/Containers/<app>/…` (app sandbox containers)

**Fix:** System Settings → Privacy & Security → **Full Disk Access** → add the app that runs your shell (Terminal, or the Claude/Codex host app) → toggle on.

⚠️ **FDA only takes effect for newly-launched processes.** After enabling it you MUST **quit and reopen the app** — the currently-running process keeps the old permission set. (Symptom: you enable FDA, retry, still `Operation not permitted`.)

**Alternative without FDA:** do the move in **interactive Finder** (drag to the destination). Finder has the entitlement and will prompt for admin auth if needed. This is how you relocate a Photos Library or other TCC-locked item when you can't restart the shell.

## 2. iCloud Drive "app folders" are projections, not files

In Finder's iCloud Drive view you'll see folders like `TextEdit`, `Keynote`, `Shortcuts`, `Shadowrocket`, `Reality Composer`. Most are **not real files** — macOS *projects* each app's iCloud container (`~/Library/Mobile Documents/com~apple~<App>/` or `iCloud~<bundle>/`) into the view. Their info panel often says "alias".

- You **cannot** `mv` or `chflags hidden` them out of the view — the projection ignores it.
- **To remove one:** System Settings → [your name] → iCloud → "Saved to iCloud" → **See All** → toggle the app **off**. The folder disappears.
- ⚠️ Only toggle off apps that are **empty / unused**. An app holding the user's real documents (Numbers, Pages with files) will have its iCloud data removed — never toggle those.
- A real folder you created in iCloud Drive root **can** be `chflags hidden` normally.

## 3. `chflags hidden` — hide without breaking or deleting

To get something out of the Finder view while keeping it fully functional:

```bash
chflags hidden  "/path/to/thing"   # hide from Finder
chflags nohidden "/path/to/thing"  # un-hide
```

Use it for: an Eagle/Photos/DaVinci library the user *uses* but doesn't want cluttering `~/Pictures`; the whole `~/Music` (Apple Music data) or `~/Public` they never open; an app's sandbox `Documents` folder.

- The app still reads the path — the flag is a Finder display attribute only.
- `ls` still lists hidden items (it ignores the flag). That's expected — verify with `ls -ldO <path>` (shows `hidden`), not by whether `ls` shows it.
- TCC-protected paths reject `chflags` too (Photos Library → `Operation not permitted`). For those, use Finder.

## 4. Moving things that break when their path changes

- **Python venvs**: `venv/bin/*` shebangs and `bin/activate` bake in absolute paths. Move the project → the venv is dead. Recreate it: capture deps first (`pip freeze` or read `*.dist-info` versions into a `requirements.txt`), then `rm` the old venv, `python3 -m venv venv`, `venv/bin/pip install -r requirements.txt`.
- **Fixed-path references**: a tool referenced by an exact path (e.g. a `@~/Developer/foo/SKILL.md` import, a LaunchAgent, a symlink) breaks if you move its target. Find these before moving and leave them in place.
- **Claude Code project history**: conversations live in `~/.claude/projects/<slugified-path>/`. Move a project folder and the new path becomes a *new* empty project; the old chat history stays orphaned under the old slug. The code moves; the history doesn't follow. Never delete `~/.claude/projects/<home>/memory/` — that's the agent's long-term memory.

## 5. Uninstalling apps

- **Mac App Store apps** are `root`-owned in `/Applications` → a terminal `mv` gives `Permission denied`. Uninstall via **Launchpad** (long-press → ✕) or by dragging to Trash in Finder (prompts for admin password). A 100 GB+ game moves to Trash instantly (same-volume rename) but only frees space when the Trash is emptied.
- Clean up support files too: `~/Library/Application Support/<app>`, `~/Library/Containers/<bundle>`, `~/Library/Caches/<bundle>`, `~/Library/Preferences/<bundle>.plist`, and any iCloud save container.

## 6. Deleting = Trash, not `rm -rf`

Always `mv` to `~/.Trash/` (recoverable; the user empties it after reviewing). For cloud files, a local delete syncs to the service's "Recently Deleted" (also recoverable). Reserve `rm` for regenerable junk (`__pycache__`, caches) and only when you're certain.
