---
description: Ensure all code is comprehensively documented using rustdoc and JSDoc.
---

# Inline Documentation Enforcement

**Purpose:** This rule dictates how an AI agent MUST document the codebase to satisfy the Inline Documentation Mandate in `AGENTS.md`.

## Active Enforcement

Before declaring any coding task "complete" or writing tests, the agent MUST verify that the following components include verbose inline documentation that clearly explains their function and intended usage:

1.  **ALL** Modules / crates
2.  **ALL** Public types (structs, enums, traits)
3.  **ALL** Public functions / methods
4.  **ALL** Complex or non-obvious code blocks

### Rust (`apps/core`, `apps/backend`, `apps/desktop/src-tauri`)
The agent MUST use rustdoc (`///` on items, `//!` on modules) on all public modules, types, and functions. These comments MUST be parseable by `cargo doc`.

### Javascript/TypeScript (`apps/frontend`)
The agent MUST use standard `JSDoc` syntax (`/** ... */`) for all frontend logic, HTTP clients, Tauri invoke wrappers, hooks, and utilities.

*Failure to document code according to these standards violates the core AGENTS.md manifesto.*
