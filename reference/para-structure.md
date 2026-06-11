# The PARA structure

PARA (by Tiago Forte) sorts everything into four buckets by **actionability**, not by topic. The trick that keeps it from rotting: organize by *how soon you'll act on it*, not by what it's about.

```
~/Documents/
├── 01_Projects/     things with a goal and an end date
├── 02_Areas/        ongoing responsibilities with no end date
├── 03_Resources/    topics/material you reference but aren't acting on
└── 90_Archive/      inactive items from the other three
```

A `04_Knowledge/` bucket is added here for a personal knowledge base (notes vault, prompt library, AI-generated explainer cards) — material you actively study, distinct from passive `Resources`.

## What goes where

| Bucket | Test question | Examples |
|--------|---------------|----------|
| **01_Projects** | Does it have a finish line? | a landing page you're shipping, a job application in progress, a course you're taking |
| **02_Areas** | A standard to maintain, indefinitely? | job search, finances, health/fitness, a legal matter, "work" |
| **03_Resources** | Would I look this up later? | books, papers, PDFs, tool configs, reference snippets |
| **04_Knowledge** | Am I actively learning from it? | Obsidian vault, prompt library, AI cheat-sheets/roadmaps |
| **90_Archive** | Done / not using it now? | finished projects, retired app data, last year's stuff |

## Conventions that make it last

- **Numeric prefixes** (`01_`, `02_`…) so buckets sort in actionability order, not alphabetically.
- **Localize freely** — `01_项目 / 02_领域 / 03_资源 / 04_知识库 / 90_归档` works just as well. Keep the prefixes.
- **One `software-configs/` bucket inside `90_Archive`** collects every "app library/data I don't use" so it's out of sight in one place instead of scattered.
- **Don't over-nest.** Two or three levels max. A flat folder of well-named files beats a deep tree of one-file folders.
- **Sub-categorize only when a bucket gets crowded.** Start flat; split when you have 7+ items that clearly cluster.

## Areas, expanded (a common real-world layout)

```
02_Areas/
├── job-search/      postings, resumes, interview notes, recruiter research
├── personal/        receipts, tickets, accounting, health, legal
└── work/
```

Keep tightly-related work together as a **domain folder** even if it spans types. E.g. a set of interlinked trading repos, or all files for one legal case, belong in one domain folder — don't scatter them across `Projects`/`Resources` by file type.
