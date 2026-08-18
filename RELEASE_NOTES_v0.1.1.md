# gb-standard-docx-pdf v0.1.1 — no-shell variant

This release adds a restricted-upload-compatible package for registries that reject PowerShell, Bash, batch, or other shell files.

## What changed

- Created the release branch `release/v0.1.1-no-shell`.
- Removed the executable Office automation exporter from the installable package.
- Added `skill/scripts/export_office.md`, a visible Microsoft Word/WPS workflow covering field updates, Save As normalization, reopen checks, PDF export, renderer recording, and follow-up QA.
- Updated `SKILL.md`, `docx-pdf-production.md`, UI metadata, README, changelog, and contribution rules.
- Kept the Python preflight and PDF-rendering helpers because they are explicit document inspection/rendering tools and are not PowerShell/Shell files.

## Safety and compatibility boundary

The package contains no `.ps1`, `.sh`, `.bat`, or `.cmd` file. It does not automate Office, launch a shell, or make network calls. DOCX normalization and PDF export must be performed visibly in the recipient's Word or WPS desktop application. The renderer and version must be recorded, and the resulting DOCX/PDF pair must pass structural and page-by-page visual QA.

## Assets

- `gb-standard-docx-pdf-v0.1.1-no-shell.zip`
- `gb-standard-docx-pdf-v0.1.1-no-shell.skill`

The two files are byte-equivalent ZIP containers with different extensions.
