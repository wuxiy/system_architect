# AGENTS.md

Guidance for ZCode agents working in this repository.

## What this repo is

A **content / documentation repository** (not a software project) for the Chinese
**系统架构设计师 (System Architect)** certification exam (软考高级). All content is in
**Simplified Chinese**. Maintained since 2018; git remote is
`github.com/wuxiy/system_architect.git`. There is **no build, test, lint, or typecheck** —
edits are to Markdown, plain-text link files, and images.

## Directory layout

Top-level folders use a **numbered Chinese naming convention** — preserve it exactly when
adding files (the order is meaningful):

- `1. 视频…` – video course links (`视频教程.txt` → external URL)
- `2. 教材…` – textbook/syllabus links
- `3. 历年真题及解析【2009-2025年】` – past exams (comprehensive knowledge / case analysis / essay)
- `4. 论文【真题范文+模板】` – essay exemplars & templates
- `5. 讲义` – lecture notes links
- `7. 其他备考资料`, `8. 备考心得` – other prep material and study-experience writeups
- `9.1. 刷题软件`, `9.2. 机考系统操作指南` – quiz apps and the computer-based-exam guide (PDFs)
- `群通过人数/` – pass-count records by year
- `资源保护记录/` – **copyright / anti-piracy enforcement log** (see below)
- `项目图片/` – images referenced by README

Most resource folders contain a **`.txt` file with an external link** (commonly `https://fchxxn.com/exam`)
plus preview **`.png`/`.jpg` images**. Binary teaching materials (PDFs, DOCX) are hosted
off-repo and reached via those links.

## Files that must stay in sync

- **`README.md`** — main landing page (GitHub-rendered). Contains the recent update list
  on top, with older entries inside a `<details>` block; image tables; exam-registration
  links; pass-count tables.
- **`UpdateLog.md`** — full chronological update history. When adding a new update entry,
  add it to **both** `README.md` (recent section, or move older ones into `<details>`) and
  `UpdateLog.md` (top of list). The two intentionally overlap.

## Conventions & gotchas

- **`.gitattributes`**: `*.pdf` and `*.word` are forced to `linguist-language=html` so
  GitHub doesn't misclassify the repo's language stats. Keep this rule.
- **Markdown** uses GitHub-specific HTML (`<div align="center">`, `<kbd>`, `<details>`,
  emoji shortcodes like `:point_right:`) and relative image paths (`项目图片/...` or
  `https://fchxxn.com/img/git/...`). Match the surrounding style.
- **Images**: commit preview images into the relevant folder (often `项目图片/`) and
  reference them with relative paths. Remote images use `?version=`/`&v=` cache-bust params.
- **Filenames and folder names contain spaces, full-width brackets `【】`, and Chinese
  characters** — always quote paths in shell commands.
- **Commit messages** (per git history) are Chinese, prefixed with `#` and usually include
  the update description plus `https://fchxxn.com/exam`. Follow that style.

## Copyright sensitivity — read before editing

This repo tracks unauthorized reselling in `资源保护记录/` (anti-piracy / 维权 log).
**Do not** copy, move, or "mirror" large amounts of resource content into the repo, and do
not add new external download links beyond what the maintainer provides. When asked to
"add resources," prefer updating the existing `.txt` link files or the README pointers
rather than committing third-party material. If a change looks like it could enable
redistribution of paid content, flag it to the user before proceeding.

## Working directory note

Default branch is `master`. Commit only when the user asks; branch first if on `master`.
