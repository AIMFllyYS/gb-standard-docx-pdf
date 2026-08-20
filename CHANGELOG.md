# Changelog

All notable changes to this skill are documented here.

## [0.2.0] — 2026-08-20

Toolchain-selection and audio-edition release on the no-shell line.

- Added `skill/references/toolchain-selection.md`: environment survey, the ask-the-user-first decision workflow, a route matrix (Word/WPS, python-docx, Pandoc, XeLaTeX+ctex, Typst, HTML print, LibreOffice headless, COM automation), and per-route one-source invariants.
- Added `skill/references/audio-readout.md` for the optional 语音/有声版 derivative: DOCX reading-order extraction, Chinese readout normalization (多音字、数字读法、停顿), TTS engine routing with licensing notes, applicable speech/audio standards, loudness targets, and ASR round-trip QA.
- `SKILL.md` workflow now includes an explicit build-toolchain survey-and-agreement step before generation and an optional audio-edition step before delivery; added two non-negotiable rules and two stop conditions for both.
- Standardized `component-catalog.md` prose to the English-with-Chinese-terms convention used by the other references.
- Added tables of contents to reference files longer than 100 lines, per skill authoring best practice.
- Added speech/audio standard entries to the source register; updated the description and README.

## [0.1.2] — 2026-08-19

Composition-catalog release on the no-shell line.

- Added `skill/references/component-catalog.md` as the single implementation source for 封面、题名页/扉页、版权页、辑要页、目次、前言、致谢、后记 and related blocks.
- Added a composition-plan step so agents choose blocks by document family instead of applying one front-matter template to every PDF.
- Split general reports into a book-like institutional fallback and a concise formal report; official-document elements stay isolated.
- Kept the no-shell export boundary: Word/WPS normalization remains a visible desktop procedure.

## [0.1.1] — 2026-08-19

No-shell compatibility release.

- Added `release/v0.1.1-no-shell` as a dedicated release branch.
- Removed the PowerShell Office exporter from the installable skill package.
- Added `skill/scripts/export_office.md` with visible Word/WPS normalization and PDF-export instructions.
- Preserved the same-source DOCX/PDF invariant, renderer recording, structural preflight, and full visual QA requirements.
- Updated the skill UI metadata, README, production reference, and release documentation to explain the safe/no-shell boundary.
- Verified that the installable package contains no PowerShell, Bash, batch, or command-shell file.

## [0.1.0] — 2026-08-19

Initial open-source release.

- Generalized the source workflow from software-product reports to Chinese DOCX/PDF packaging.
- Added document-family routing for official documents, theses, academic papers, scientific/technical reports, data papers, and general formal reports.
- Added current-standard status routing and an explicit distinction between standards, recipient templates, conventions, fallbacks, and renderer measures.
- Updated the reference baseline to `GB/T 7714—2025` and `GB/T 7713.1—2025` as current at the 2026-08-18 status check.
- Added guidance for `CY/T 170—2019` tables, `CY/T 171—2019` illustrations, Chinese punctuation, numerals, copyright, permissions, privacy, maps, and alternative text.
- Added explicit font mapping, fixed table geometry, inline image, real field, target-renderer normalization, ordinary PDF, and optional PDF/A guidance.
- Added `document_preflight.py`, `render_pdf_pages.py`, `export_office.ps1`, and helper tests.
- Added a source register with official standard and legal links.
