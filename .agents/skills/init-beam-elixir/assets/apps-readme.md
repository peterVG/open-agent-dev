The best practice for structuring a BEAM project—whether written in Erlang or Elixir—is strictly dictated by the OTP (Open Telecom Platform) framework. Because the BEAM ecosystem expects code to be bundled as self-contained OTP applications, following standard directory layouts ensures compatibility with community build tools, releases, and hot code swapping mechanisms.

While Elixir modernizes some of the naming conventions (like using lib/ instead of src/), the underlying architecture remains identical. This is the standard, best-practice directory layout for a modern BEAM/Elixir project:

```text
project-root/
├── docker-compose.yml       # Orchestrates the observability stack and databases
├── .env                     # Secure storage for environment variables (DB credentials, API keys)
├── apps/
│   └── my_app/
│       ├── config/       # Application configuration files (e.g., test.exs, dev.exs)
│       ├── include/      # Public header files (.hrl) required by other applications
│       ├── lib/          # Main Elixir source code (or src/ for Erlang .erl files)
│       ├── priv/         # Non-BEAM specific files (executables, static assets)
│       ├── resources/    # App-level SRS and implementation plan
│       ├── test/         # Consolidated testing infrastructure
│       │   ├── unit/        
│       │   ├── integration/ 
│       │   ├── ui/          
│       │   ├── features/    
│       │   ├── performance/ 
│       │   └── allure-results/
│       ├── mix.exs       # Elixir project configuration and dependencies list
│       └── mix.lock      # Locked versions of dependencies
└── README.md     # Explains this directory structure
```

When writing or configuring code for this stack, you must adhere to the following principles:

**`apps/my_app/`:** In this monorepo structure, backend and frontend Phoenix code is grouped as a standalone OTP application nestled inside `apps/`. It maintains its own `config/`, `lib/`, `deps/`, `test/`, and `mix.exs` completely independent of the global project root. There is no root `mix.exs`.
**`lib/`**: Contains all main source code logic and context boundaries.
**Infrastructure Orchestration**: A `docker-compose.yml` file sits in the global project root. BEAM apps natively run via their local Mix environments. This compose file is responsible for orchestrating the centralized logging stack and local databases without containerizing the Elixir application itself.
**Testing Taxonomy**: Every app shares a comprehensive testing architecture supporting `unit/`, `integration/`, `ui/`, BDD `features/`, `performance/`, and standardized `allure-results/` test reporting. Test databases and artifacts are scoped to the application, not system-wide.
**Isolated Testing & Linting**: All cache directories and reporting suites MUST run and output within their local workspace directory (e.g. `apps/my_app/test/`) instead of the shared repository root.
**Centralized Logging / Observability**: All applications must route logs as unbuffered event streams exclusively to `stdout`. The ecosystem relies on a centralized observability stack (Promtail, Loki, Redpanda, Prometheus, Grafana) orchestrated via `docker-compose` to capture and index these logs, strictly forbidding local file logging.
