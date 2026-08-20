# gb-standard-docx-pdf v0.2.0 — toolchain selection and audio edition (no-shell)

This release stays on the no-shell line and closes two workflow gaps: the build toolchain is now surveyed and agreed with the user before any page is generated, and the skill can derive an optional standards-aware audio readout edition (语音/有声版) from the frozen document.

## What changed

- **Build toolchain selection** (`references/toolchain-selection.md`): survey office suites, XeLaTeX/Typst/Pandoc, HTML print engines (WeasyPrint/Paged.js/Prince), DOCX libraries, and installed Chinese fonts; ask the deliverable-editability, layout-rigidity, content-profile, batch, environment, and acceptance-renderer questions; present concrete routes with trade-offs and wait for explicit agreement. Includes the decision matrix and per-route one-source invariants. A PDF-only route (LaTeX/Typst/HTML) is treated as a deliverable change, never a silent default.
- **Optional audio readout edition** (`references/audio-readout.md`): reading-order extraction from the frozen DOCX, Chinese readout normalization (多音字/专名词表、数字读法、停顿), TTS engine routing with licensing notes (edge-tts, Azure, 火山/阿里/腾讯, CosyVoice, GPT-SoVITS, fish-speech, Piper, ChatTTS), loudness targets aligned to `GY/T 377—2023`, and ASR round-trip QA with the polyphone blind spot called out.
- `SKILL.md`: new workflow steps 2 (toolchain survey and agreement) and 10 (optional audio edition); two new non-negotiable rules; two new stop conditions; description updated.
- `component-catalog.md` prose standardized to the English-with-Chinese-terms convention used by the other references; content unchanged.
- Tables of contents added to every reference longer than 100 lines.
- Source register gained speech/audio entries: `GB/T 21024—2007`, `GB/T 34145—2017`, `GB/T 44144—2024`, `GY/T 377—2023`, `GB/T 37668—2019`, plus DAISY/EPUB 3 Media Overlays notes.

## Safety and compatibility boundary

The package contains no `.ps1`, `.sh`, `.bat`, or `.cmd` file. It does not automate Office, launch a shell, or make network calls. DOCX normalization and PDF export must be performed visibly in the recipient's Word or WPS desktop application; alternative toolchains run only with the user's explicit agreement in their own environment.

This release does not claim clause-level transcription of any standard, does not ship TTS models or audio tooling, and treats the audio edition as an optional derivative — never a substitute for the DOCX/PDF pair, and never a publication-grade audiobook claim without matching evidence.

## Validation

- Python helper tests: passed.
- Relative Markdown links in `skill/`: checked.
- `SKILL.md` frontmatter: `name`/`description` conform to the Agent Skills specification (description third person, under 1024 characters, no angle brackets).
- Installable package contains no PowerShell, Bash, batch, or command-shell file.
