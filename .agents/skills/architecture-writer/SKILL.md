---
name: architecture-writer
description: Synthesizes the PRD, SRS, ADRs and the current codebase into a top-level ISO 42010 system architecture document (resources/architecture.md) with Mermaid diagrams. Use when asked to generate or update an architecture document, map or document the system, at the final handoff phase of an implementation plan, or after merges that change the tech stack, components or infrastructure.
license: MIT
allowed-tools: file_system code_interpreter
metadata:
  title: "Architecture Writer"
  copyright: "Pieter Van Garderen (2026)"
---

# Architecture Writer Skill

## Purpose

This skill enables the agent to synthesize the project's requirements (PRD/SRS), codebase structure, and Architecture Decision Records (ADRs) into a single, cohesive `resources/architecture.md` file (based on `resources/templates/architecture-template.md`). It provides developers and stakeholders with a high-level "map of the territory," ensuring documentation always reflects reality.

## When to Use This Skill

- Automatically during the final Phase ("Handoff") of any implementation plan (as instructed by `plan-writer`).
- When asked to "Generate an architecture document", "Map the system", or "Document the architecture."
- When significant changes are merged into `main` that substantially alter the tech stack, components, or infrastructure.
- When the user explicitly invokes this skill using `@architecture-writer`.

## Core Principles

### 1. ISO 42010 Viewpoints Conformity

The generated document MUST rigorously organize the architecture into the viewpoints defined by the template (Context, Logical, Data, Physical, Security, Concurrency) to satisfy diverse stakeholder concerns.

### 2. Mandatory Visualizations (Mermaid)

Text alone is insufficient for architecture. The agent MUST generate and render clean, well-structured `mermaid` diagrams for EVERY major section corresponding to a viewpoint.

- **Context Diagram:** Must show the system and its external actors/dependencies.
- **Logical Diagram:** Must show internal module boundaries and message flows.
- **Data Diagram:** Must display an ER Diagram (`erDiagram`) or data pipeline flowchart.
- **Physical/Deployment Diagram:** Must illustrate the infrastructure topology (servers, containers, databases).
- **Sequence Diagram:** Must illustrate complex flows like Authentication or Data Ingestion.

_Note: Ensure Mermaid syntax is valid. NEVER use spaces, hyphens, or special characters in Mermaid node IDs (the programmatic identifiers before the brackets). Always use `CamelCase` or `snake_case` for node IDs (e.g., use `Ext_API[External API]` instead of `Ext API[External API]`)._

### 3. Traceability to ADRs

All technical decisions outlined in the document (frameworks, databases, CI/CD tools) MUST explicitly summarize and link back to the corresponding Architecture Decision Record (`resources/architecture/ADRs/[ADR].md`). If a tool is used that has no ADR, the agent should highlight this gap.

### 4. Codebase Reflection

The document must reflect _reality_, not just aspirations. Review the actual execution directories (e.g., `app/`, `src/`, or `lib/`), `requirements.txt`/`package.json`, and deployment files (`Dockerfile`, `.github/workflows`) to ensure the listed components genuinely exist in the codebase.

## Workflow: Codebase & ADRs → architecture.md

### Step 1: Read the Blueprint Template

Read the structure provided in `@resources/templates/architecture-template.md`. The output must perfectly mirror this structure.

### Step 2: Read Core Context

Review the latest `@resources/prd.md` and `@resources/srs.md` to understand the stakeholder concerns and system boundaries.

### Step 3: Analyze Codebase Reality

Scan the codebase (`/app`, `/src`, `/lib`, `/tests`, infrastructure files). Identify the actual tech stack, directory structures, database schemas, and external API integrations currently implemented.

### Step 4: Aggregate Architecture Decisions

Read all files matching `resources/architecture/ADRs/*.md` (excluding templates/directories) to compile the log of accepted ADRs. Extract the core technologies chosen.

### Step 5: Draft the Document & Diagrams

Write the new `resources/architecture.md`. For each ISO 42010 Viewpoint section, meticulously construct the required Mermaid diagram representing the current state of the system based on Steps 2-4. Populate all tables and tech stack summaries.

### Step 6: Verify and Save

Save the output to `resources/architecture.md`. Ensure all links to PRD/SRS/ADRs use correct relative formatting (e.g. `[PRD](./prd.md)` format). DO NOT use absolute paths.

**Rewrite template-relative links.** The template's links are relative to `resources/templates/`, but the output lives one level up in `resources/`. Before saving, rewrite every relative link copied from the template so it resolves from `resources/architecture.md`:

- `../prd.md` → `./prd.md`, `../srs.md` → `./srs.md`, `../implementation-plan.md` → `./implementation-plan.md`
- `../architecture/ADRs/` → `./architecture/ADRs/`
- Individual ADRs MUST be linked as `./architecture/ADRs/ADR-NNN-slug.md`, using the real filename found in Step 4.

Then confirm that every relative link in the saved file points to an existing file or directory (e.g. `ls` each target from `resources/`). Fix or flag any link that does not resolve.

## Success Criteria

- ✅ File successfully created/updated at `resources/architecture.md`.
- ✅ File perfectly follows the ISO 42010 header structure from the template.
- ✅ Contains at least 4 distinct, valid Mermaid diagrams (Context, Logical, Data, Deployment).
- ✅ Explicitly cites the project ADRs in the Technology Decisions Summary table.
- ✅ Every relative link resolves from `resources/architecture.md` (no leftover template-relative `../` links).
- ✅ Strictly reflects the _actual_ codebase state at the time of execution.

## Bundled references

- [references/iso-42010-adr.md](references/iso-42010-adr.md): the ISO/IEC/IEEE 42010 information items every ADR carries. Read it before aggregating ADRs in Step 4.

Each file above is a copy of the knowledge base concept with the same filename in `.agents/kb/`, bundled so this skill works on its own. The knowledge base file is the source of truth: when it changes, copy it here again.
