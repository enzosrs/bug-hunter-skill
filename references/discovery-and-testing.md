# Bug Discovery, Testing & Performance Techniques

## 1. Advanced Bug Discovery Techniques
- **Static & Data-Flow Analysis:** AST/SAST rules (`Semgrep`, `CodeQL`, `ESLint`, `tsc`, `Ruff`, `Bandit`, `PHPStan`/`Psalm`), taint tracing from untrusted inputs (`req.body`, `searchParams`, `location.hash`, `postMessage`) to sensitive sinks (SQL, shell, `innerHTML`, `redirect`, `fetch`), and cross-file call-graph tracing.
- **Dynamic & Differential Testing:** Compare outputs across environments, API versions, or client vs. server calculations (e.g., UI discount vs. server billing math).
- **Property-Based & Fuzz Testing:** Feed randomized/edge inputs (empty, Unicode surrogates, negative/huge ints, `NaN`, malformed UTF-8, deep nested JSON) into parsers and state transitions in local/staging tests.
- **Boundary Value & Equivalence Partitioning:** Test `0`, `1`, `max - 1`, `max`, `max + 1`, empty collections, and midnight UTC/IST rollovers.
- **State Transition & Negative Testing:** Exercise invalid transitions (`PAID -> PENDING`, `CANCELLED -> VERIFIED`), unauthenticated calls, wrong-user IDs, and duplicate webhook/idempotency replays.
- **Concurrency & Fault Injection:** Fire parallel requests in staging tests (`Promise.all`) against quota/payment/claim routes; simulate upstream timeouts, `502` HTML responses, and DB rollbacks.
- **Mutation Testing & Coverage Gaps:** Verify tests actually fail when logic operators (`>`, `===`, auth guards) are inverted.

## 2. Repository, Git & Supply-Chain Analysis
- **`git log` / `git bisect` / `git diff`:** Pinpoint which commit introduced a regression and inspect sibling changes in the same PR.
- **Lockfile & Dependency Hygiene:** Check `package-lock.json` / `poetry.lock` / `composer.lock` with `trivy`, `osv-scanner`, `npm audit`, and `snyk`; inspect deprecated APIs, config drift, and leaked secrets (`gitleaks`).

## 3. Browser, Testing & Performance Stack
- **Browser & E2E Inspection:** `chrome-devtools-mcp`, `rea` (`capture_browser_scenario`, `inspect_web_page`, `export_web_scripts`), `Playwright`, `Cypress`, `Selenium` for DOM, console errors, source maps, cookies, storage, network waterfalls, CSP violations, mobile viewports, and accessibility.
- **Unit & API Suites:** `Vitest`, `Jest`, `Supertest`, `Pytest`, `PHPUnit`, `React Testing Library`, `Pact` (contract testing), `Postman`/`Newman`.
- **Performance & Memory Profiling:** `Lighthouse`, `WebPageTest`, `k6`, `Artillery`, `autocannon`, `JMeter`, Node.js `--inspect` / heap snapshots, `Clinic.js`, `0x`, `MemLab`, `Pyroscope`, `OpenTelemetry`, `Sentry`, `Grafana`/`Prometheus`.
