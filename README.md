# Bug Hunter Next-Gen — Root-Cause Debugging & Regression Verification Skill

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-2563EB?style=for-the-badge&logo=github&logoColor=white)](#table-of-contents)
[![Coverage](https://img.shields.io/badge/Bug_Classes-Functional_%7C_Races_%7C_DB_%7C_Next.js-EA580C?style=for-the-badge)](#what-this-skill-covers)
[![Tooling](https://img.shields.io/badge/Toolchain-Semgrep_%7C_REA_%7C_DevTools_%7C_Playwright-0F172A?style=for-the-badge)](#complete-setup-guide-rea--sast--devtools-mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge)](LICENSE)
[![Telegram Community](https://img.shields.io/badge/Telegram-devcommunityx-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/devcommunityx)

> **Evidence-Driven Root-Cause Debugging & Full-Stack Bug Hunting Skill for AI Coding Agents.**  
> Trains Claude Code, Antigravity, Cursor, and Codex to hunt hidden functional, concurrency, React/Next.js, database, payment, and memory-leak bugs—trace `Trigger -> State -> Sink`, sweep every sibling file, apply minimal permanent fixes, and prove them with before/after regression tests.

---

## 1-Click Install (`npx`)

> **Instant skill install** via `npx`, or run the **1-Click Full Setup** right below to also auto-install **REA + Semgrep + Trivy + Gitleaks + OSV-Scanner + Chrome DevTools MCP**.

```bash
# 1-Click Skill Install (Global — All Detected AI Agents)
npx -y skills add enzosrs/bug-hunter-skill -g -y

# Or install into the current project workspace only
npx -y skills add enzosrs/bug-hunter-skill -y
```

**1-Click Full Windows Setup (Skill + REA + Bug-Hunting Scanners + MCPs):**
```powershell
git clone --depth 1 https://github.com/enzosrs/bug-hunter-skill.git "$env:TEMP\bug-hunter-skill"; powershell -ExecutionPolicy Bypass -File "$env:TEMP\bug-hunter-skill\scripts\setup.ps1"
```

---

## Table of Contents

- [1-Click Install (`npx`)](#1-click-install-npx)
- [Why Use Bug Hunter Next-Gen?](#why-use-bug-hunter-next-gen)
- [How It Works (13-Step Root-Cause Pipeline)](#how-it-works-13-step-root-cause-pipeline)
- [What Can This Skill Do?](#what-can-this-skill-do)
- [Supported AI Agents](#supported-ai-agents)
- [What This Skill Covers](#what-this-skill-covers)
- [Quick Start & Installation (`add-skill`)](#quick-start-and-installation-add-skill)
- [Complete Setup Guide (REA + SAST + DevTools MCP)](#complete-setup-guide-rea--sast--devtools-mcp)
- [Usage Guide & Prompt Cookbook](#usage-guide-and-prompt-cookbook)
- [Frequently Asked Questions (FAQ)](#frequently-asked-questions-faq)
- [Repository Structure](#repository-structure)
- [Contributing, Community & License](#contributing-community-and-license)

---

## Why Use Bug Hunter Next-Gen?

Standard AI debugging guesses symptoms, wraps crashing blocks in silent `try/catch`, misses identical copies in sibling routes, and never writes tests to prove the bug is truly dead.

| Debugging Stage | Default AI Debugging | With `bug-hunter-nextgen` |
| :--- | :--- | :--- |
| **Investigation** | Skims 1 snippet and guesses | **Reads Full Call Chain, Types & Dependency Tree First** |
| **Root Cause** | Adds `if (!x) return` band-aids | **Traces `Trigger -> State -> Sink` + Sweeps All Siblings** |
| **Hard Bug Classes** | Misses TOCTOU races & stale closures | **Tests Concurrency Races, SSE Leaks, Next.js SSR/CSR Drift** |
| **Runtime Proof** | "Should be fixed now" | **Fail-Before / Pass-After Regression Test + Playwright** |
| **Bundle / Live Issues** | Blind to minified runtime behavior | **Chrome DevTools MCP + REA Bundle & Scenario Inspection** |
| **Reporting** | Noisy or inconsistent | **Concise Quick-Fix Mode OR Full 17-Field Audit Report** |

---

## How It Works (13-Step Root-Cause Pipeline)

```text
1. Preflight Tools & Recon (Semgrep, Trivy, Gitleaks, tsc, eslint, DevTools, REA)
      │
      ▼
2. Trace Architecture & Build Hypothesis (Trigger -> State -> Sink)
      │
      ▼
3. Reproduce Safely in Local / Staging Test (Capture Exact Failing Evidence)
      │
      ▼
4. Isolate Root Cause & Grep Entire Codebase for Identical Sibling Bugs
      │
      ▼
5. Patch Cleanly -> Re-Run Regression + Performance + Blast-Radius Checks
```

### How It Activates & Operates Inside Your Agent
1. **Preflight & Recon:** Runs tool preflight (`Semgrep`, `Trivy`, `Gitleaks`, `tsc`, `eslint`, `DevTools`, `REA`) and maps architecture + callers before diagnosing.
2. **`Trigger -> State -> Sink` Tracing:** Instead of guessing or hiding errors with silent `try/catch`, builds a deterministic reproduction test and greps the whole repo for identical sibling bugs.
3. **Scope-Matched Output:** Everyday bugs use **Concise Quick-Fix Mode** (`Root Cause -> Patch -> Test Evidence -> Blast Radius`); full audits produce structured **17-field bug reports**.

---

## What Can This Skill Do?

| Bug Hunting Task | Concrete Capabilities & Fixes |
| :--- | :--- |
| **React 19 & Next.js 15+ Debugging** | Fixes SSR/CSR hydration mismatches, middleware vs. `?_rsc=` auth gaps, unawaited async `params`/`cookies()`, Server Action double-submits, stale auth storage, and `useEffect` loops. |
| **Streaming, SSE & Memory Leak Hunting** | Catches uncleaned `AbortController` / `ReadableStream` readers (AI token leaks), dangling timers, WebSocket leaks, and unguarded `JSON.parse`/`BigInt` crashes. |
| **Database & Concurrency (TOCTOU) Races** | Reproduces parallel race conditions in claims/orders/quotas, adds atomic `UPDATE ... WHERE` / DB `UNIQUE` constraints, fixes timezone/UTC drift and float money math. |
| **Payment & Webhook Reliability** | Eliminates duplicate crediting, unverified redirect query params, retry deadlocks, and unstable `OFFSET` pagination bugs. |
| **Compiled Bundle & Live Browser Repro** | Uses `chrome-devtools-mcp`, Playwright, and `rea` (`analyze_javascript_application`, `capture_browser_scenario`) to catch runtime & minified production issues. |
| **Automated Before/After Proof** | Delivers deterministic regression tests that fail before the patch and pass after the final edit, plus full Windows/Linux path safety checks. |

---

## Supported AI Agents

- **Antigravity IDE / CLI (`~/.agents/skills`)**
- **Claude Code (`~/.claude/skills`)**
- **OpenAI Codex (`~/.codex/skills`)**
- **Cursor IDE (`~/.cursor/skills`)**
- **Windsurf / OpenCode / GitHub Copilot CLI**

---

## What This Skill Covers

- **React 19 & Next.js 15+ App Router Bugs:** SSR/CSR hydration drift, middleware vs. `?_rsc=` bypasses, unawaited async `params`/`searchParams`/`cookies()`, Server Action double-submits, stale `localStorage` session drift, SSE/AI stream `AbortController` reader leaks, infinite `useEffect` loops.
- **API, Async & Backend Bugs:** Schema/enum alias drift, gated polling leaks, empty `catch {}` blocks, missing upstream HTTP timeouts, connection pool exhaustion, ReDoS, sync I/O blocking.
- **Database, Concurrency & Precision Bugs:** TOCTOU double-credit races, missing `UNIQUE` constraints, lock-order deadlocks, UTC vs. local timezone drift, floating-point money math vs. integer minor units, unstable `OFFSET` pagination.
- **Cross-Platform & Build Traps:** Windows vs. Linux path separators and case-sensitive import bugs that only crash in CI/Docker.

---

## Quick Start & Installation (`add-skill`)

### Option 1: Install via Skills CLI (Recommended)

```bash
# Install into your active workspace
npx skills add enzosrs/bug-hunter-skill

# Or install globally across all projects and agents
npx skills add enzosrs/bug-hunter-skill --global
```

### Option 2: Manual Git Clone

| Agent / Environment | Installation Path |
| :--- | :--- |
| **Antigravity / Universal (`.agents`)** | `~/.agents/skills/bug-hunter-nextgen` (`%USERPROFILE%\.agents\skills\bug-hunter-nextgen`) |
| **Claude Code** | `~/.claude/skills/bug-hunter-nextgen` |
| **Cursor** | `~/.cursor/skills/bug-hunter-nextgen` |
| **OpenAI Codex** | `~/.codex/skills/bug-hunter-nextgen` |

```bash
git clone https://github.com/enzosrs/bug-hunter-skill.git ~/.agents/skills/bug-hunter-nextgen
```

---

## Complete Setup Guide (REA + SAST + DevTools MCP)

Works immediately on source code, and gains full **bundled JS debugging, live browser DOM/network tracing, SAST taint analysis, and CVE hunting** with setup below.

### Automated One-Command Windows Setup (`setup.ps1`)

Clone the repo and run `setup.ps1` to install the skill into `~/.agents/skills` (and detected agents), install **Trivy, Gitleaks, OSV-Scanner, uv, and Semgrep**, set up **REA + Semgrep + Chrome DevTools MCPs** (with automatic `mcp_config.json` backup), and verify everything:

```powershell
git clone https://github.com/enzosrs/bug-hunter-skill.git
cd bug-hunter-skill
powershell -ExecutionPolicy Bypass -File .\scripts\setup.ps1
```
*(Optional flags: `-DryRun`, `-SkipRea`, `-SkipTools`, `-AllClients`.)*

---

### Manual Step-by-Step Setup

### Step 1: Set Up REA (`rea-agents`) for Bundle & Runtime Bug Hunting

`bug-hunter-nextgen` uses **REA** (`rea-agents`) when debugging shipped JS bundles, Electron apps, live browser state mismatches, or version regressions. *(Configure `rea-agents` locally—no separate REA repository publish is needed.)*

1. **Install Node.js `v22+` / `v24+`**.
2. **Install `rea-agents` globally (adds permanent `rea` CLI & avoids temp cache drift):**
   ```bash
   npm install -g rea-agents@latest
   ```
3. **Preview & run REA setup:**
   ```bash
   # Preview setup plan safely first
   rea setup --dry-run --json

   # Apply setup for your client (antigravity, claude-code, codex, cursor)
   rea setup --yes
   ```
4. **Verify REA MCP health:**
   ```bash
   rea doctor --client antigravity --json
   ```
5. **Zero-MCP CLI Fallback (if running without MCP):**
   ```bash
   npx -y rea-agents@7.0.0 analyze-javascript-application /absolute/path/to/app --json
   ```

### Step 2: Install Static Analysis & Dependency Scanners

**Windows (`winget` + `uv`):**
```powershell
winget install -e --id AquaSecurity.Trivy
winget install -e --id Gitleaks.Gitleaks
winget install -e --id Google.OSVScanner
winget install -e --id astral-sh.uv

uv tool install semgrep
```

**macOS / Linux:**
```bash
brew install semgrep trivy gitleaks osv-scanner
```

### Step 3: Register MCP Servers (`semgrep`, `chrome-devtools-mcp`, `rea`)

Add to `%USERPROFILE%\.gemini\config\mcp_config.json` (Antigravity) or your IDE's `.mcp.json`:

```json
{
  "mcpServers": {
    "semgrep": {
      "command": "semgrep",
      "args": ["mcp", "-t", "stdio"]
    },
    "chrome-devtools-mcp": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"]
    },
    "rea": {
      "command": "npx",
      "args": ["-y", "rea-agents@latest", "mcp"]
    }
  }
}
```

### Step 4: Run Preflight Verification

Run the bundled PowerShell check script:
```powershell
.\scripts\verify-tools.ps1
```

---

## Usage Guide & Prompt Cookbook

```text
1. Hunt Race Conditions & Payment Bugs (Concurrency Repro):
"Use bug-hunter-nextgen to audit our wallet claim & webhook endpoints for TOCTOU races, write a parallel test reproducing double-crediting, fix atomically in Postgres, and re-verify."

2. Debug Next.js Hydration / Stale Auth / Stream Leaks:
"Trace why our Next.js App Router dashboard flashes stale user state after logout and leaks AI SSE streams on route changes. Sweep all sibling components and fix cleanly."

3. Full Repository Bug Discovery + 17-Field Report:
"Run preflight checks (Semgrep, tsc, Trivy, Gitleaks), hunt top critical/high runtime & logic bugs across src/, write regression tests, fix them, and produce the full 17-field report."
```

---

## Frequently Asked Questions (FAQ)

#### Q1: Will every tiny bug fix output a huge 17-field table?
**No.** Targeted bug fixes automatically use **Concise Quick-Fix Mode** (`Root Cause -> Patch -> Before/After Evidence -> Blast Radius`). The full 17-field audit template is used only for formal repo/audit reports.

#### Q2: How is this different from `precision-ai-engineer`?
- **`bug-hunter-nextgen`** focuses on **proactive discovery, fuzzing, concurrency/race reproduction, SAST/CVE hunting, and formal audit logs**.
- **`precision-ai-engineer`** focuses on **daily feature building, User-First UI/UX craft, read-before-edit safety, and clean edits**. They pair seamlessly together!

#### Q3: Is REA mandatory for basic TypeScript/React bug fixes?
**No.** Source-code bugs use normal repo tools (`rg`, `tsc`, `semgrep`, `vitest`, `playwright`). REA activates only for shipped bundles, captures, Electron apps, or compiled binaries.

---

## Repository Structure

```text
bug-hunter-nextgen/
├── SKILL.md                                     # Core rules, preflight gate & output mode selector
├── README.md                                    # Install, REA + MCP setup & cookbook
├── LICENSE                                      # MIT License
├── .gitignore
├── scripts/
│   ├── setup.ps1                                # Automated skill + scanners + REA + MCP installer
│   └── verify-tools.ps1                         # Cross-tool CLI + REA health preflight script
└── references/
    ├── bug-taxonomy.md                          # Next.js/React, API, DB, concurrency, payment & AI stream taxonomy
    ├── discovery-and-testing.md                 # SAST, fuzzing, differential, race & browser discovery
    ├── root-cause-workflows.md                  # 13-step bug workflow, concise mode & 17-field audit format
    └── tooling-and-mcp-setup.md                 # MCP preflight, Semgrep/Trivy/Gitleaks/OSV/REA setup guide
```

---

## Contributing, Community & License

- **Contribute:** PRs adding new framework bug patterns, concurrency test harnesses, or custom Semgrep rules are welcome!
- **Developer Community:** Join fellow builders & AI engineers on Telegram: [t.me/devcommunityx](https://t.me/devcommunityx)
- **Author:** [enzosrs](https://github.com/enzosrs)
- **License:** [MIT License](LICENSE) — free for personal and commercial use.

### Star the Repository
If **Bug Hunter Next-Gen** helped you squash a nasty production race condition or memory leak, please **Star this repository** on GitHub!
