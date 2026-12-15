---
name: readme-quality-auditor
description: >-
  Audits a GitHub profile README and its referenced assets for Markdown/HTML
  validity, broken links or images, external widget availability, mobile
  readability, theme compatibility, and unsupported claims. Use before
  finalizing or publishing any GitHub profile README.
---

# README Quality Auditor

Performs a rigorous pre-publication quality, accuracy, and compatibility audit on a GitHub profile `README.md` and its local/external assets.

## When to Activate

- After generating or modifying a GitHub profile `README.md` or its SVG/image assets.
- Before committing or pushing profile changes to GitHub.

## Inputs

- `README.md` file path.
- Local asset files (`assets/...`) and external URLs referenced in `README.md`.
- Verified repository evidence list (to cross-check claims).

## Outputs

- Structured Audit Report categorizing checks as **PASS**, **WARN**, or **FAIL**:
  - Link & image reachability (local file existence + HTTP status for external URLs)
  - SVG XML validity & theme parity (`dark` vs `light` `<picture>` sources)
  - GitHub HTML/Markdown compatibility
  - Mobile readability & layout balance
  - Evidence & truthfulness check (no fabricated stats or unverified claims)

## Operational Instructions

1. **Verify All Local Asset Paths**:
   - Extract every `src="..."` and `srcset="..."` relative path in `README.md` and confirm the file exists on disk.
   - Parse every referenced `.svg` file as XML to confirm zero syntax errors.
2. **Verify External URLs & Widgets**:
   - Check HTTP status of external URLs (portfolio, GitHub repos, `streak-stats`, `languages.svg`). Note: LinkedIn may return HTTP 999 to automated clients; flag as `INFO/WARN (bot-protected)` rather than broken if the profile slug is valid.
3. **Audit Theme & Mobile Compatibility**:
   - Confirm every theme-sensitive `<picture>` has both a `prefers-color-scheme: dark` `<source>` and a light `<img>` fallback.
   - Check that multi-column `<img width="49%">` or side-by-side widgets stay within reasonable widths and include descriptive `alt` attributes.
4. **Audit Truthfulness & Restraint**:
   - Flag any stat, skill level, project claim, or timeline not backed by inspected repositories or explicit user input.
   - Flag excessive badges, fake progress bars, or broken relative links.

## Quality Criteria

- Zero `FAIL` items on local paths, SVG XML parsing, or GitHub-supported HTML.
- All discrepancies between repo metadata and actual dependencies (e.g., `mareln-backend` description vs `package.json`) are documented.

## Limitations & Validation

- Cannot visually render GitHub's live Camo proxy without pushing; validate local SVGs via XML parsing and external endpoints via HTTP GET.
