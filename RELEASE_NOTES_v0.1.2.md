# gb-standard-docx-pdf v0.1.2 — composition catalog (no-shell)

This release stays on the no-shell line and adds the missing document-component layer: agents now select 封面、扉页、目次、前言、致谢、后记 and related blocks from a catalog instead of inventing one layout for every PDF.

## What changed

- Added `skill/references/component-catalog.md` with per-block fields, pagination, section/field rules, and exclusion tests.
- `manuscript-structure.md` is now the selector: composition plan plus a document-family × block matrix.
- `SKILL.md` step 5 requires the composition plan, then reads **only** the selected catalog sections.
- Split “general formal report” into:
  - **书刊体机构报告** — bound institutional / competition / acceptance volumes; default 封面、题名页/扉页、目次
  - **简明正式报告** — memos and short notes; do not add academic front matter to look standard
- Acceptance now checks that final pages match the composition plan.
- Web-style breadcrumbs are not used. Reader navigation is 目次 + heading numbers + running heads.

## Safety and compatibility boundary

The package contains no `.ps1`, `.sh`, `.bat`, or `.cmd` file. It does not automate Office, launch a shell, or make network calls. DOCX normalization and PDF export must be performed visibly in the recipient's Word or WPS desktop application.

This release does not claim clause-level `GB/T 7713.1—2025` transcription, does not add a sample DOCX, and does not treat 后记 as a national-standard required part. 后记 is a book-like fallback only.

## Assets

- `gb-standard-docx-pdf-v0.1.2-no-shell.zip`
- `gb-standard-docx-pdf-v0.1.2-no-shell.skill`

The two files are byte-equivalent ZIP containers with different extensions.

## Validation

- Python helper tests: 3/3 passed.
- Python compilation: passed.
- Relative Markdown links in `skill/`: passed.
- Installable package contains no PowerShell, Bash, batch, or command-shell file.
- Release package contents and SHA-256: checked before publishing.
