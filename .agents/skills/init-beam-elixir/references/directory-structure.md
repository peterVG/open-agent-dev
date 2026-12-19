# Directory structure

```text
project-root/
├── .github/
│   └── workflows/    # CI pipelines (test, QA, release builds)
├── docker-compose.yml
├── .env
├── resources/
│   ├── product-vision.md
│   └── prd.md        # Global Product Requirements Document
├── apps/
│   └── my_app/
│       ├── config/
│       ├── include/
│       ├── lib/
│       ├── priv/
│       ├── test/
│       │   ├── unit/
│       │   ├── integration/
│       │   ├── ui/
│       │   ├── features/
│       │   ├── performance/
│       │   └── allure-results/
│       ├── resources/
│       │   └── srs.md    # Local Software Requirements Specification linked to PRD
│       ├── mix.exs
│       └── mix.lock
└── README.md
```
