# Tooling & MCP Setup Guide (Preflight Reference)

When activating `bug-hunter-nextgen`, verify which MCP servers and CLI scanners are available **before** deep auditing. Never install tools or modify client config silently—show missing paths/actions and obtain approval first.

## 1. Required & Recommended MCP Servers
| MCP Server | Purpose in Bug Hunting | Config / Setup Notes |
| :--- | :--- | :--- |
| **`rea`** (`rea-agents`) | JS bundle static/semantic graph, browser scenario capture, script export, binary/archive/crash inspection | Check `rea doctor --client <id> --json`; install/update via `npx rea-agents@latest setup --dry-run --json` -> `--yes`. |
| **`chrome-devtools-mcp`** | Live DOM, network waterfall, console errors, cookies/storage, CSS, Lighthouse | `npx -y chrome-devtools-mcp@latest` in `mcp_config.json`. |
| **`semgrep`** (`semgrep mcp`) | Multi-language SAST (`semgrep_scan`, `semgrep_scan_with_custom_rule`, `semgrep_findings`) across JS/TS/Python/Go/PHP/Java | Installed via `uv tool install semgrep`; registered as `semgrep.exe` with `["mcp", "-t", "stdio"]`. |
| **Cloudflare CLI (`cf` / `wrangler`)** | Inspect Cloudflare Workers, DNS, Zero Trust/Access, D1/KV/R2, local dev/logs | Use installed `cf` / `wrangler` CLIs and Cloudflare plugin skills. |
| **Marketplace Optional (`sonarqube`, `orca-security`)** | Deep code quality/bug rules (SonarQube) or cloud posture/CVEs (Orca) | Suggest via Marketplace plugin card if missing; never auto-install plugins. |

## 2. Local CLI Scanners & Test Runners
- **Secrets & Supply Chain:** `gitleaks`, `trivy`, `osv-scanner`, `npm audit`, `snyk`
- **Static & Type Checks:** `tsc --noEmit`, `eslint`, `ruff`, `bandit`, `phpstan` / `psalm`
- **Testing & Load:** `vitest`, `jest`, `supertest`, `playwright`, `pytest`, `k6` / `autocannon`

## 3. Windows / Cross-Platform Preflight Check Command
Run this read-only check to inventory local tools (including `~/.local/bin` or `%LOCALAPPDATA%\uv`) before starting:
```powershell
@("node","npm","git","trivy","gitleaks","osv-scanner","uv","uvx","semgrep","python","eslint","tsc") |
  ForEach-Object { $c = Get-Command $_ -ErrorAction SilentlyContinue; "$_`: $(if($c){$c.Source}else{'NOT_FOUND'})" }
```
If `trivy`, `gitleaks`, `osv-scanner`, or `uv` is missing on Windows, propose installing them via `winget`:
`AquaSecurity.Trivy`, `Gitleaks.Gitleaks`, `Google.OSVScanner`, `astral-sh.uv` (`uv tool install semgrep`), and register `semgrep` (`semgrep.exe mcp -t stdio`) in `mcp_config.json` (with backup) after user approval.
