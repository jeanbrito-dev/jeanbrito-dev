---
name: github-profile-excellence
description: >-
  Orchestrates the end-to-end GitHub profile optimization workflow by
  coordinating architecture, personal branding, portfolio curation, visual
  design, technical writing, and quality auditing. Use when building or
  completely optimizing a developer's GitHub profile README.
---

# GitHub Profile Excellence (Orchestrator)

Coordinates all six specialized profile-optimization skills in a deterministic, evidence-first pipeline to produce a production-ready GitHub profile `README.md`.

## When to Activate

- User asks for a complete GitHub profile README creation or optimization.
- Coordinating multi-step research, curation, copywriting, visual asset generation, and auditing.

## Inputs

- GitHub username / profile URL.
- Initial developer context and positioning notes.
- Workspace repository (if editing an existing profile repo).

## Outputs

- Production-ready `README.md` (and updated local SVG/workflow assets if applicable).
- Complete Audit Report, Featured Project Rationale, Visual Design Summary, and Evidence Gap List.

## Operational Instructions

Execute the following stages in order:

1. **Research the Developer**:
   - Fetch GitHub user metadata and public repository list via GitHub API.
   - Inspect `package.json`, `README.md`, Dockerfiles, and directory trees of candidate repositories.
2. **Curate Featured Portfolio** (`github-portfolio-curator`):
   - Rank repositories by architectural complexity, real-world scope, and integration depth.
   - Group related repos (e.g., API + Mobile) and exclude introductory coursework.
   - Log any requested projects lacking public evidence.
3. **Establish Positioning & Narrative** (`developer-personal-branding`):
   - Define role positioning, strengths, and tiered tech stack grounded in repo evidence.
4. **Architect the README** (`github-profile-architect`):
   - Lock the 5–6 section hierarchy and above-the-fold layout.
5. **Write Technical Copy** (`technical-documentation-writer`):
   - Draft concise, buzzword-free descriptions for bio, snapshot, and featured projects.
6. **Design & Implement Visuals** (`github-readme-designer`):
   - Update/generate dark & light SVGs, `README.md` `<picture>` blocks, and matching stat widget parameters.
7. **Audit & Validate** (`readme-quality-auditor`):
   - Validate all local paths, SVG XML, external URLs, dark/light parity, and factual accuracy.
8. **Deliver Summary**:
   - Present the final `README.md`, design rationale, project curation decisions, audit results, and missing information requiring user input.
   - **Never** push or publish to the remote repository without explicit user authorization.

## Quality Criteria

- All 7 stages executed in order with traceable evidence.
- Zero fabricated claims, zero broken local assets, and clean dark/light rendering.

## Limitations & Validation

- Requires GitHub API or local repository access to verify project claims; missing public evidence must be reported explicitly rather than inferred.
- Always run `readme-quality-auditor` as the final gate before delivering `README.md`.
