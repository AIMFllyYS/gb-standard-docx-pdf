# GB-standard DOCX/PDF packaging skill

Package a Chinese manuscript as a professional, editable Word document and a matching fixed-layout PDF under the applicable current Chinese national or publishing-industry standards.

> This branch and its `v0.1.2` release are the **no-shell variant**. The installable package contains no PowerShell, Bash, or other shell file. Word/WPS normalization and PDF export are documented as visible desktop steps in [`skill/scripts/export_office.md`](skill/scripts/export_office.md). Python helpers remain for explicit structural inspection and PDF rendering.

This repository contains the Codex skill `gb-standard-docx-pdf`. It is designed for theses, academic papers, scientific and technical reports, data papers, Party/government official documents, institutional reports, competition submissions, acceptance materials, and other formal Chinese document workflows.

[Latest release](https://github.com/AIMFllyYS/gb-standard-docx-pdf/releases/latest) · [Source](https://github.com/AIMFllyYS/gb-standard-docx-pdf) · [Issues](https://github.com/AIMFllyYS/gb-standard-docx-pdf/issues)

## What this skill does

The skill routes a document to the correct standards profile before applying typography. It then keeps the manuscript, citations, images, tables, DOCX structure, target-office normalization, PDF export, and page-by-page inspection traceable.

It provides guidance and helpers for:

- document-family routing: official document, thesis, academic paper, technical report, data paper, book-like institutional report, or concise formal report;
- composition planning for 封面、题名页/扉页、目次、前言、致谢、后记 and related blocks, selected by document family rather than forced onto every PDF;
- current-standard verification and a requirement matrix;
- `GB/T 7714` reference and citation workflows;
- figure numbering, figure captions, source notes, alternative text, table numbering, and rights evidence;
- Chinese punctuation and numeral normalization;
- explicit East Asian/Western font mapping and cross-suite typography control;
- build toolchain survey and route agreement before generation: Word/WPS desktop, python-docx, Pandoc, XeLaTeX+ctex, Typst, or HTML print engines, chosen with the user rather than assumed;
- stable OOXML construction, inline images, fixed-width tables, real fields, and section/page setup;
- Word/WPS target-suite normalization and same-source PDF export;
- ordinary PDF checks and optional PDF/A routing for long-term preservation;
- optional audio readout edition (语音/有声版) with TTS engine routing, Chinese readout normalization, and ASR round-trip QA;
- structural DOCX/PDF preflight, PDF page rendering, contact sheets, and full visual QA.

## Important scope boundary

There is no single national layout profile for every Chinese Word/PDF document. `GB/T 9704` applies to Party/government official documents; it is not a universal thesis, project-report, business-report, or competition-report template. Exact thesis and journal typography normally comes from the recipient's current template.

The skill therefore labels every value as one of:

1. recipient or contract requirement;
2. applicable mandatory rule;
3. current applicable standard;
4. organization or discipline convention;
5. clearly marked fallback editorial choice;
6. renderer-compatibility measure.

It does not claim “national-standard certification” or “full compliance” without clause-level evidence.

## Standards baseline

The source register was checked on **2026-08-18**. The skill requires a fresh status check before each formal delivery.

| Document type | Primary standards route |
|---|---|
| Party/government official document | Current `GB/T 9704` plus issuing-organ rules |
| Degree thesis/dissertation | Current `GB/T 7713.1` plus university/graduate-school template |
| Academic paper | Current `GB/T 7713.2`, target journal rules, and current `GB/T 7714` |
| Scientific/technical report | Current `GB/T 7713.3`, contract/funder template, and current `GB/T 7714` |
| Data paper | Current `GB/T 7713.4` plus repository/journal rules |
| Bound institutional / book-like report | Recipient template first; book-like fallback; not a thesis or official-document claim |
| Concise formal report | Recipient template first; apply relevant standards selectively |

At the snapshot date, `GB/T 7714—2025` is the current reference standard and took effect on 2026-07-01. `GB/T 7714—2015` is obsolete. `GB/T 7713.1—2025` is the current thesis-writing standard and took effect on 2026-02-01. See [`skill/references/source-register.md`](skill/references/source-register.md) for official links and transition notes.

For academic illustrations and tables, the skill uses `CY/T 171—2019` and `CY/T 170—2019` as detailed publishing references. They are current industry standards, not universal mandatory national standards. Attribution and bibliographic citation do not replace a required copyright license or permission.

## Repository layout

```text
.
├── README.md
├── CONTRIBUTING.md
├── CHANGELOG.md
├── LICENSE
├── RELEASE_NOTES_v0.1.0.md
├── RELEASE_NOTES_v0.1.1.md
├── RELEASE_NOTES_v0.1.2.md
└── skill/
    ├── SKILL.md
    ├── agents/openai.yaml
    ├── references/
    └── scripts/
```

The `skill/` directory is the installable skill source. Release archives contain the skill package itself and exclude repository-only governance files.

## Install or use locally

Copy the `skill/` directory into the Codex skills directory, for example:

```text
%USERPROFILE%\.codex\skills\gb-standard-docx-pdf
```

On systems using `CODEX_HOME`, place it at:

```text
$CODEX_HOME/skills/gb-standard-docx-pdf
```

Then invoke it explicitly:

```text
Use $gb-standard-docx-pdf to package this Chinese manuscript as a standards-aligned DOCX and matching PDF.
```

The `.zip` and `.skill` release assets are equivalent ZIP containers. Use the extension expected by the receiving installer or workflow.

## Typical production sequence

1. Identify the document class, recipient template, target renderer, archival requirement, rights boundary, and whether an audio readout edition is requested.
2. Survey the available build toolchain (office suites, XeLaTeX/Typst/Pandoc, HTML print engines, DOCX libraries, installed Chinese fonts) and agree on the production route with the user before generating anything.
3. Check the current status and implementation date of each applicable standard.
4. Build a composition plan (which of 封面、扉页、目次、前言、致谢、后记 and other blocks apply), plus a requirements matrix, citation ledger, figure ledger, and source/permission register.
5. Select an explicit style profile. Do not silently combine official-document and poster/report conventions.
6. Build one source document with named styles, literal font mappings, real fields, inline images, and fixed table geometry.
7. Normalize in the target office suite and save a new final DOCX; on an agreed PDF-only route, compile from the frozen single source instead.
8. Export the PDF from that exact normalized DOCX in the same suite.
9. Run structural preflight, render the PDF, inspect the contact sheet, inspect every page, and compare the DOCX/PDF pair.
10. When the contract includes it, produce the audio readout edition from the frozen document and run its QA.

## Included helper scripts

### Word/WPS export — no-shell workflow

This branch intentionally does not ship an Office automation command. Follow [`skill/scripts/export_office.md`](skill/scripts/export_office.md): open the draft in the recipient's Word or WPS desktop application, update fields, save a new normalized DOCX, close and reopen it, then export the PDF from that exact reopened DOCX. Record the renderer/version and inspect the resulting pair.

This preserves the same-source DOCX/PDF invariant while remaining acceptable to skill registries that reject `.ps1` or `.sh` files.

### Structural preflight

```powershell
python skill/scripts/document_preflight.py `
  --docx final.docx `
  --pdf final.pdf `
  --require-a4 `
  --strict-theme-fonts `
  --strict-tables `
  --expect "正式题名" `
  --forbid "图片来源：网络" `
  --forbid "侵删" `
  --json-out preflight.json
```

The checker examines OOXML/PDF structure, A4 page sizes, literal fonts, theme-font residue, embedded images, fixed table geometry, fields, placeholders, comments/revisions, PDF fonts, text extraction, expected/forbidden phrases, and SHA-256. It deliberately reports that visual, citation/rights, and PDF/A validation remain separate gates.

### Page rendering and visual QA

```powershell
python skill/scripts/render_pdf_pages.py final.pdf qa/final-run --dpi 180 --columns 4
```

Open the contact sheet first, then inspect every `page-*.png`. A structurally valid DOCX or a successful PDF export is not visual proof.

## Citation and image policy

The skill rejects untraceable image notes such as `来源：网络`, `百度图片`, and `侵删`. Every borrowed or adapted figure/table needs:

- owner or creator;
- source citation;
- license, permission, statutory exception, or public-domain basis;
- allowed transformations;
- caption and source note;
- privacy/map/trademark/portrait review;
- alternative text where required.

For direct quotations, preserve wording and add a precise locator. For paraphrases, cite the source of the idea or data. Do not invent missing authors, dates, publishers, pages, DOI values, or access dates.

## Compliance language

Use bounded statements such as:

```text
按学校 2026 版模板编排，参考文献按 GB/T 7714—2025 整理。
版式参照 GB/T 9704—2012 的相关原则；本文不属于党政机关公文。
PDF 已由 Microsoft Word 生成并完成逐页视觉检查；未验证 WPS 渲染。
```

Do not say `国标认证`, `全面符合所有国标`, or `Word/WPS 完全兼容` unless the exact claim has an external certification or clause-level evidence.

## Development and release

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for standards updates, script tests, documentation changes, branch naming, and release procedure. See [`CHANGELOG.md`](CHANGELOG.md) for version history.

## License

The repository is released under the MIT License. See [`LICENSE`](LICENSE).

The standards themselves remain subject to their respective copyright and access terms. This repository summarizes how to route and verify standards; it does not redistribute copyrighted standard texts.
