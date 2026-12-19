---
name: prd-writer
description: Generates a baseline Product Requirements Document (resources/prd.md) from the product vision and reference materials, with a source citation for every requirement. Use when asked to generate, draft or baseline a PRD, or to turn a product vision into product requirements.
license: MIT
allowed-tools: web_search
metadata:
  title: "PRD Writer"
  copyright: "Pieter Van Garderen (2026)"
---

# PRD Writer Skill (PRD Generator)

## Purpose

This skill drafts a comprehensive Product Requirements Document (PRD) by interpreting the `resources/product-vision.md` and invoking the **Requirements Extractor** skill to automatically pull constraints and requirements from the files in `resources/references/`.

## When to Use This Skill

- When the user asks to "Generate a baseline PRD" or uses the `/prd-writer` command.

## Workflow

### Step 1: Read the Vision
Read the `resources/product-vision.md` file to understand the overarching business goal, target users, and value proposition. Look for references to specific standards or laws.

### Step 2: Invoke Requirements Extractor
Call the **Requirements Extractor** skill to scan any documents provided in the `resources/references/` folder (such as standards, laws, and regulations). The extractor will return functional and user requirements with strict traceability (source filename and section/page number).

### Step 3: Read Principles
Read the `AGENTS.md` file to ensure the PRD aligns with the stated architectural and project principles (e.g., Scale-to-Zero, Privacy by Design).

### Step 4: Draft the PRD
Draft the `resources/prd.md` document using the structure from `resources/templates/prd-template.md`. 
Ensure that:
- Core features from the product vision are translated into specific functional and user requirements. Add a source citation for each requirement derived from the product-vision.md document.
- The extracted requirements from the `resources/references/` are heavily integrated.
- Every extracted requirement from files in `resources/references/` maintains its traceability citation as provided by the Requirements Extractor.

### Step 5: Update Project Overview
Read the newly finalized `resources/prd.md` and the original `resources/product-vision.md` to synthesize a concise project overview (1-2 paragraphs). Inject this overview directly into the `# About this project` section of the root `README.md` file, replacing the placeholder note.

### Step 6: Final Review
Present the generated `resources/prd.md` and the updated `README.md` to the user for review and refinement.

## Bundled references

- [references/rfc-2119-req-terms.md](references/rfc-2119-req-terms.md): the RFC 2119 requirement keywords (MUST, SHOULD, MAY). Read it before drafting requirements in Step 4, and word every requirement with those keywords.

Each file above is a copy of the knowledge base concept with the same filename in `.agents/kb/`, bundled so this skill works on its own. The knowledge base file is the source of truth: when it changes, copy it here again.
