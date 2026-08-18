# Contributing

Thank you for improving `gb-standard-docx-pdf`. Contributions should make document production more accurate, more traceable, and more portable across the declared target office suites.

## Before opening a change

Read the current [`skill/SKILL.md`](skill/SKILL.md) and the reference relevant to your change. Keep the skill self-contained and preserve progressive disclosure: shared routing belongs in `SKILL.md`; detailed, conditional procedures belong in `skill/references/`.

## Standards changes

When changing a standard number, version, status, implementation date, or claimed requirement:

1. Verify it on the National Public Service Platform for Standards Information or the responsible authority's official source.
2. Record the check date, official URL, status, and replacement relationship in `skill/references/source-register.md`.
3. Explain whether the rule is mandatory, recommended, an industry standard, a recipient requirement, or a fallback editorial choice.
4. Update all references that route or describe the rule.
5. Do not reproduce copyrighted standard text beyond what is legally permitted; summarize and link to the authorized source.

## Content changes

- Keep “required by standard”, “required by recipient”, “fallback”, and “renderer compatibility” visibly separate.
- Do not turn `GB/T 9704` into a universal thesis/report template.
- Do not state that a font, size, margin, citation format, or PDF profile is universal unless the applicable source truly fixes it.
- Keep citations, figure/table source notes, permissions, privacy, map, portrait, and trademark boundaries explicit.
- Do not add fabricated examples that look like real legal, bibliographic, medical, statistical, or compliance evidence.

## Script changes

Run:

```powershell
python -B -m unittest -v skill/scripts/test_helpers.py
python -B -m py_compile skill/scripts/document_preflight.py skill/scripts/render_pdf_pages.py
```

For changes to DOCX/PDF inspection, add a focused test fixture. Keep generated caches and QA renders out of commits.

## Documentation style

Use plain Chinese for user-facing guidance, stable English filenames/identifiers, explicit caveats, and links to authoritative sources. Prefer short concrete instructions over slogans. Explain the evidence needed for a claim.

## Release procedure

Use the branch convention `release/v<version>-<scope>` for release variants. The current no-shell line uses `release/v0.1.2-no-shell`.

1. Update `CHANGELOG.md` and add release notes.
2. Re-run the skill validator, script tests, and link checks.
3. Verify that `skill/` contains only installable skill files and that restricted shell extensions are absent.
4. Create equivalent `.zip` and `.skill` containers from the same package bytes.
5. Record SHA-256 for both assets.
6. Tag a semantic version such as `v0.1.0`.
7. Create the GitHub Release with the release notes and both assets.
8. Download the published assets and compare their hashes to the local files.

For a no-shell release, also confirm that the package contains no `.ps1`, `.sh`, `.bat`, `.cmd`, or other shell executor. Replace automation with a Markdown procedure that preserves the same-source export invariant and names the target Word/WPS renderer.

## Pull requests

Describe:

- the user-facing problem;
- the affected document class or renderer;
- the authoritative source or evidence;
- files changed;
- tests and checks run;
- any untested renderer, PDF/A level, accessibility surface, or rights assumption.
