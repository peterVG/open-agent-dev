---
description: Ensure all code is cleanly formatted, passes typing, boundary, and security checks before testing or committing.
---

# Parallel QA Execution and Linting Enforcement

**Purpose:** This rule dictates the exact QA pipeline and CLI commands that an AI agent MUST execute to validate both the Elixir backend codebase (typing, style, boundary isolation, security) and Javascript frontend assets.

## Active Enforcement

Before executing any test suite, or before declaring a coding task "complete", the agent MUST successfully execute the QA checks in the following parallel execution strategy (or enforce them sequentially, ensuring all pass):

### 1. Enforce Backend Formatting (Elixir & HEEx)
```bash
mix format --check-formatted
```
*If this fails:* Auto-fix the issues with `mix format`.

### 2. Style and Security Checks (Credo & Sobelow)
* **Credo:** Checks code style and idiomatic design smells.
```bash
mix credo --strict
```
* **Sobelow:** Checks for web security vulnerabilities (XSS, insecure uploads, etc.).
```bash
mix sobelow
```
*If these fail:* Read the output, modify the offending code to align with style/security standards.

### 3. Type Safety Validation (Dialyzer)
* **Dialyzer:** Builds/checks the PLT (Persistent Lookup Table) to ensure type safety.
```bash
mix dialyzer
```
*If this fails:* Proactively fix type mismatches or incorrect `@spec` definitions.

### 4. Encapsulation Verification (Boundary)
* **Boundary:** Runs as a Mix compiler and reports cross-boundary calls as warnings.
```bash
mix compile --warnings-as-errors
```
*If this fails:* Expose the required function via a public API or correct the unauthorized cross-module call.

### 5. Format and Lint Frontend Assets
Navigate to the Phoenix assets directory (e.g., `apps/my_app/assets/`) and run the Javascript/CSS formatters and linters:
```bash
npx prettier --write .
npx eslint . --fix
```

## Agent Resolution Mandate and Strict Testing

If any QA analyzers, linters, or formatters return a non-zero exit code, the agent **MUST NOT** proceed to testing or committing.

The agent MUST:
1. Review the specific CLI output of the failing QA tools.
2. Formulate a plan to fix the code logic causing the violations.
3. Apply the fixes.
4. Rerun all failing checks until everything resolves cleanly.

**Testing Strictness:** The agent MUST run `mix test` ONLY IF all the above QA checks pass successfully.
