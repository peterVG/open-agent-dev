---
type: Project Standard
title: Agent Skills 1.0 Specification
description: The open Agent Skills format (SKILL.md, frontmatter fields, progressive disclosure, file
  references) and this repository's conventions for writing skills under .agents/skills/.
tags:
- agents
- skills
- progressive-disclosure
- standards
status: stable
generated:
  by: process:kb-synthesizer
  at: '2026-12-19T19:27:24Z'
sources:
- id: agent-skills-spec
  resource: https://agentskills.io/specification
  title: Agent Skills format specification
kb-title: Agent Skills 1.0 Specification
last-updated: '2026-12-19T19:27:24Z'
domain: Agent Framework, Standards
---

# Agent Skills 1.0 Specification

**Purpose:** This document is the project synthesis of the open Agent Skills format specification.[^agent-skills-spec] It defines how a skill is packaged, how AI agents load it, and which additional conventions apply in this repository. AI agents that write, revise or review a skill under `.agents/skills/` MUST follow it.

**Version note:** The published specification carries no version number. "Agent Skills 1.0" is this project's label for the specification text as retrieved on 2026-12-19. If the published text changes, revise this file and re-check every skill against it.

## Core Principles

### 1. Progressive Disclosure (Context Optimization)
To avoid overwhelming the agent's context window (which leads to hallucinations and cognitive degradation), agents MUST NOT load all available information upfront.
*   **Actionable Rule:** Agents must selectively load reference materials or technical specifications (e.g., from a skill's `references/` directory, `.agents/kb/` or `resources/references/`) *only* when the current task explicitly requires that deep domain knowledge.

### 2. Vendor Neutrality
Agent skills and instructions MUST NOT be hardcoded to rely on the proprietary quirks of a single AI model (e.g., Claude, Gemini, OpenAI).
*   **Actionable Rule:** Use standard industry formats (Markdown, YAML, JSON) for definitions. Ensure that prompt instructions are clear, logical, and universally understandable by any capable frontier model. Use standard terminology (like RFC 2119).

### 3. Multi-Tool Support
Agents are expected to combine multiple specialized tools dynamically to solve complex problems.
*   **Actionable Rule:** When a skill defines `allowed-tools` (e.g., web search, code execution, file system), the agent MUST proactively use these tools to verify reality rather than relying on its pre-trained memory. (e.g., *Always* search the web to verify a library version; *always* run a script to validate a cost calculation).

### 4. Explicit Grounding (Knowledge Bases)
The repository acts as the primary source of truth. The agent's pre-trained knowledge is secondary.
*   **Actionable Rule:** Whenever a standard, terminology, or framework rule is defined in `.agents/kb/` or `AGENTS.md`, the agent MUST adopt that definition over its own internal biases.

## Skill Directory Structure

A skill is a directory that contains, at minimum, a file named exactly `SKILL.md`.[^agent-skills-spec] In this repository every skill lives at `.agents/skills/<name>/`.

```text
.agents/skills/<name>/
├── SKILL.md          # Required: frontmatter metadata + instructions
├── scripts/          # Optional: executable code the agent can run
├── references/       # Optional: documentation the agent reads on demand
└── assets/           # Optional: templates and other static resources
```

*   The file MUST be named `SKILL.md`. A name such as `SKILL-<name>.md` is not recognised by clients that implement the specification, so the skill is never discovered.
*   The directory name MUST equal the `name` field in the frontmatter.
*   A skill directory MAY contain other files and directories. `scripts/`, `references/` and `assets/` are the conventional names.

## `SKILL.md` Frontmatter

`SKILL.md` MUST start with YAML frontmatter, followed by a Markdown body. The specification defines six fields and no others.[^agent-skills-spec]

| Field | Required | Constraints |
|---|---|---|
| `name` | Yes | 1-64 characters. Lowercase letters `a-z`, digits `0-9` and hyphens only. MUST NOT start or end with a hyphen. MUST NOT contain consecutive hyphens (`--`). MUST match the parent directory name. |
| `description` | Yes | 1-1024 characters. SHOULD say what the skill does **and** when to use it, with the keywords a user would use. |
| `license` | No | A licence name, or the name of a bundled licence file. Keep it short. |
| `compatibility` | No | 1-500 characters. Environment requirements only (intended product, system packages, network access). Most skills do not need it. |
| `metadata` | No | A map from string keys to string values, for properties the specification does not define. |
| `allowed-tools` | No | A single **space-separated string** of pre-approved tools (e.g. `allowed-tools: web_search code_interpreter`). Experimental; support varies between agents. |

Rules that follow from the table:

*   **No other top-level keys.** A property the specification does not define (author, copyright, version, display title) MUST go under `metadata`. A top-level `copyright` or `references` key is non-conformant.
*   **`name` is an identifier, not a title.** `name: prd-writer` is valid. `name: PRD Writer` is not (uppercase and a space). Put a human-readable title in `metadata.title`.
*   **`allowed-tools` is a string, not a YAML list.** A list (`- web_search`) is non-conformant.
*   **`metadata` values are strings.** Quote anything YAML would read as another type (`version: "1.0"`).
*   **There is no `references` field.** Link reference files from the body instead (see "File References").

### Project conventions for frontmatter

Every skill in this repository uses this shape:

```yaml
---
name: prd-writer
description: Generates a baseline Product Requirements Document (resources/prd.md) from the product vision and reference materials, with a source citation for every requirement. Use when asked to generate, draft or baseline a PRD, or to turn a product vision into product requirements.
license: MIT
allowed-tools: web_search
metadata:
  title: "PRD Writer"
  copyright: "Pieter Van Garderen (2026)"
---
```

*   `license` is REQUIRED in this repository.
*   `metadata.title` holds the human-readable name. `metadata.copyright` holds the copyright notice.
*   Omit `allowed-tools` when the skill needs no pre-approved tool. Omit `compatibility` unless the skill has a real environment requirement.

### Writing the `description`

`name` and `description` are the only parts of a skill an agent sees before it decides to activate the skill. Triggers written only in the body ("When to Use This Skill") are loaded too late to influence that decision.[^agent-skills-spec]

*   State what the skill produces, in the third person, in one sentence.
*   Follow with "Use when ..." and list the requests and situations that should activate it, using the words a user would type.
*   Avoid a colon followed by a space inside an unquoted description; YAML reads it as a nested key. Quote the value if one is needed.

Good: `Extracts text and tables from PDF files, fills PDF forms, and merges multiple PDFs. Use when working with PDF documents or when the user mentions PDFs, forms, or document extraction.`

Poor: `Helps with PDFs.`

## `SKILL.md` Body

The Markdown body holds the instructions. The specification sets no format for it and recommends step-by-step instructions, examples of inputs and outputs, and common edge cases.[^agent-skills-spec] Skills in this repository SHOULD use these sections:

1.  **Purpose:** What the skill does.
2.  **When to Use This Skill:** The triggers, repeated from the description in more detail.
3.  **Workflow Steps:** Sequential steps (pseudo-code such as `AGENT: [Loads ...]` is acceptable) guiding the agent's actions.
4.  **Success Criteria:** A verifiable checklist of what the skill must produce.

## Progressive Disclosure Budgets

Agents load a skill in three stages.[^agent-skills-spec] Structure every skill to fit them:

| Stage | What is loaded | When | Budget |
|---|---|---|---|
| 1. Metadata | `name` and `description` | At startup, for every skill | About 100 tokens |
| 2. Instructions | The whole `SKILL.md` body | When the skill is activated | Under 5,000 tokens recommended, and under 500 lines |
| 3. Resources | Files in `scripts/`, `references/`, `assets/` | Only when a step needs them | As needed |

*   Estimate tokens as characters divided by four.
*   When `SKILL.md` approaches either limit, move detail out of it and leave a one-line pointer that says what the file contains and when to read it.
*   What to move first: directory trees, verbatim file contents the skill writes out, long examples, and background material.

## Optional Directories

*   **`scripts/`**: Executable code. Scripts SHOULD be self-contained or document their dependencies, give helpful error messages, and handle edge cases.
*   **`references/`**: Documentation the agent reads on demand. Keep each file focused on one topic, because smaller files use less context.
*   **`assets/`**: Static resources, such as templates for files the skill generates, images and data files. In this repository, the verbatim content of a file a skill creates (a rule file, a README, `.gitignore` additions) goes here.

## File References

When `SKILL.md` refers to another file in the skill, it MUST use a path relative to the skill root, as a Markdown link, e.g. `[the Tauri reference](references/tauri-2.md)`. References SHOULD stay one level deep from `SKILL.md`: a reference file SHOULD NOT send the agent on to further reference files.[^agent-skills-spec]

A Markdown link MUST NOT leave the skill root (`../../kb/...`, `../../rules/...`, `../other-skill/SKILL.md`). A skill that links outside its own directory breaks when it is copied to another project. Use these forms instead:

| The skill needs | Do this |
|---|---|
| A knowledge base concept from `.agents/kb/` | Copy the concept file into the skill's `references/` directory and link to the copy. |
| A repository rule from `.agents/rules/` | Name it by its repository path in code formatting: `` `.agents/rules/sync-logic.md` ``. Do not copy rules; they are enforced repository-wide and a copy would drift. |
| Another skill | Name it by its skill name in code formatting: `` `feature-writer` ``. |
| A project document the skill reads or writes (`resources/prd.md`, `.agents/kb/index.md`) | Name it by its repository path in code formatting. |

Paths that appear inside an example of the skill's **output** (for instance a sample SRS line that links to `../prd.md`) are not file references of the skill and are left as the output requires.

### Knowledge base copies

*   The file in `.agents/kb/` is the source of truth. The copy in a skill's `references/` directory exists so the skill works on its own.
*   When a knowledge base concept changes, copy it again into every skill that bundles it. Find the copies by filename under `.agents/skills/*/references/`.
*   Inside a copy, rewrite any Markdown link that would leave the skill root into a code-formatted repository path. In its OKF frontmatter, adjust any relative `resource` path so it still resolves from the copy's location (`../../resources/...` in `.agents/kb/` becomes `../../../../resources/...` in a skill's `references/` directory). Leave the rest of the file unchanged.
*   `SKILL.md` MUST list each bundled copy in a "Bundled references" section that says what the file contains and when to read it.

## Conformance Checklist

Before a new or revised skill is committed, confirm every item:

- [ ] The directory is `.agents/skills/<name>/` and contains a file named exactly `SKILL.md`.
- [ ] `name` equals the directory name, is 1-64 characters, uses only lowercase letters, digits and single hyphens, and does not start or end with a hyphen.
- [ ] `description` is 1-1024 characters and states both what the skill does and when to use it.
- [ ] The frontmatter has no top-level key other than `name`, `description`, `license`, `compatibility`, `metadata` and `allowed-tools`.
- [ ] `allowed-tools`, if present, is one space-separated string.
- [ ] `metadata` is a map of string keys to string values and carries `title` and `copyright`.
- [ ] `SKILL.md` is under 500 lines and under about 5,000 tokens; larger detail sits in `references/` or `assets/` behind a pointer.
- [ ] No Markdown link in the skill leaves the skill root.
- [ ] Every bundled knowledge base copy matches its source in `.agents/kb/` and is listed under "Bundled references".
- [ ] Every document that points at the skill (root `README.md`, `.agents/README.md`, templates) uses the path `.agents/skills/<name>/SKILL.md`.

The specification names a reference validator, `skills-ref`, that checks the frontmatter and naming rules.[^agent-skills-spec] It is not bundled with this repository. The specification gives this invocation:

```bash
skills-ref validate .agents/skills/<name>
```

[^agent-skills-spec]: Agent Skills format specification, https://agentskills.io/specification, retrieved 2026-12-19.
