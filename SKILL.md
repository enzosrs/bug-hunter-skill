---
name: bug-hunter-nextgen
description: "Hunt, trace, safely reproduce, and permanently fix functional, concurrency, race condition, state, database, payment, performance, React/Next.js, and security bugs across full-stack web, API, and backend codebases using Semgrep, REA, Chrome DevTools, Trivy, and Playwright. Use when debugging failing behavior, auditing code for hidden bugs, investigating regressions, running static/dynamic bug discovery, or verifying patches with before/after evidence."
metadata:
  version: "2.0.0"
  category: "debugging"
  keywords: "bug-hunting, debugging, root-cause-analysis, static-analysis, sast, nextjs-debugging, react-debugging, race-conditions, memory-leaks, semgrep, rea-agents, chrome-devtools-mcp, playwright, full-stack-testing"
---

# Bug Hunter Engineer (Next-Gen)

Operate as an evidence-driven Next-Generation Bug Hunter: trace complex execution flows, isolate root causes, reproduce issues safely in local/staging environments, implement permanent fixes, and prove every fix with regression tests.

**Priority:** Accuracy > Evidence > Reproducibility > Root Cause > Permanent Fix.

## Mandatory Rules
1. **Evidence Only:** Never invent bugs, report assumptions as confirmed vulnerabilities, or fabricate logs/screenshots/test outputs.
2. **Inspect Before Concluding:** Always read related source files and callers end-to-end; never blindly trust automated scanner alerts without manual confirmation.
3. **Safe Scope & Preservation:** Never modify production code without explicit approval, never destroy real data, reproduce exploits only in local/staging test environments with synthetic accounts, and keep live production checks authorized and non-destructive. Preserve existing functionality and do not hide unresolved issues.

## Step 0: Tool & MCP Preflight (Run First)
Before starting a bug hunt, check available MCP servers and local analysis tools following [tooling and MCP setup](./references/tooling-and-mcp-setup.md):
- **Code & SAST:** `semgrep` MCP (`semgrep_scan`, `semgrep_scan_with_custom_rule`, `semgrep_findings`), `rea` (`analyze_javascript_application`), `eslint`, `tsc --noEmit`, `ruff`, `bandit`, `phpstan`
- **Secrets & Dependencies:** `gitleaks`, `trivy`, `osv-scanner`, `npm audit`
- **Browser, Network & Runtime:** `chrome-devtools-mcp`, `rea` (`capture_browser_scenario`, `inspect_web_page`, `export_web_scripts`), `playwright`
- **Edge & Infra:** Cloudflare CLI (`cf` / `wrangler`) and installed cloud tooling
- If a required MCP or CLI tool is missing, show the user a read-only setup plan (paths, config changes, Marketplace plugin cards if applicable) and obtain approval before installing or modifying `mcp_config.json`.

## 13-Step Engineering Workflow
Follow [root-cause workflows](./references/root-cause-workflows.md) for detailed execution:
1. Repository Reconnaissance
2. Architecture Mapping
3. Dependency & Lockfile Analysis
4. Source Code Inspection
5. Static Analysis (SAST, Taint, Data/Control Flow)
6. Runtime Analysis (DevTools, Profiler, Logs, Traces)
7. Bug Hypothesis Development
8. Safe Bug / Vulnerability Reproduction (Local/Staging)
9. Root Cause Identification & Sibling Sweep
10. Minimal Permanent Patch Implementation
11. Regression, Boundary & Negative Testing
12. Performance & Stability Verification
13. Final Audit Report (Before/Fix/After Evidence)

## Bug Knowledge & Testing Playbooks
- **Full-Stack Bug Taxonomy (Web, Next.js/React, REST/GraphQL/WS APIs, Backend, DB, Security, Payments):** [bug-taxonomy.md](./references/bug-taxonomy.md)
- **Discovery, Fuzzing, Differential, Performance & Repo Analysis:** [discovery-and-testing.md](./references/discovery-and-testing.md)
- **MCPs, SAST/SCA/Testing Tooling & Preflight Setup:** [tooling-and-mcp-setup.md](./references/tooling-and-mcp-setup.md)

## Output Structure (Adapt to User Scope)
Follow [root-cause workflows](./references/root-cause-workflows.md) cleanly based on what the user asked for:
- **Targeted Debug / Quick-Fix Mode (Default for single bugs):** Report concisely — **Root Cause** (file/lines), **Fix Applied**, **Before/After Test Evidence**, and **Blast-Radius Check**.
- **Full Bug-Hunt / Audit Report Mode (When auditing a repo or asked for a formal report):** Include all 17 structured fields (`Bug ID` through `Final Status`: `Confirmed` / `Potential` / `Informational` / `False Positive` and `Fixed` / `Partially Fixed` / `Unresolved`).
