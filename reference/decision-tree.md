# Decision tree — "I have a file, where does it go?"

Walk top to bottom; stop at the first match.

1. **Code project (git repo / source folder)?** → `~/Developer/` (see *Organizing code* below)
2. **AI-generated visual explainer** (cheatsheet, roadmap, mind-map, interactive HTML)? → `04_Knowledge/visual-cards/<topic>/`
3. **Job-hunt material** (resume, job postings, interview notes, scraped listings)? → `02_Areas/job-search/`
4. **Screenshot?** → `~/Pictures/Screenshots/`, renamed `YYYY-MM-DD_HHMMSS_short-description.png`. Game / shopping / one-off UI captures are delete candidates — list them for the user to confirm, don't auto-delete keepsakes.
5. **Receipt / invoice / legal / accounting / fitness / ticket?** → `02_Areas/personal/<sub>/`
6. **Book / paper / long PDF?** → `03_Resources/books/` or `03_Resources/PDF/`
7. **An app's library or data you don't use?** → `90_Archive/software-configs/` (or `chflags hidden` if it can't be moved)
8. **Genuinely unsure?** → `90_Archive/99_misc/`. Never leave it on the Desktop "for now."

## Organizing code (`~/Developer`)

Organize by **type/domain, never by editor**. A project is a folder; VS Code, Cursor, and the terminal all open the *same* folder. Splitting by editor forces duplicate copies that drift apart.

A clean top level:

```
~/Developer/
├── <pinned tools>/   things referenced by a fixed path — DO NOT MOVE
├── big-projects/     substantial apps you actively build
├── demos/            small MVPs and experiments
├── frontend-creative/ visual / generative web experiments
├── <domain>/         a tight cluster of related repos (e.g. trading, a product suite)
└── reference/        repos cloned from others (NOT written by the user)
```

- Tell **the user's own repos** from **clones**: check `git remote get-url origin`. Their account = own (→ projects/demos); anyone else's = reference.
- A folder pinned by a fixed-path reference (a skill import, LaunchAgent, symlink) stays exactly where it is. Moving it breaks the reference.
- After moving a project with a Python venv, recreate the venv (see `macos-gotchas.md` §4).

## Naming

- **Strip garbage names.** `Gemini_Generated_Image_4321wt.png` → `lion-logo-esports.png`. Open the file (or a Quick Look render) to name by content.
- **Date-prefix things that come in versions/series** (`2026-04-12_resume_PM.pdf`) so they sort chronologically.
- **Dedupe.** Multiple `… (1)`, `… 2`, `… copy` versions → verify they're identical (`cmp -s` / `md5`), keep the newest/fullest, Trash the rest.

## When in doubt, don't guess in silence

If a file's destination depends on something you can't tell (is this the user's account or a clone? is this numbered PDF a book or a receipt?), **open it / render it** to find out, or **ask**. Mis-filing a court document or someone's ID is worse than pausing to check.
