# ParikshaHub

Platform for the Saptagiri State Recruitment Board written examination lifecycle (application, fees, centre allocation, admit cards, scan ingestion, scoring, answer-key objections, result publication, and notifications).

## 1. Quick Start (One-Command Setup)
```bash
# TODO: Add final one-command setup (e.g., docker compose up --build)
cp .env.example .env
docker compose up --build
```

## 2. Running Tests, Scenario Runner & Load Test
- **Automated Test Suite:** `TODO`
- **Scenario Runner (seeded end-to-end):** `TODO`
- **Load Test:** `TODO`

## 3. Scaling Workers
```bash
# TODO: Document how to scale individual workers, e.g.:
# docker compose up --scale <worker>=3
```

## 4. Demo Logins & Links
- **Live URL:** `TODO`
- **Walkthrough Video (<= 3 min):** `TODO`
- **Demo Accounts:**
  - Candidate: `TODO`
  - Board / Controller Admin: `TODO`
  - Scanning Hub / Reviewer: `TODO`
  - Recruiting Department: `TODO`

## 5. Documentation Index
- [Solution Document](docs/solution.md) — Derived requirements, conflicts resolved, architecture diagram, service/worker boundaries, ADRs, scenario table, limitations, and AI verification.
- [OpenAPI Specification](docs/openapi.yaml) — Public and department API contract.
- [Events & Queues Catalogue](docs/events.md) — Event schemas, versions, producers/consumers, retry/DLQ rules, and department signature verification.
- [Operations Document](docs/operations.md) — Deployed architecture, admit card & result day capacity math, bottlenecks, monitoring, and rough monthly cost.
