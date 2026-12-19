---
description: Enforce portable documentation and always use relative links in markdown instead of absolute paths.
copyright: Pieter Van Garderen (2026)
license: MIT
---

# Portable Documentation and Linking

All documentation must remain universally portable, readable across any environment, and correctly navigable natively within GitHub.

1. **Strictly Relative Links:** Anytime you generate documenting artifacts, readmes, technical specs, or logs that cross-reference another file in this project, you MUST use standard Markdown relative linking (e.g., `[PRD](../prd.md)` or `[Task 1.1](./tasks/Task-1.1-Plan.md)`).
2. **Prohibited Absolute Paths:** You MUST NEVER write absolute file paths native to your current execution environment (e.g., `/Users/jdoe/...` or a `file:` URL) into the permanent project repository files. Absolute paths break immediately upon push to a remote repository or clone by another developer.
3. **Skill Files Stay Inside The Skill:** In files under `.agents/skills/<name>/`, a Markdown link MUST be a path relative to the skill root and MUST NOT leave the skill directory (no `../../kb/...`, `../../rules/...` or `../other-skill/SKILL.md`). Bundle a copy of any knowledge base concept the skill needs in its `references/` directory and link to the copy. Name a repository rule, another skill, or a project document by its repository path or skill name in code formatting (e.g., `` `.agents/rules/sync-logic.md` ``) instead of linking to it. The full rules are in [agent-skills-1.0.md](../kb/agent-skills-1.0.md).
4. **Verification:** Before saving any markdown file, verify that all file links are relative, and that no link in a skill file leaves its skill directory.
