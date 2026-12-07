---
name: software-quality-testing
description: Reference skill for Playwright E2E, Vitest, Jest, k6 load testing, Newman/Postman API tests, ESLint, OSV-Scanner vulnerability scanning, and Mermaid diagrams. Use when writing unit/integration/E2E/load tests, configuring linters, scanning dependencies for CVEs, or authoring technical diagrams.
---

# Software Quality, Testing & Documentation

Reference guide synthesizing patterns from:
- `microsoft/playwright`
- `vitest-dev/vitest`
- `jestjs/jest`
- `grafana/k6`
- `postmanlabs/newman`
- `eslint/eslint`
- `google/osv-scanner`
- `mermaid-js/mermaid`

## 1. E2E Testing (`microsoft/playwright`)
- **Resilient Locators**: Prefer user-facing locators (`getByRole`, `getByLabel`, `getByText`, `getByTestId`) over brittle CSS/XPath selectors.
- **Zero Flake**: Never use `waitForTimeout()`; rely on Playwright's web-first auto-retrying assertions (`await expect(locator).toBeVisible()`); isolate browser contexts per test and capture `trace: 'on-first-retry'`.

## 2. Unit & Integration Testing (`vitest-dev/vitest`, `jestjs/jest`)
- **Isolation**: Reset mocks (`vi.restoreAllMocks()` / `jest.restoreAllMocks()`) and fake timers in `afterEach`; avoid shared mutable state across test files.
- **Boundaries**: Mock external network/payment boundaries, not internal business logic; test real DB/query behavior against ephemeral containers where feasible.

## 3. Load & API Contract Testing (`grafana/k6`, `postmanlabs/newman`)
- **k6**: Define explicit `thresholds` (`http_req_duration: ['p(95)<300']`, `http_req_failed: ['rate<0.01']`), ramp `stages` (smoke -> load -> stress -> soak), and use `sleep()` for realistic think time.
- **Newman**: Run Postman collections headlessly in CI with environment files and `pm.test()` status/schema assertions; fail builds on any non-zero exit code.

## 4. Static Analysis & Supply Chain (`eslint/eslint`, `google/osv-scanner`)
- **ESLint**: Use flat config (`eslint.config.js`), type-aware TypeScript rules (`@typescript-eslint`), and security/accessibility plugins; run `--max-warnings=0` in CI.
- **OSV-Scanner**: Scan lockfiles (`package-lock.json`, `pnpm-lock.yaml`, `go.mod`, `requirements.txt`) and container SBOMs in CI to catch known CVEs before merge.

## 5. Documentation Diagrams (`mermaid-js/mermaid`)
- **Clarity**: Use `flowchart TD`/`LR` for architecture, `sequenceDiagram` for auth/API flows, `erDiagram` for schemas, and `stateDiagram-v2` for lifecycles.
- **Syntax**: Quote labels containing parentheses, brackets, or colons (`id["Service (v2)"]`) to prevent parse errors.
