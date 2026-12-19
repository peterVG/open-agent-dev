# Directory structure

```text
project-root/
├── docker-compose.yml
├── .env
├── config/
│   ├── loki/
│   ├── promtail/
│   └── prometheus/
├── .github/
│   └── workflows/                 # Native CI matrix: Linux, Windows, macOS
├── apps/
│   ├── README.md
│   ├── core/                      # Shared Rust domain crate (no HTTP, no Tauri)
│   │   ├── Cargo.toml
│   │   ├── Cargo.lock
│   │   ├── rust-toolchain.toml
│   │   ├── src/
│   │   │   ├── lib.rs
│   │   │   ├── core/
│   │   │   └── modules/
│   │   ├── tests/
│   │   │   ├── unit/
│   │   │   ├── integration/
│   │   │   ├── features/
│   │   │   ├── performance/
│   │   │   └── allure-results/
│   │   └── resources/
│   │       └── srs.md
│   ├── backend/                   # Axum web host
│   │   ├── Cargo.toml
│   │   ├── Cargo.lock
│   │   ├── rust-toolchain.toml
│   │   ├── Dockerfile
│   │   ├── src/
│   │   │   ├── lib.rs             # HTTP composition; depends on apps/core
│   │   │   ├── main.rs            # Web binary
│   │   │   ├── routes/
│   │   │   └── telemetry.rs
│   │   ├── tests/
│   │   │   ├── unit/
│   │   │   ├── integration/
│   │   │   ├── features/
│   │   │   ├── performance/
│   │   │   └── allure-results/
│   │   └── resources/
│   │       └── srs.md
│   ├── frontend/                  # JavaScript/TypeScript UI (web + desktop)
│   │   ├── package.json
│   │   ├── public/
│   │   ├── src/
│   │   │   ├── main.js
│   │   │   ├── components/
│   │   │   ├── api/               # HTTP client for the Axum host
│   │   │   └── native/            # Tauri invoke wrappers (desktop only)
│   │   ├── tests/
│   │   │   ├── unit/
│   │   │   ├── ui/
│   │   │   ├── e2e/
│   │   │   ├── features/
│   │   │   ├── performance/
│   │   │   └── allure-results/
│   │   └── Dockerfile
│   └── desktop/                   # Tauri 2 host (native)
│       ├── src-tauri/
│       │   ├── Cargo.toml
│       │   ├── Cargo.lock
│       │   ├── rust-toolchain.toml
│       │   ├── build.rs
│       │   ├── tauri.conf.json
│       │   ├── capabilities/
│       │   ├── permissions/
│       │   ├── icons/
│       │   ├── src/
│       │   │   ├── lib.rs
│       │   │   └── main.rs
│       │   └── tests/             # Cargo tests (crate root is src-tauri/)
│       │       ├── unit/
│       │       ├── integration/
│       │       ├── features/
│       │       ├── performance/
│       │       └── allure-results/
│       ├── tests/                 # WebdriverIO native e2e (Node, not Cargo)
│       │   └── e2e/
│       └── resources/
│           └── srs.md
└── README.md
```
