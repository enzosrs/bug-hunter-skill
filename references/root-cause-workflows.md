# Engineering Workflow & Mandatory Bug Report Standard

## 13-Step Bug Hunting Execution Workflow
1. **Repository Reconnaissance:** Map directory structure, frameworks, entrypoints, configs, and test suites.
2. **Architecture Mapping:** Trace client -> edge/CDN -> middleware -> API/controllers -> DB/queues/webhooks.
3. **Dependency Analysis:** Inspect lockfiles (`trivy`, `osv-scanner`, `npm audit`), version mismatches, and deprecated APIs.
4. **Source Code Inspection:** Read target modules, callers, types, and shared helpers completely before forming conclusions.
5. **Static Analysis:** Run `tsc`, `eslint`, `semgrep`, `gitleaks`, `ruff`/`phpstan` and manually verify every alert to eliminate false positives.
6. **Runtime Analysis:** Inspect DevTools network/console/storage, server logs, traces, and memory/perf profiles.
7. **Bug Hypothesis Development:** State concrete failure conditions (`Trigger -> State -> Sink`).
8. **Safe Reproduction:** Write a minimal reproducible test or staging request using synthetic test accounts/data (never destructive on production).
9. **Root Cause Identification & Sibling Sweep:** Identify the underlying flaw and grep the entire repo for every sibling instance.
10. **Patch Implementation:** Apply the minimal, clean fix preserving existing behavior and contracts.
11. **Regression Testing:** Add unit/integration/E2E tests verifying the bug fails before and passes after the fix.
12. **Performance & Blast-Radius Verification:** Confirm no latency/memory regressions, typecheck/build pass, and `git diff` touches only intended scope.
13. **Final Report (Scope-Matched):** Use Concise Mode for targeted single-bug fixes, or the full 17-field template below for comprehensive repository/system audits, explicitly separating `Confirmed`, `Potential`, `Informational`, and `False Positive`, and `Fixed`, `Partially Fixed`, and `Unresolved`.

---

## Output Modes

### A. Concise Bug-Fix Mode (Targeted Fixes)
1. **Root Cause:** Exact file, line range, and failure mechanism (`Trigger -> State -> Sink`).
2. **Implemented Fix:** Minimal diff preserving contracts and sibling invariants.
3. **Regression Evidence:** Exact test command and observed before/after result.
4. **Blast-Radius Check:** Callers/siblings checked and verified unaffected.

### B. Full 17-Field Audit Report Template (Formal / Multi-Bug Audits)

Repeat this exact block for every discovered bug in comprehensive audits:

- **Bug ID:** `BUG-XXX`
- **Bug Title:** Concise descriptive title
- **Severity:** Critical / High / Medium / Low
- **Category:** Functional / Concurrency / State / Data Integrity / Security / Payment / Performance
- **Affected File:** Exact file path + line range
- **Affected Function:** Function, component, or handler name
- **Affected Endpoint:** Route / API / GraphQL op / UI path (or `N/A`)
- **Technical Explanation:** Exact mechanics of the flaw in code
- **Reproduction Steps:** Minimal deterministic steps (local/staging synthetic data)
- **Actual Test Result:** Exact observed output/error/response before fix (redacted)
- **Root Cause:** Underlying architectural or implementation cause
- **Business Impact:** Concrete impact on users, data integrity, revenue, or uptime
- **Recommended Fix:** Exact remediation strategy
- **Implemented Changes:** Summary of files/lines modified (or `Pending Approval`)
- **Regression Test:** Test file path and test case name
- **Before/After Result:** Observed test output before vs. after final edit
- **Final Status:** `[Confirmed | Potential | Informational | False Positive]` — `[Fixed | Partially Fixed | Unresolved]`
