---
name: mac-para-organizer
description: Organize and declutter a messy Mac into a clean PARA structure. Use when the user wants to tidy their files, sort the Desktop/Downloads/Documents, set up a filing system, deduplicate, clean up iCloud/Google Drive, archive unused app data, or asks "organize my Mac / my files are a mess". Works folder-by-folder with survey → propose → execute → verify, and never touches system areas, secrets, or legal files without explicit OK.
---

# mac-para-organizer

Turn a chaotic Mac into a clean, durable **PARA** filing system — and keep it that way. This skill is a *playbook*, not a script: you (the AI) survey what's there, propose a plan, execute folder-by-folder, and verify. It encodes the macOS-specific traps (TCC, FDA, app containers, iCloud projections) that make naive `mv`/`rm` fail or do damage.

## The one rule that prevents disasters

> **Only touch the user's content areas. Never reorganize the system's territory.**

- ✅ **Touch**: `~/Desktop`, `~/Downloads`, `~/Documents`, `~/Pictures`, `~/Movies`, `~/Music`, `~/Developer` (and the user's cloud drives).
- ⛔ **Never reorganize**: `~/Library`, home-directory dotfiles (`.zshrc`, `.ssh`, `.config`, …), `~/Library/Mobile Documents/*` app containers. They look messy by design and are read by apps at exact paths. Moving them breaks apps. They're already hidden — leave them.
- 🗑️ **Delete = move to `~/.Trash`**, never `rm -rf`. The user empties the Trash themselves after reviewing.

## Workflow (per folder)

1. **Survey** — list contents + sizes (`ls -la`, `du -sh */`). Identify: user content vs app-managed data vs duplicates vs junk.
2. **Propose** — show a plan as a table (what moves where, what's deleted, what's flagged). For anything sensitive or destructive, *propose, don't do*.
3. **Execute** — `mv` within the same volume (instant). Verify each batch.
4. **Verify** — re-list; confirm nothing important was lost; report honestly (done / has-caveats / blocked).

Do **one folder at a time**, confirm with the user, then move on. Don't fan out across the whole disk silently.

## The PARA structure (`~/Documents`)

```
~/Documents/
├── 01_Projects/     active, time-bound projects
├── 02_Areas/        ongoing responsibilities (job search, finances, health, work)
├── 03_Resources/    reference material (PDFs, books, tool configs, papers)
├── 04_Knowledge/    your knowledge base — notes vault, prompts, AI-generated visual cards
└── 90_Archive/      retired projects + unused app data ("software-configs/" bucket)
```

Localize the names to the user's language if they prefer (e.g. `01_项目 / 02_领域 / 03_资源 / 04_知识库 / 90_归档`). Keep numeric prefixes so they sort.

## Decision tree — where does a file go?

1. **Code project?** → `~/Developer/` (group by type/domain, not by editor — see `reference/decision-tree.md`)
2. **AI-generated visual explainer (cheatsheet / roadmap / mindmap HTML)?** → `04_Knowledge/visual-cards/<topic>/`
3. **Job-hunt material (resume / postings / interview notes)?** → `02_Areas/job-search/`
4. **Screenshot?** → `~/Pictures/Screenshots/`, renamed `YYYY-MM-DD_HHMMSS_content.png`. Game/shopping/one-off captures → delete candidates.
5. **Receipt / legal / accounting / fitness?** → `02_Areas/personal/`
6. **Book / paper / long PDF?** → `03_Resources/books/` or `/PDF/`
7. **An app's library/data you don't use?** → `90_Archive/software-configs/`; if it can't be moved (TCC), `chflags hidden` it.
8. **Don't know?** → `90_Archive/99_misc/`. Never leave it on the Desktop.

## macOS traps (the part naive scripts get wrong)

Read `reference/macos-gotchas.md` for the full list. The essentials:

- **`Operation not permitted` on `~/Library`, Photos Library, iCloud Drive, app sandbox containers** = TCC protection. The fix: grant the terminal/app **Full Disk Access** (System Settings → Privacy & Security → Full Disk Access), **then restart the app** (FDA only applies to newly-launched processes). Or do the move in interactive Finder, which has the entitlement.
- **App folders shown in iCloud Drive / Documents that aren't real files** (Shadowrocket, TextEdit, etc.) are macOS *projecting* app containers. You can't `mv`/`chflags` them away from the view. Hide them via **System Settings → iCloud → toggle the app off** (empty apps only — never an app holding the user's documents).
- **`chflags hidden <path>`** hides a folder from Finder while keeping the app working (e.g. an Eagle/Photos library you use but don't want cluttering the view). `ls` still lists it — that's normal. Reverse with `chflags nohidden`.
- **Moving a Python venv breaks it** (absolute paths baked in) → recreate it (`python -m venv venv && pip install -r requirements.txt`). Generate a `requirements.txt` first if the project lacks one.
- **Moving a folder orphans its Claude Code conversation history** (`~/.claude/projects/<encoded-path>/`) — the code moves, the chat log doesn't follow.

## Cloud (`reference/cloud-cleanup.md`)

- **iCloud Drive** (limited free tier): minimize. Move big books/files to local, dedupe, hide empty app folders. Keep apps that hold real documents.
- **Google Drive**: keep one canonical copy of duplicated notes; gather auto-created app folders into one archive folder; never touch legal/financial docs without explicit instruction.

## Hard stops — always ask first

- **Secrets**: never read, move, or delete `.env`, keys, credentials, API tokens.
- **Legal / ID documents** (court files, passports, bank cards): never move/delete without explicit, specific confirmation. Surface what's there; let the user decide.
- **Destructive ops** (`rm -rf`, emptying Trash, uninstalling paid apps, deleting cloud data): confirm explicitly, every time.
- **Self-modification** (editing the user's `CLAUDE.md` / `AGENTS.md` / shell config): ask first.

## Leave a map behind

When the structure is set, write a `_file-map.md` at the Documents root recording the structure + rules, so future sessions (and other agents) file things consistently. Template: `examples/file-map-template.md`.
