---
name: kb-synthesizer
description: Synthesizes raw reference documents in resources/references/ into token-efficient, OKF v0.2-conformant concept files under .agents/kb/. Use when asked to synthesize a specification, standard or whitepaper into a knowledge base file, to build or extend the knowledge base, after vision-writer when new reference files need synthesis, or when revising existing KB entries for OKF compliance.
license: MIT
allowed-tools: code_interpreter
metadata:
  title: "Knowledge Base Synthesizer"
  copyright: "Pieter Van Garderen (2026)"
---

# Knowledge Base (KB) Synthesizer Skill

## Purpose

This skill reads raw technical documents in `resources/references/` (PDFs, whitepapers, specs) and synthesizes them into **high-signal, token-efficient Markdown concept files** in `.agents/kb/`.

**Mandatory output format:** Every concept file MUST be a conformant **Open Knowledge Format (OKF) v0.2** document. The project's OKF rules are bundled with this skill in [references/okf.md](references/okf.md). Agents MUST load that concept (or this skill) before writing or revising KB entries.

`.agents/kb/` is treated as an **OKF Knowledge Bundle**: a directory of concept `.md` files, optional `index.md` / `log.md`, and progressive disclosure toward heavier sources under `resources/references/`.

## When to Use This Skill

- Explicit user request (e.g., "Synthesize the OAuth 2.1 spec into a KB file").
- After `vision-writer` when the user confirms new reference files should be synthesized.
- When revising existing `.agents/kb/` entries for OKF compliance.

## Prerequisites

Before writing any KB file, the agent MUST:

1. Read [references/okf.md](references/okf.md) (OKF v0.2 synthesis).
2. Confirm the target reference exists under `resources/references/` (or is an internal project standard without a PDF).
3. Never use reserved OKF filenames for concepts: **`index.md`** and **`log.md`** only.

---

## Workflow

### Step 1: Target Identification

Identify which file(s) in `resources/references/` (or which project standard) to synthesize. Confirm they exist and are readable.

### Step 2: Boilerplate Stripping

Read the source. Ignore tables of contents, legal preambles, marketing fluff, and non-engineering context.

### Step 3: Extraction & Synthesis

Extract actionable content only:

- **Constraints / laws** — MUST / MUST NOT rules
- **Data models** — schemas, required fields, payloads
- **Workflows** — mandatory sequences
- **Security / privacy** — crypto, audit, trust parameters

Rewrite as concise Markdown (headings, lists, tables). Do **not** paste long paragraphs. Prefer structural markdown (OKF §4.2).

### Step 4: Write as an OKF Concept (REQUIRED)

Every non-reserved `.md` file under `.agents/kb/` MUST satisfy OKF v0.2 conformance ([references/okf.md](references/okf.md) §11):

1. Parseable YAML frontmatter (`---` … `---`).
2. Non-empty **`type`** field.
3. If `index.md` / `log.md` are present at any level, they follow OKF §8 / §9 (not concept frontmatter, except root `index.md` MAY have `okf_version`).

#### Required frontmatter

| Key | Rule |
|-----|------|
| `type` | **REQUIRED.** Descriptive concept kind. Examples for this bundle: `Reference`, `Project Standard`, `Protocol`, `Playbook`. Not centrally registered; unknown types MUST be tolerated by consumers. |

#### Recommended frontmatter (SHOULD)

| Key | Rule |
|-----|------|
| `title` | Human display name |
| `description` | One-line summary (for `index.md` / search) |
| `resource` | Canonical URI of the underlying standard/spec when one exists |
| `tags` | YAML list of short categorization strings |

#### Provenance, trust, lifecycle (SHOULD for synthesized specs)

| Family | Keys | Rules (see okf.md §5) |
|--------|------|------------------------|
| Provenance | `sources` | List of entries; each entry **REQUIRES** `resource` (URL, bundle-relative `/path`, or scope descriptor). Use stable `id` when body footnotes cite the source. Optional credibility: `author`, `usage_count`, `last_modified`; optional sibling `usage_window`. |
| Trust | `generated`, `verified` | `generated: { by, at }` — `by` is an **actor** (§7). `verified` is a list of `{ by, at }` (bare mapping ≡ one-element list). |
| Lifecycle | `status`, `stale_after` | `status`: `draft` \| `stable` \| `deprecated` (absent ⇒ `stable`). `stale_after` is optional. |

**Timestamp-valued keys** (`generated.at`, `verified[].at`, `sources[].last_modified`, `usage_window.from`, `usage_window.to`, `stale_after`, and extension `last-updated`): write an ISO 8601 datetime with an explicit UTC offset, the same shape as `generated.at` below (for example `2026-09-23T00:00:00Z`). A concept is stale when `now >= stale_after`. Only `log.md` headings use `YYYY-MM-DD` (step 5). Full rules: [references/okf.md](references/okf.md) §5.

**Actor convention** (`generated.by`, `verified[].by`, `sources[].author`):

- Agents/tools: `<producer>/<version>` (e.g. `kb-synthesizer/1.0`)
- People: `human:<id>`
- Processes: `process:<id>` (e.g. `process:kb-synthesizer`)

Default for machine-written KB entries:

```yaml
generated:
  by: process:kb-synthesizer
  at: 2026-07-26T00:00:00Z   # use actual UTC write time (RFC 3339 / ISO 8601)
status: stable
```

#### Project extension keys (MAY — MUST NOT be rejected by consumers)

Preserve project metadata as OKF extensions (§4.1):

| Key | Purpose |
|-----|---------|
| `kb-title` | Alias of title for older tooling (SHOULD match `title`) |
| `source-url` | Canonical public web URL of the specification. Record local `resources/references/` paths in `sources[].resource`, not in a separate key. |
| `spec-version` | Version string of the source standard |
| `domain` | Short domain label(s) |
| `last-updated` | ISO 8601 when this concept was last revised |

#### Per-claim attribution

When a body claim derives from a source, use a markdown footnote whose label equals `sources[].id`:

```markdown
Clients MUST use PKCE with the authorization code grant.[^oauth-2-1-4.1.1]

[^oauth-2-1-4.1.1]: OAuth 2.1 §4.1.1 Authorization Request
```

Also allow inline `(Source: §X)` citations for dense constraint lists.

#### Body structure

- No required body sections.
- Prefer: purpose/TL;DR, mental model tables, constraints, data models, workflows, agent rules, decision tables.
- Conventional headings when applicable: `# Schema`, `# Examples`, `# Computation` (Attested Computation only).
- Cross-links: prefer bundle-relative `/concept-id` form only when documenting full OKF bundles; within `.agents/kb/` use relative links such as `[OKF](./okf.md)` (portable, repo-friendly).
- Consumers MUST tolerate broken links; still prefer correct relative paths.

#### Filename rules

- Concept ID = path within the bundle **without** `.md`.
- Use intuitive kebab-case names: `oauth-2-1.md`, `openapi-3-1.md`, `rfc-2119-req-terms.md`.
- **MUST NOT** name a concept `index.md` or `log.md`.

#### Template (copy and fill)

```markdown
---
type: Reference
title: <Human title>
description: <One-line summary for agents and index.md>
resource: <https://… canonical URL or omit>
tags: [<tag>, <tag>]
status: stable
generated:
  by: process:kb-synthesizer
  at: <RFC3339 UTC>
sources:
  - id: primary
    resource: resources/references/<filename>
    title: <Source title>
    author: process:<publisher-or-org>
kb-title: <same as title>
source-url: <https://…>
spec-version: "<version>"
last-updated: <RFC3339 UTC>
domain: <Domain labels>
---

# <Title>

**Purpose:** …

**TL;DR:** …

## Key Constraints
- … (Source: §…)

[^primary]: <Source title>
```

### Step 5: Bundle maintenance

After adding or revising concepts under `.agents/kb/`:

1. **Update `index.md`** (OKF §8) at the bundle root: no concept frontmatter except optional `okf_version: "0.2"`. List concepts with title + description from frontmatter. Group under section headings.
2. **Optionally append `log.md`** (OKF §9): newest-first date headings (`YYYY-MM-DD`), prose entries.
3. **Do not** put concept frontmatter on `index.md` / `log.md` beyond root `okf_version`.
4. `README.md` MAY exist as human orientation; if kept, either give it OKF concept frontmatter (`type`) or treat it as a non-concept sidecar documented in `index.md`. Prefer pointing humans at `index.md` for the OKF listing.

### Step 6: Finalization & validation

1. Save to `.agents/kb/<concept-id>.md`.
2. Validate:
   - YAML frontmatter parses.
   - `type` is non-empty.
   - Filename is not reserved.
   - `sources[].resource` present when `sources` is used.
   - `generated.by` uses actor convention when `generated` is present.
   - Timestamp-valued keys, when present, use the UTC-instant form in Step 4.
   - Footnote labels match `sources[].id` when footnotes are used.
3. Present the file path and a short summary to the user.

---

## What this skill MUST NOT do

- Emit legacy-only frontmatter without `type` (pre-OKF `kb-title` alone is **non-conformant**).
- Reject or omit unknown extension keys when round-tripping existing concepts.
- Store attestation **receipts** in the bundle (runtime only; OKF §10).
- Invent normative requirements not present in the source reference.
- Use absolute host filesystem paths in permanent docs (project links-enforce rule).

---

## Success Criteria

- ✅ **OKF conformance:** Every concept has parseable frontmatter + non-empty `type`; reserved files follow §8/§9.
- ✅ **High signal-to-noise:** Actionable rules only; fluff stripped.
- ✅ **Traceability:** Rules point to source sections; `sources` / footnotes used for primary references.
- ✅ **Provenance & trust:** Synthesized specs include `sources` and `generated` (and `status`).
- ✅ **Location:** File lives in `.agents/kb/`; `index.md` lists it.
- ✅ **Portable links:** Relative Markdown links only for in-repo paths.
- ✅ **No reserved-name collisions:** Concepts never named `index.md` or `log.md`.

## Reference

- Full OKF agent reference: [references/okf.md](references/okf.md)
- Upstream OKF v0.2 source and citation: see the provenance in [references/okf.md](references/okf.md)
- Bundle index: `.agents/kb/index.md`

## Bundled references

- [references/okf.md](references/okf.md): the OKF v0.2 rules every concept file must satisfy. Read it before writing or revising any KB entry.

Each file above is a copy of the knowledge base concept with the same filename in `.agents/kb/`, bundled so this skill works on its own. The knowledge base file is the source of truth: when it changes, copy it here again.
