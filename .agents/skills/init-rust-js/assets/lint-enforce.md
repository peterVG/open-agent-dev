---
description: Ensure all code is strictly linted and formatted before pushing or testing.
---

# Linting and Formatting Enforcement

**Purpose:** This file instructs the AI agent on exactly how to lint and format the codebase to satisfy the Test-Driven Development (TDD) linting mandate in `AGENTS.md`.

## Active Tools

Based on the accepted Architecture Decision Records in `resources/architecture/ADRs/` for coding style:

- **rustfmt** (`cargo fmt`) for Rust formatting.
- **Clippy** (`cargo clippy -D warnings`) for Rust static analysis.
- **ESLint** for JavaScript static analysis.
- **Prettier** for JavaScript (and CSS) formatting.

## Execution Requirements

Before running any tests, committing code, or completing an execution task, you MUST execute the following CLI commands inside the correct workspace.

### 1. Format the frontend
```bash
cd apps/frontend/
npx prettier --write .
```

### 2. Lint the frontend (and auto-fix)
```bash
cd apps/frontend/
npx eslint . --fix
```

### 3. Format and lint each Rust crate
```bash
cd apps/core/
cargo fmt
cargo clippy --all-targets --locked -- -D warnings
```
Repeat for `apps/backend/` and `apps/desktop/src-tauri/`.

## Agent Resolution Mandate

If `eslint` or `cargo clippy` return a non-zero exit code, the agent **MUST NOT** proceed to testing or committing.

The agent MUST:

1. Review the CLI output.
2. Fix the violations.
3. Rerun the same commands until they exit 0.

Only when rustfmt, Clippy, Prettier, and ESLint all exit cleanly is the codebase valid for testing or PR submission.
