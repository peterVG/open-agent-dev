# Tauri security, IPC, and host boundaries

**Trust boundary:** Webview inputs, deep links, imported files, and subprocess output are untrusted. Authorization is enforced in Rust, not by hiding UI. Prefer domain operations (“export this document”) over arbitrary “read any path”.

**Init-time ACL (required):**
1. List every `#[tauri::command]` in `src-tauri/build.rs` `AppManifest::commands`.
2. Define application permissions under `src-tauri/permissions/` (no plugin prefix).
3. Grant them only to intended window labels in `src-tauri/capabilities/` (`linux`, `windows`, `macOS`).
4. Set `app.security.capabilities` to the explicit identifier list.
5. Configure a restrictive production CSP (`default-src 'self'`, IPC origins only as required). Use a **separate** `devCsp` for the Vite origin; do not weaken production CSP for HMR.
6. Do not “fix” failures by broadening permissions, disabling CSP/TLS/signature checks, granting remote IPC, enabling production `devtools`, or exposing arbitrary shell/SQL/filesystem proxies.

**IPC rules:**
- Request/response: small owned inputs, typed Serde DTOs (`camelCase` JS keys by default), explicit `Result<T, E>` errors.
- Long work: IDs, status, cancellation, bounded queues; blocking/CPU work on blocking workers — `async fn` is not non-blocking.
- Managed state: `Send + Sync + 'static`, exact `State<'_, T>` type, no mutex guard across `.await`.
- `std::fs`, a custom `reqwest` client, and `std::process::Command` do **not** inherit plugin scopes. Custom commands MUST validate paths/URLs/ids themselves.

**Logging on desktop:** If `tauri-plugin-log` is used, configure it to stdout (and optional tracing) only. MUST NOT add a file target.

**Shipping vs test:** Embedded WebDriver / `tauri-plugin-wdio-webdriver` / extra `devtools` belong behind a test-only Cargo feature. Shipping builds MUST NOT register them.
