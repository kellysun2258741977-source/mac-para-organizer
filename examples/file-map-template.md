# 📍 File map — <your machine>

> The filing rules for this Mac. Any agent (or you) — before placing a file, read this.
> System: PARA. Last updated: <date>.

## ⭐ The one rule
Only touch my content areas (`Desktop / Downloads / Documents / Pictures / Movies / Music / Developer`).
Never reorganize the system (`Library`, dotfiles, app containers). Delete → Trash, never `rm -rf`. I empty the Trash myself.

## 🗂️ `~/Documents` (PARA)
| Folder | Holds |
|--------|-------|
| `01_Projects/` | active, time-bound projects |
| `02_Areas/` | job-search/ · personal/ (receipts, tickets, legal, accounting, health) · work/ |
| `03_Resources/` | PDF/ · books/ · tool-configs/ |
| `04_Knowledge/` | notes vault · prompts · **visual-cards/** (AI-generated explainers) |
| `90_Archive/` | software-configs/ (unused app data) · old-projects/ · 99_misc/ |

## 🧭 New file → where (decision tree)
1. code → `~/Developer/`
2. AI visual card (HTML) → `04_Knowledge/visual-cards/<topic>/`
3. job material → `02_Areas/job-search/`
4. screenshot → `~/Pictures/Screenshots/` as `YYYY-MM-DD_HHMMSS_content.png`
5. receipt/legal/accounting/fitness → `02_Areas/personal/`
6. book/paper → `03_Resources/books/`
7. unused app library → `90_Archive/software-configs/` (or `chflags hidden`)
8. unsure → `90_Archive/99_misc/`, not the Desktop

## 💻 `~/Developer`
List your pinned-path tools (DO NOT MOVE), and your buckets: big-projects / demos / frontend-creative / <domains> / reference (cloned repos).
My GitHub account(s): `<username>`. (Note any account that is NOT you, so clones go to `reference/`.)

## ☁️ Cloud
- iCloud: minimize (limited space); keep apps that hold real docs; hide empty app folders.
- Google Drive: one canonical copy of duplicated notes; gather app folders into `app-data/`.

## ⛔ Don't touch without asking me
`~/Library`, dotfiles, app containers · `.env`/secrets · legal/ID documents · destructive ops (`rm -rf`, empty Trash, uninstall paid apps) · my agent configs (`CLAUDE.md`, `AGENTS.md`).
