---
name: init-python-js
description: Initializes a new Python and JavaScript monorepo with separate backend and frontend apps under apps/, Docker Compose, testing frameworks, Allure reporting, and linting and documentation rules. Use when asked to initialize, scaffold or bootstrap a Python/JavaScript project (for example a Python API with a JavaScript frontend), or when the PRD selects the Python/JS stack.
license: MIT
allowed-tools: code_interpreter
metadata:
  title: "Python/JavaScript Project Initialization"
  copyright: "Pieter Van Garderen (2026)"
---

# Python/Javascript Project Initialization

This skill guides the AI agent to initialize a new Python/Javascript project with the optimal directory structure, separating the frontend and backend, orchestrated by Docker.

## Step 1: Scaffold the Root Directory Structure

When scaffolding a new project, you MUST create the following directory structure at the root, while keeping all the files and folders that are currently also in the root directory.

The directory tree is in [references/directory-structure.md](references/directory-structure.md). Read it and create exactly that structure.

Use appropriate commands (e.g. `npm create vite@latest` or `npx create-next-app` for frontend; `pip install` or direct directory creation for backend) to generate these structures STRICTLY within the `apps/` subdirectory (under `apps/frontend/` and `apps/backend/`). **DO NOT generate workspace manifests or applications inside the repository root.**

## Step 2 Populate the apps/README.md file to explain directory structure

Create and populate a `README.md` file at the root of the `apps/` directory (i.e., `apps/README.md`) to explain the recursive directory structure. You can use the following text as a template, adjusting for the specific stack used:

The text is in [assets/apps-readme.md](assets/apps-readme.md). Read that file and use its content.

## Step 3: Configure Testing Frameworks

The main test execution environments are driven by `pytest` for the backend, and various JavaScript runners (like Vitest, Cypress, or Playwright) for the frontend.

## Tools and Frameworks

### 1. Backend Testing Frameworks
- **pytest & pytest-vcr**: Extensively used for writing unit and backend integration tests inside `apps/backend/tests/`. Uses `.pytest_cache`.
- **behave**: Used for writing tests in domain-specific language (Gherkin syntax). Definitions reside under `apps/backend/tests/features`.
- **locust**: Used to simulate user loads and measure system limitations under stress. Resides under `apps/backend/tests/performance`.

### 2. Frontend Testing Frameworks
- **vitest / jest**: Core testing framework for asserting standalone functions in `apps/frontend/tests/unit`.
- **testing-library / storybook**: Designed specifically for rendering and assessing component behavior in `apps/frontend/tests/ui`.
- **playwright / cypress**: End-to-end framework and UI performance auditing tool utilized in `apps/frontend/tests/e2e` and `apps/frontend/tests/performance`.
- **cucumber.js**: BDD framework executing Gherkin feature files for frontend UI flows in `apps/frontend/tests/features`.

### 3. Global Test Reporting: `allure`
- **Purpose**: Generates interactive and highly detailed test execution reports globally.
- **Integration**: Plugs cleanly into both Python and JavaScript ecosystems (`allure-pytest`, `allure-behave`, `allure-playwright`, `allure-cypress`).
- **Configuration**: Results from both environments MUST explicitly output ONLY to their localized folders (`apps/backend/tests/allure-results` and `apps/frontend/tests/allure-results`) strictly avoiding the global root. Furthermore, backend testing suites (e.g. `pytest.ini`) MUST explicitly configure the `--clean-alluredir` flag, and frontend environments MUST run a custom `pretest` execution hook (e.g. `rm -rf tests/allure-results`) to automatically purge historical JSON payloads before initiating new test cycles.

### 4. Code Formatting and Linting (Python Backend): `ruff`
- **Purpose**: Ensures code quality and standard style before testing.
- **Configuration**: Defined in `pyproject.toml` (located inside `apps/backend/`) targeting modern Python features.

### 5. Code Formatting and Linting (Javascript Frontend): `eslint` & `prettier`
- **Purpose**: Enforces code quality and formatting consistency for the Javascript/TypeScript codebase.
- **Configuration**: Defined in the frontend `package.json` and config files within `apps/frontend/`.

## Best Practices
- Run code formatting and linting via `ruff` (backend) AND `eslint`/`prettier` (frontend) explicitly **within their respective application workspaces (`cd apps/frontend/`, etc.)** prior to running tests.
- Execute unit and integration tests via `pytest` by running the command locally within `apps/backend/` sequentially after activating the python virtual environment (`source .venv/bin/activate`).
- After a test run, compile `allure` results using the Allure CLI against the isolated `apps/backend/tests/allure-results` folder.

## Step 4: Configure Documentation Generation

Clear documentation is critical for maintaining the separation of concerns in a monorepo. Configure the following documentation frameworks:

1. **Backend (Python):** Use `pdoc` to automatically extract docstrings (which MUST follow Google or NumPy style) and generate API documentation. Add `pdoc` to your backend `requirements.txt`.
2. **Frontend (Javascript):** Use `JSDoc` for inline comments and function signatures. You MUST explicitly run `npm install --save-dev jsdoc` inside `apps/frontend/`, create a base `jsdoc.json` configuration file isolating parsing to the `src/` directory, and strictly wire a `"docs": "jsdoc -c jsdoc.json"` command into the frontend `package.json` scripts block!

## Step 5: Generate Inline Documentation Rule

Create a @.agents/rules/docs-enforce.md file that contains the following verbatim content:

The text is in [assets/docs-enforce.md](assets/docs-enforce.md). Read that file and use its content.

## Step 6: Generate linting rule

Create a @.agents/rules/lint-enforce.md file that contains the following verbatim content:  

The text is in [assets/lint-enforce.md](assets/lint-enforce.md). Read that file and use its content.

## Step 7: Generate Architecture Decision Records (ADRs)

Use the @.agents/rules/adr-formatting.md rule to write ADRs to the @resources/architecture/ADRs/ directory. Be sure to include separate ADRs specifically for the choice of:
1) test runners and reporting frameworks.
2) Inline code docs generators.
3) Coding style standards and linting tooling.
4) The centralized observability stack (Loki, Redpanda, Promtail, Prometheus, Grafana).

## Step 8: Configure Global `.gitignore`

The root directory already contains a `.gitignore` file. You MUST strictly append the following lines to it to ensure proper exclusion of test artifacts, dependency caches, and selective tracking for test directories across the monorepo:

The content is in [assets/gitignore-additions.txt](assets/gitignore-additions.txt). Read that file and use its content.

## Step 9: Update Documentation

1. **Insert** platform-agnostic Python/Node installation instructions into the top of the `README.md` file (e.g., referencing official guides or version managers like `asdf`, `mise`, `pyenv`, `nvm`, etc.) to ensure a zero-friction setup for new developers. **CRITICAL: You MUST NOT delete or overwrite any existing content in the `README.md` file when adding this section.**
2. **Update** the `## Run tests` section (or append one if it doesn't exist) in the `README.md` in the project's root directory with instructions on how to execute each respective test suites, including which directories to run them from, where to find their raw results and how to get an overview of all test results in a tool like Allure. You MUST also explicitly instruct the user to run `npx playwright install` within their frontend setup routines so they download the necessary end-to-end testing browsers. **CRITICAL: You MUST NOT delete or overwrite any existing unrelated content in the `README.md` file when updating this section.**
3. **Update** the `## View logs` section (located under `# Setup Development Environment`) in the root `README.md` with explicit instructions on how to install/spin up the centralized logging tools (Loki, Redpanda, Promtail, Prometheus, Grafana) via `docker-compose`, and how to access the Grafana UI locally.
