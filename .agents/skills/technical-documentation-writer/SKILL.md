---
name: technical-documentation-writer
description: >-
  Writes concise, technically accurate descriptions of software projects,
  architectures, backend/frontend/database responsibilities, and engineering
  decisions. Use when authoring project summaries and technical copy for a
  GitHub profile README.
---

# Technical Documentation Writer

Produces clear, concrete, jargon-disciplined technical copy that explains what a system does, how it is architected, and what technologies power it.

## When to Activate

- Writing project card descriptions, architectural summaries, or bio copy.
- Translating raw `package.json` dependencies and folder structures into crisp engineering statements.
- Reviewing copy to eliminate vague marketing language.

## Inputs

- Curated project shortlist with verified manifests, READMEs, and architecture notes.
- Developer positioning and target audience (recruiters, tech leads, engineering peers).

## Outputs

- Concise project descriptions (1–2 sentences each) highlighting domain, architecture, and key technical choices.
- Accurate, evidence-backed copy for the profile's About and Stack sections.

## Operational Instructions

1. **Lead with System Purpose & Architecture**:
   - State *what* the software is and *how* it is structured (e.g., *"Modular REST API with NestJS, Prisma, and PostgreSQL serving mobile and admin clients"*), not generic hype.
2. **Name Specific Technical Choices**:
   - Reference concrete patterns observed in the codebase: JWT/Passport authentication, Zod/class-validator DTO validation, Swagger/OpenAPI contracts, Docker Compose environments, TanStack Query state management, Vitest e2e/unit testing.
3. **Keep Copy Scannable**:
   - Project card summaries: max 15–25 words when inside compact SVG/HTML cards, or 1–2 crisp sentences in Markdown.
   - About section: max 3–4 lines focused on engineering focus, full-stack integration, and code quality.
4. **Maintain Language Consistency**:
   - Use one consistent language across the profile (e.g., English for international recruiter reach, or Portuguese if targeting local teams—never mix languages accidentally within the same section).

## Quality Criteria

- Every technical term in the copy corresponds to verified dependencies or code.
- Zero buzzwords (*revolutionary, seamless, cutting-edge, world-class*).
- Descriptions clearly differentiate backend, frontend/mobile, and database responsibilities.

## Limitations & Validation

- Never infer undocumented features (e.g., "microservices", "CI/CD pipeline", "99.9% uptime") unless directly observed in repository files.
