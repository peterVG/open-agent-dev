The best practice for a Rust/JavaScript product is a monorepo of **independent apps** under `apps/`. Domain logic lives in a shared Rust crate. Two hosts consume it: an Axum HTTP server (web) and a Tauri 2 process (desktop). One JavaScript/TypeScript UI talks HTTP in the browser and typed IPC inside the desktop webview. The repository root stays language-agnostic: no `Cargo.toml` or `package.json` at the root.

```text
project-root/
├── docker-compose.yml       # Web host (optional), databases, observability
├── .env
├── apps/
│   ├── README.md
│   ├── core/                # Shared Rust domain crate
│   ├── backend/             # Axum web host
│   ├── frontend/            # JavaScript/TypeScript UI
│   └── desktop/             # Tauri 2 native host (src-tauri/)
└── README.md
```

When writing or configuring code for this stack, you must adhere to the following principles:

**Complete separation of hosts:** The browser never calls Tauri `invoke`. The desktop webview does not need the Axum process for privileged local work. Shared behaviour belongs in `apps/core`.

**`apps/core`:** Domain types, validation, and use-cases. No HTTP server, no Tauri, no frontend imports.

**The web host (`apps/backend`):** Axum adapters, auth at the HTTP boundary, SQLx, `/metrics`, stdout tracing. Dockerfile lives here.

**The desktop host (`apps/desktop/src-tauri`):** Typed commands, capabilities, native windows/menus. System webviews; no Electron/Node runtime in the installed app.

**The JavaScript UI (`apps/frontend`):** `src/api/` for HTTP, `src/native/` for IPC, `components/` for views. Tests live under this app’s `tests/`.

**Docker:** Root `docker-compose.yml` runs backing services, observability, and optionally the web containers. Tauri is not a Compose service.

**Isolated testing:** All caches and Allure output MUST stay under each app’s `tests/` directory (`.agents/rules/artifact-isolation.md`). Cargo `target/` is gitignored per crate, never at the repo root as a shared dump.

**Testing taxonomy:** `unit/`, `integration/`, `ui/`, BDD `features/`, `e2e/`, `performance/`, `allure-results/`.

**Centralized logging:** Unbuffered stdout only. Promtail → Loki, Prometheus, Grafana via Compose (Redpanda buffering between Promtail and Loki is optional, ADR-backed, and enabled via the `buffering` Compose profile).
