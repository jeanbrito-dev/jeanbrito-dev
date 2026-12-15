---
name: github-portfolio-curator
description: >-
  Analyzes public GitHub repositories to evaluate technical complexity,
  architectural depth, and portfolio relevance, selecting the strongest projects
  to feature and identifying low-signal repos to exclude. Use when curating
  featured projects for a GitHub profile README.
---

# GitHub Portfolio Curator

Evaluates a developer's public repositories based on real engineering evidence rather than recency or star count, producing a curated selection of flagship projects.

## When to Activate

- Selecting which 2–4 repositories to highlight on a GitHub profile README.
- Auditing an account with many learning exercises, forks, or class assignments mixed with real systems.
- Documenting why specific projects demonstrate architectural maturity.

## Inputs

- GitHub username and public repository list (metadata, `package.json`/manifests, `README.md`, directory structure).
- Specific projects of interest named by the user (e.g., IFSP Eventos, MaréLN, IFormando).

## Outputs

- Ranked **Featured Projects** shortlist (typically 3–4 projects) with verified stack, architectural notes, and evidence.
- **Exclusion List** with brief rationale (e.g., introductory HTML/CSS exercises, empty repos).
- **Evidence Gap Report** for any named project not found in public repositories.

## Operational Instructions

1. **Inspect Real Repository Contents**:
   - Do not judge a repo solely by its name, `updated_at`, or star count.
   - Check root files, dependency manifests (`package.json`, `pom.xml`, `requirements.txt`), Dockerfiles, test configs, and `README.md`.
2. **Score Technical Complexity & Ownership**:
   - Prioritize multi-layer systems (API + database + auth + validation + tests + containerization), cross-platform integrations (backend + mobile/web clients), and deployed applications.
   - Group related repositories when they form a single product ecosystem (e.g., `ifsp-api` + `ifsp-mobile` as **IFSP Eventos**).
3. **Apply Strict Exclusion Rules**:
   - Exclude introductory coursework (`calculadora_simples`, `pagina_login`, `formulario_simples`, basic landing-page clones), empty repositories, and unmaintained experiments unless they showcase a unique technical domain (e.g., computer vision).
4. **Report Missing Evidence Explicitly**:
   - If a project requested by the user (e.g., `IFormando`) is not publicly visible under their GitHub account, state clearly that public evidence is missing—never invent a repository URL or description.

## Quality Criteria

- Every featured project has a verified GitHub URL, verified tech stack from manifests/code, and clear architectural rationale.
- Related backend/frontend/mobile repos are presented coherently rather than fragmenting the portfolio.
- Coursework clutter is excluded from featured slots.

## Limitations & Validation

- Private repositories and organization repos without public visibility cannot be inspected; they must be surfaced in the Evidence Gap Report for user confirmation.
