# Testing frameworks

## 1. Rust (`apps/core`, `apps/backend`, `apps/desktop/src-tauri`)
- **`cargo test`** (and optionally **cargo-nextest**) for unit tests under each crate’s `tests/unit/` and `#[cfg(test)]` modules. Configure `[[test]]` targets so Cargo does not assume a flat `tests/*.rs` only. Desktop Cargo tests live in `apps/desktop/src-tauri/tests/` (the crate root), not `apps/desktop/tests/`.
- **Integration:** Axum tests via `oneshot` / `TestClient` against `apps/backend/tests/integration/`, with Compose (or testcontainers) for real Postgres when the code talks to a database. Tauri command tests cover DTO casing, validation, and error shapes; they do **not** prove capability enforcement by themselves.
- **BDD:** [`cucumber`](https://crates.io/crates/cucumber) (Rust) executing Gherkin under `tests/features/`. Do not add a second Gherkin runner for the same flow.
- **Performance:** **Criterion** benches under `tests/performance/` (explicit `[[bench]]` paths). HTTP load MAY use **k6** against the Axum service; do not require Locust.
- **ACL tests (desktop):** Real Tauri integration tests for allowed main-window invocation **and** denial from an ungranted view. Negative permission/scope tests are mandatory whenever a plugin or custom command is added.
- **Native E2E (desktop):** WebdriverIO **embedded** driver (`@wdio/tauri-service`, `driverProvider: 'embedded'`) under `apps/desktop/tests/e2e/`, covering Windows, Linux, and macOS. Do not claim the standalone `tauri-driver` supports macOS WKWebView. Keep WebDriver behind a test-only Cargo feature.
- Output JUnit XML (nextest `--junit` or equivalent) into that crate’s `tests/allure-results/`. Purge the folder before each run.

## 2. JavaScript (`apps/frontend`)
- **Vitest** or **Jest** for `tests/unit`.
- **Testing Library** (jsdom) for `tests/ui`. Mock Tauri with `@tauri-apps/api/mocks` (`mockIPC`, window mocks, `clearMocks` between tests). Mocks do **not** prove native permissions or packaging.
- **Playwright** for `tests/e2e` against the **built** frontend (`npm run build` + preview or the Axum static mount), not only the Vite dev server, to satisfy the UI Test Mandate (no hydration/SSR errors).
- **Cucumber.js** MAY drive Playwright for UI Gherkin, or Rust cucumber may call the same URLs. Prefer **one** Gherkin runner per flow.
- Browser Playwright is not proof of Windows/Linux/macOS webview behaviour.

## 3. Global test reporting: Allure
- Rust: JUnit XML → `apps/<crate>/tests/allure-results`.
- Playwright: `allure-playwright`, same folder per app (`apps/frontend/tests/allure-results`).
- Purge `tests/allure-results` before each run (`pretest` hook or a cargo alias).
- Serve with Allure CLI from that folder. Never write Allure to the repo root.

## 4. Linting and static analysis
- **`cargo fmt`** and **`cargo clippy --all-targets --locked -- -D warnings`** inside each Rust crate.
- **`cargo deny`** and/or **`cargo audit`** in CI (documented in the lint ADR).
- **ESLint** and **Prettier** inside `apps/frontend`.

## Best practices
- Lint and format **inside** `apps/core`, `apps/backend`, `apps/desktop/src-tauri`, and `apps/frontend` before tests (`.agents/rules/command-verification.md`).
- TDD: tests first (`.agents/rules/tdd-enforce.md`). Walkthrough files go under `apps/<app>/resources/tasks/`.
- `npx playwright install` is required once per developer machine; document it in the root README.
- `cargo build` alone does not run the frontend or Tauri bundler. Document `npx tauri build` separately. A successful macOS run does not establish Windows/Linux support.
