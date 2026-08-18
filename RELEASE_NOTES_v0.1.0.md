# gb-standard-docx-pdf v0.1.0

This is the first public release of the generalized Chinese standards-based DOCX/PDF packaging skill.

## Highlights

- Routes the manuscript to the applicable document family before choosing layout.
- Distinguishes official-document rules from thesis, journal, technical-report, data-paper, and general-report workflows.
- Uses a current-standard verification step and records the status-check date.
- Covers `GB/T 7714—2025` citations, `GB/T 7713` document-writing families, `GB/T 15834` punctuation, `GB/T 15835` numerals, and `CY/T 170/171` table/illustration guidance.
- Adds figure/table citation, permission, privacy, map, portrait, trademark, and alternative-text checks.
- Produces a normalized DOCX and exports the PDF from that exact DOCX in the target Word/WPS suite.
- Includes structural preflight and a full-page rendering/contact-sheet workflow.

## Assets

The release includes two byte-equivalent package formats:

- `gb-standard-docx-pdf-v0.1.0.zip`
- `gb-standard-docx-pdf-v0.1.0.skill`

The `.skill` file is the same ZIP container with the extension used by skill-oriented installation workflows.

## Validation

- Skill structure validation: passed.
- Python helper tests: 3/3 passed.
- Python compilation: passed.
- Relative Markdown links: passed.
- Release package contents and SHA-256: checked before publishing.

## Scope note

This release provides standards routing and production guidance. It does not redistribute copyrighted national-standard texts and does not claim universal fonts, universal margins, automatic PDF/A conformance, or cross-suite certification.
