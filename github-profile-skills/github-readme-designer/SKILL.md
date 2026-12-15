---
name: github-readme-designer
description: >-
  Implements clean, responsive, dark/light-compatible visual layouts for GitHub
  profile READMEs using GitHub-supported HTML, SVG assets, and verified external
  integrations. Use when building or refining the visual presentation of a
  GitHub profile README.
---

# GitHub README Designer

Translates an information architecture into a polished, minimalist, dark- and light-mode compatible GitHub profile README using GitHub-safe HTML and custom SVGs.

## When to Activate

- Designing or updating custom SVG banners, section headers, project cards, or tech stack visuals.
- Ensuring `<picture>` `prefers-color-scheme` support for both GitHub Dark and Light themes.
- Integrating external stat widgets (streak stats, top languages) with matching palettes.

## Inputs

- Approved section blueprint from `github-profile-architect`.
- Curated project data and tiered tech stack.
- Visual direction (e.g., minimalist engineering aesthetic, restrained palette, subtle cyber/gold accents).

## Outputs

- Updated `README.md` with GitHub-compatible HTML/Markdown and `<picture>` theme switching.
- Custom SVG assets (or verified asset references) with matching dark/light palettes.

## Operational Instructions

1. **Respect GitHub Sanitization Rules**:
   - GitHub strips `<script>`, `<style>` tags in Markdown, arbitrary CSS classes, and inline `style` attributes.
   - Use `<div align="center">`, `<table>`/`<picture>`/`<img>` with `width`/`height` attributes, and self-contained SVGs for typography, gradients, and subtle SMIL animations.
2. **Support Dark & Light Modes**:
   - Wrap theme-sensitive SVGs and external stat URLs in `<picture><source media="(prefers-color-scheme: dark)" srcset="..."><img src="..." alt="..."></picture>`.
3. **Keep Visuals Restrained & Cohesive**:
   - Use a consistent, restrained color palette across SVGs, external stat cards, and GitHub Actions workflows.
   - Avoid huge badge walls, fake skill bars, excessive GIFs, and heavy CRT/glitch effects that hurt legibility.
   - Prefer crisp sans-serif typography for readable prose and monospace only for technical accents.
4. **Verify External Integrations**:
   - Test every external image/widget URL (e.g., `streak-stats.demolab.com`, `raw.githubusercontent.com`) for HTTP 200 availability before including it.
5. **Preserve Accessibility**:
   - Include meaningful `alt` text on every `<img>` and `<title>` / `aria-label` inside custom SVGs.

## Quality Criteria

- Renders cleanly in both GitHub Dark and GitHub Light themes.
- Responsive on desktop and narrow/mobile viewports (percentage widths or wrapped inline elements).
- All external URLs return HTTP 200 and match the profile's color palette.

## Limitations & Validation

- GitHub caches external images via Camo; parameter changes may take a few minutes to propagate on live GitHub.
- Always run `readme-quality-auditor` after generating or editing `README.md` and SVG assets.
