---
name: github-profile-architect
description: >-
  Designs the structural architecture, information hierarchy, and section flow
  of a GitHub profile README. Use when planning, restructuring, or auditing the
  layout and recruiter-readability of a developer's GitHub profile README.
---

# GitHub Profile Architect

Designs a clean, scannable, recruiter-friendly information architecture for a GitHub profile `README.md` without visual clutter or redundant sections.

## When to Activate

- Starting a new GitHub profile `README.md` from scratch.
- Refactoring a cluttered, overly long, or poorly organized profile README.
- Establishing section order, above-the-fold priority, and navigation clarity.

## Inputs

- Target developer identity and role positioning (e.g., Full Stack Developer).
- Curated list of featured projects and technical stack tiers.
- Available contact/portfolio links and verified activity widgets.

## Outputs

- A structured section blueprint specifying exact order, purpose, and maximum content density per section.
- Above-the-fold layout specification (hero, role summary, primary links).

## Operational Instructions

1. **Enforce Above-the-Fold Clarity**:
   - The first screen (~400px height) must immediately answer: *Who is the developer? What do they build? Where can I see their work or contact them?*
   - Limit primary CTA links to 3–4 high-signal destinations (Portfolio, LinkedIn, GitHub/Email).
2. **Establish a 5–6 Section Maximum**:
   - Recommended canonical order:
     1. **Header / Identity** (Hero banner + concise positioning + primary links)
     2. **Engineering Focus & Snapshot** (Role, primary focus, location/availability, core principles)
     3. **Featured Projects** (2–4 high-impact projects with architecture/stack context)
     4. **Technical Stack** (Categorized and tiered by real usage, not an undifferentiated wall of icons)
     5. **GitHub Activity** (Optional, max 2 compact live cards side-by-side)
     6. **Minimal Footer** (Clean closing line)
3. **Eliminate Low-Signal Sections**:
   - Remove generic motivational quotes, visitor counters, trophy shelves, fake skill progress bars, and "currently learning" lists that repeat the tech stack.
4. **Enforce Scannability**:
   - Keep prose blocks under 3–4 lines.
   - Use consistent visual rhythm (headings, card spacing, two-column grids on desktop that stack cleanly on narrow viewports).

## Quality Criteria

- A technical recruiter can grasp the developer's specialty and strongest 2–4 projects within 15 seconds.
- Zero redundant sections or competing visual focal points.
- Every section earns its vertical space with concrete engineering signal.

## Limitations & Validation

- Does not write final marketing copy (delegate to `developer-personal-branding` and `technical-documentation-writer`).
- Validate the resulting blueprint against `readme-quality-auditor` to confirm mobile stacking and GitHub Flavored Markdown compatibility.
