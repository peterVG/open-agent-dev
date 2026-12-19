---
name: init-rust-js
description: Initializes a Rust and JavaScript monorepo with an Axum web application and a Tauri 2 desktop host, apps/ isolation, Cargo, Playwright, Allure and the observability compose stack. Use when asked to initialize, scaffold or bootstrap a Rust project, an Axum web app or a Tauri 2 desktop app, or when the PRD selects the Rust/JS stack.
license: MIT
allowed-tools: code_interpreter
metadata:
  title: "Rust/JavaScript Project Initialization"
  copyright: "Pieter Van Garderen (2026)"
---

# Rust / JavaScript Project Initialization

This skill guides the AI agent to initialize a **Rust + JavaScript** monorepo. It is the Rust equivalent of the Python/JS and BEAM/Elixir init skills. The same JavaScript UI is hosted two ways: an **Axum web application** and a **Tauri 2 desktop application**.

**When to use:** The user asks to initialize a Rust project, scaffold Axum and/or Tauri 2, or run this skill. **Do not** run `init-python-js` or `init-beam-elixir` for this stack.

**Hard constraints (already accepted unless a later ADR supersedes them):**
- Language manifests (`Cargo.toml`, `package.json`, `rust-toolchain.toml`) MUST live **inside each app**, never at the repository root.
- Stay on **stable Tauri major 2**. Do not adopt Tauri 3 prereleases or unfiltered “Latest” badges. Recheck crates.io/npm and [references/tauri-2.md](references/tauri-2.md) before pinning.
- Domain logic lives in Rust. The JavaScript UI talks HTTP (web) or typed Tauri IPC (desktop). Do not put privileged filesystem, process, or secret operations in the frontend.
- Plugin logging is unbuffered **stdout** (`tracing`). MUST NOT open log files on disk (`.agents/rules/logging-enforce.md`).
- Docker Compose at the repo root orchestrates backing services and the **web** host. The Tauri desktop host runs **natively** on the developer OS (system webviews). Do not containerize `apps/desktop`.

Keep every file and folder already in the repository root. Do not delete product-vision, PRD, ADRs, or `.agents/`.

**Progressive disclosure:** Before writing Tauri commands, capabilities, plugins, packaging, or updater code, load [references/tauri-2.md](references/tauri-2.md) (Agent contract, Release snapshot, and Security model first). Do not invent permission identifiers, Cargo features, configuration fields, or JS import paths.

---

## Step 1: Scaffold the Root Directory Structure

Follow the Rust/Javascript section in `.agents/rules/workspace-boundaries.md`. Treat this project as a **polyglot monorepo** whose deployable apps live inside `apps/`. Rust crates use `src/` (Cargo), not Python’s `app/` folder. The Tauri crate root is `apps/desktop/src-tauri/`.

The directory tree is in [references/directory-structure.md](references/directory-structure.md). Read it and create exactly that structure.

Use Cargo and the frontend scaffolder **inside** `apps/` (`cargo new` in `apps/core`, `apps/backend`; Vite/React/Svelte/etc. in `apps/frontend`). **DO NOT** generate workspace manifests or applications inside the repository root. **DO NOT** generate `apps/frontend` + `apps/backend` as FastAPI/SPA Python, or Phoenix OTP apps.

**Tauri scaffolder:** `npm create tauri-app` writes `package.json` next to `src-tauri/`. If you use it, run it in a scratch directory and **relocate** the frontend into `apps/frontend/` and the Rust host into `apps/desktop/src-tauri/` so no `package.json` / `Cargo.toml` lands at the repository root. Prefer composing Tauri by hand on top of the Vite app in `apps/frontend/`.

**Ports:** When adding Compose services or Vite/Axum/Tauri `devUrl` ports, scan existing published ports and increment by +1 so they never clash (`.agents/rules/port-conflicts.md`). Keep the Vite/Tauri dev port **fixed** (`strictPort` or equivalent) and fail on conflicts. Document chosen ports in `docker-compose.yml`, `tauri.conf.json`, and the root README.

**Shared domain:** `apps/core` MUST contain domain types and use-cases with **no** Axum, reqwest server, or `tauri` dependency. `apps/backend` and `apps/desktop/src-tauri` depend on it via `path = "../core"` / `path = "../../core"`. Do not duplicate domain logic in Tauri commands or Axum handlers.

**No root Cargo workspace:** Independent crates inside `apps/` satisfy “No Language Tooling at Root”. Do not add a root `Cargo.toml`.

---

## Step 2: Enforce Documentation Traceability & Sync

Every Rust/JavaScript project MUST follow a Monorepo Requirements Engineering methodology: one global PRD at `resources/prd.md`, and one SRS per app at `apps/<app>/resources/srs.md` that traces every requirement back to the PRD. The agent MUST enforce the following rules when creating or updating requirements:

1. **Global source of truth:** `resources/prd.md` and `resources/product-vision.md`.
2. **Localized specs:** Each app MUST have `resources/srs.md` bounded to that app (`core`, `backend`, `frontend`, `desktop`).
3. **Traceability metadata** at the top of each `srs.md`:
   ```yaml
   ---
   title: "Backend Software Requirements Specification"
   parent: "../../../resources/prd.md"
   ---
   ```
4. **Line-by-line traceability:** Every SRS requirement MUST link to its parent in `resources/prd.md` with a relative markdown link (e.g. `[PRD F-001](../../../resources/prd.md#f-001-example)`).
5. **Sync:** Follow `.agents/rules/sync-logic.md`. Backend/desktop SRS changes that share domain behaviour MUST update `apps/core` SRS and the root PRD.

---

## Step 3: Enforce Technical Stack

You MUST configure the following. Do not add FastAPI, Phoenix, Actix, Rocket, Dioxus, or Leptos unless a later ADR explicitly replaces this stack.

**Web runtime (production):**
- Stable Rust toolchain pinned in each crate’s `rust-toolchain.toml` (`channel = "stable"`, components `rustfmt` and `clippy`). Verify the current stable compiler against the actual dependency graph; do not copy an old MSRV from a plugin README.
- **Axum** on **Tokio**, with `tower-http` as needed (trace, CORS, compression). JSON via Serde.
- Domain-driven modules in `apps/core/src/modules/`. HTTP adapters in `apps/backend/src/routes/`. Health checks live in the web binary.
- Persistence via **SQLx** (or an ADR-justified alternative) against Compose-backed Postgres for the web host. Bind parameters; never interpolate SQL.
- `tracing` + `tracing-subscriber` JSON (or logfmt) **unbuffered to stdout**. MUST NOT use `tracing-appender` file guards or write `*.log` files (`.agents/rules/logging-enforce.md`).
- Prometheus metrics on a documented `/metrics` path for the web host.

**Desktop runtime (Tauri 2):**
- Stable Tauri **major 2** only. Known-good floor from the knowledge base snapshot (re-verify at init time; patches may move, the origin-confusion fix MUST remain):
  - Rust `tauri` **>= 2.11.1** (snapshot example: `2.11.5`)
  - `tauri-build` matching the installed `tauri` generation (snapshot example: `2.6.3`)
  - npm `@tauri-apps/api` minor-aligned with Rust `tauri` (snapshot example: `2.11.1`)
  - npm `@tauri-apps/cli` / Rust `tauri-cli` (snapshot example: `2.11.4`)
- Conventional `apps/desktop/src-tauri/` layout: `lib.rs` builder + `main.rs` desktop entry, `build.rs` with `tauri_build::AppManifest` listing **every** application command, `capabilities/`, `permissions/`.
- Frontend imports from `@tauri-apps/api/<module>` (e.g. `core`, `event`, `window`). **Forbidden v1 paths:** `@tauri-apps/api/tauri`, `appWindow`, `tauri.allowlist`, `build.devPath`, `build.distDir`, `tauri.windows`.
- `tauri.conf.json` uses the version-2 schema: windows under `app.windows`, `build.devUrl` + `build.frontendDist` (relative to the config file → `../../frontend/dist`). `app.withGlobalTauri` MUST be `false`.
- Capabilities, permissions, and scopes are the ACL. Custom commands are reachable from local windows unless restricted through `AppManifest` — omitting a command from a capability is **not** a complete ACL. See Step 4.
- Official plugins (`fs`, `shell`, `http`, `sql`, `store`, `updater`, …) are **opt-in**. Do not install the catalog. Each plugin needs crate + JS package (when applicable) + registration + config + capability/scope + tests for allowed **and** denied calls.

**JavaScript UI (shared):**
- Framework-flexible (Vite recommended; Tauri requires a static `frontendDist`). An SSR server is **not** embedded in Tauri; ship a static client build.
- `src/api/` talks to Axum over HTTP. `src/native/` wraps `invoke` for desktop. A thin host adapter selects HTTP vs IPC; do not sprinkle `invoke` through components.
- `@tauri-apps/cli` is a **frontend** devDependency so there is a single `package.json` / lockfile. Desktop does **not** get a second Node project.
- Do not expose arbitrary `VITE_` / `TAURI_` environment prefixes to browser code. No native paths or secrets in frontend build variables.

**Local development:**
- Root `docker-compose.yml`: Postgres (or chosen DB), observability stack (Promtail, Redpanda, Loki, Prometheus, Grafana), and **optionally** the Axum container + frontend static server.
- Web: developers MAY run `cargo run` in `apps/backend` and `npm run dev` in `apps/frontend` against Compose backing services.
- Desktop: `npx tauri dev` (from `apps/frontend`, with CLI `--config` / `--manifest-path` pointing at `apps/desktop/src-tauri`) using the OS webview (WebView2 / WKWebView / WebKitGTK 4.1). Document native prerequisites per OS without Homebrew-only steps (`.agents/rules/platform-agnostic.md`).
- Commit `Cargo.lock` for every crate and the frontend lockfile. Use frozen installs in CI (`npm ci`, `cargo --locked`).

---

## Step 4: Tauri Security, IPC, and Host Boundaries

Load [references/tauri-2.md](references/tauri-2.md) before implementing this step. Apply the knowledge-base **Agent contract** on every desktop change.

The trust boundary, the required init-time ACL steps, the IPC rules, desktop logging and the shipping-versus-test split are in [references/tauri-security.md](references/tauri-security.md). Read it and apply every rule in it.

---

## Step 5: Populate `apps/README.md`

Create or replace `apps/README.md` so it describes **this** stack (not FastAPI/Phoenix). Use the following text, adjusted only if app directory names change:

The text is in [assets/apps-readme.md](assets/apps-readme.md). Read that file and use its content.


---

## Step 6: Configure Testing Frameworks

Mirror the Python/JS taxonomy with Rust-native tools on the hosts and JS tools on the UI.

The Rust and JavaScript test tools, Allure reporting, linting and static analysis, and the testing best practices are in [references/testing-frameworks.md](references/testing-frameworks.md). Read it and configure every tool it lists.

---

## Step 7: Configure Documentation Generation

1. **Rust:** `///` and `//!` rustdoc on all public modules, types, and functions. Generate HTML with `cargo doc --no-deps` inside each crate. Public items MUST be rustdoc-parseable (no missing docs on public API; clippy `missing_docs` MAY be enabled per ADR).
2. **JavaScript:** JSDoc on all functions in `apps/frontend/src`. The frontend `package.json` MUST include `"docs": "jsdoc -c jsdoc.json"` with `jsdoc.json` limited to that app’s `src/`.

---

## Step 8: Generate Inline Documentation Rule

Create or **replace** `.agents/rules/docs-enforce.md` with this content (this stack is Rust + JS, not Python or Elixir):

The content is in [assets/docs-enforce.md](assets/docs-enforce.md). Read that file and use its content.

---

## Step 9: Generate Linting Rule

Create or **replace** `.agents/rules/lint-enforce.md` with this content. After you write the linting ADR, set the ADR filename in the “Based on” line to the real path (do not leave a Python Ruff ADR reference).

The content is in [assets/lint-enforce.md](assets/lint-enforce.md). Read that file and use its content.

---

## Step 10: Generate Architecture Decision Records

Use `.agents/rules/adr-formatting.md`. Write ADRs to `resources/architecture/ADRs/`. Be sure to include separate ADRs specifically for:

1. Test runners and reporting (cargo test/nextest, cucumber, Criterion, Playwright, WebdriverIO embedded driver, Allure).
2. Inline docs generators (`cargo doc`, JSDoc).
3. Coding style and linting (rustfmt, Clippy, ESLint, Prettier, cargo-deny/audit).
4. Web host: Axum + Tokio + SQLx (or the chosen store) and stdout `tracing`.
5. Desktop host: stable Tauri major 2, capability/permission model, shared `apps/frontend` static UI.
6. Shared `apps/core` crate versus duplicating domain in each host.
7. The centralized observability stack (Loki, Redpanda, Promtail, Prometheus, Grafana) and the split between containerized web logs and native desktop stdout.
8. Distribution: web container/binary versus Tauri installers (NSIS/MSI, dmg/app, AppImage/deb/rpm), signing, and whether the updater plugin is in scope.

Verify current crate/npm names and versions before writing ADRs (`.agents/rules/command-verification.md`, `.agents/rules/dependency-management.md`). Search `resources/architecture/ADRs/` before claiming an ADR does not exist (`.agents/rules/adr-verification.md`).

---

## Step 11: Configure Global `.gitignore`

The root `.gitignore` already exists. You MUST **append** (not overwrite) the following if not already present:

The content is in [assets/gitignore-additions.txt](assets/gitignore-additions.txt). Read that file and use its content.

---

## Step 12: Configure Observability (Compose)

If `config/loki/local-config.yaml`, `config/promtail/docker-config.yaml`, and `config/prometheus/prometheus.yml` already exist, **update** them to scrape the Axum container (and any other web services); do not blindly overwrite working files.

1. Loki: local filesystem, `auth_enabled: false`.
2. Promtail: Docker/container stdout → Loki. Desktop processes are **not** in Docker; document that local `cargo tauri` / `cargo run` stdout is attached in the developer terminal unless a sidecar is added later.
3. Prometheus: scrape itself, Loki, Redpanda, and the Axum `/metrics` endpoint.
4. Volume-mount these files read-only in `docker-compose.yml`.

Application code still MUST NOT write log files.

---

## Step 13: Update Documentation

1. **Insert** platform-agnostic Rust, Node, and Tauri native-prereq instructions at the top of the root `README.md` (official rustup, Node version managers such as `asdf` or `mise`, and Tauri’s OS prerequisite pages for MSVC/WebView2, Xcode CLT, WebKitGTK 4.1 — **no Homebrew-only steps**). **MUST NOT** delete existing README content.
2. **Update** `## Run tests` with commands run **inside** each app directory: `cargo fmt`, `cargo clippy`, `cargo test`, frontend lint/test/Playwright, Allure serve paths, `npx playwright install`, and (when desktop is in scope) the WebdriverIO/Tauri command. **MUST NOT** delete unrelated README content.
3. **Update** `## View logs` under Setup Development Environment: how to start Compose observability and open Grafana. State clearly that this scrapes **container** stdout (web). Desktop logs are process stdout.
4. **Update** `## Run the application`:
   - Web: Compose (if used), `cargo run` in `apps/backend`, `npm run dev` in `apps/frontend`, documented URL/port.
   - Desktop: native prerequisites, `npx tauri dev` from `apps/frontend` targeting `apps/desktop/src-tauri`, and that a packaged `npx tauri build` is required before claiming a release artifact.

Verify every documented command actually runs (`.agents/rules/command-verification.md`). Report exactly which OS/arch checks ran; never claim compilation, notarization, or platform testing that did not occur.

---

## Success criteria

- [ ] `apps/core`, `apps/backend`, `apps/frontend`, and `apps/desktop/src-tauri` exist; no root `Cargo.toml` / `package.json`.
- [ ] Domain logic is in `apps/core`; Axum and Tauri depend on it; the frontend does not reimplement privileged operations.
- [ ] `resources/srs.md` exists per app with PRD parent links.
- [ ] Test folders match the taxonomy; Allure output is under each app `tests/`.
- [ ] `docs-enforce.md` and `lint-enforce.md` describe rustdoc/rustfmt/Clippy/JS, not Ruff or Mix.
- [ ] ADRs exist for test, docs, lint, Axum, Tauri 2, `apps/core`, observability, and distribution, and they do not contradict earlier accepted ADRs.
- [ ] Tauri stays on stable major 2; `AppManifest`, capabilities, production CSP, and `frontendDist` are configured; no v1 allowlist/`devPath` APIs.
- [ ] Root README explains rustup/Node/Tauri prerequisites, web vs desktop run/test/log paths, without erasing About this project.
- [ ] Relative links only; no absolute developer machine paths.
- [ ] Compose does not containerize the Tauri host.

## Bundled references

- [references/tauri-2.md](references/tauri-2.md): the Tauri 2 agent contract, release snapshot and security model. Read it before any Tauri work.

Each file above is a copy of the knowledge base concept with the same filename in `.agents/kb/`, bundled so this skill works on its own. The knowledge base file is the source of truth: when it changes, copy it here again.
