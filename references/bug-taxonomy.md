# Full-Stack Bug Taxonomy (Next-Gen)

## 1. Web Application & Frontend Bugs (Next.js App Router / React)
- **Hydration & SSR/CSR Drift:** Reading `window`, `Date.now()`, `Math.random()`, or `localStorage` during initial SSR/CSR render without `useEffect` or consistent state hydration.
- **Next.js Middleware & Routing Bugs:** Auth redirects only in client SPA navigation while direct URL navigation or `?_rsc=` requests still render data; missing matcher exclusions.
- **Stale State & Cache Drift:** `localStorage`/`sessionStorage` hydrated on boot (`wingo_auth_user`) and never cleared when `/api/auth/session` returns `{ authenticated: false }`; stale quota cache blocking upgraded users.
- **Async Races & Infinite Renders:** Missing `AbortController` / sequence tokens on rapid filter/route changes; unstable `useEffect` dependencies causing render loops; `useEffect` auto-firing mutations (`POST /create-order`) on mount without idempotency.
- **React 19 / Next.js 15+ Server/Client Boundary Traps:** Unawaited async `params`/`searchParams`/`cookies()`/`headers()` in App Router; passing non-serializable classes/functions across RSC boundaries; Server Actions missing auth re-validation or firing duplicate mutations on slow networks.
- **Streaming / SSE & AI Stream Leaks:** ReadableStream/SSE readers not cancelled via `reader.cancel()` / `AbortController` on route change or component unmount, leaking connections and burning backend tokens.
- **Memory & Lifecycle Leaks:** Uncleaned `setInterval`/`setTimeout`, `addEventListener`, WebSockets, observers, or animation instances (`lottie`/`tgs`) on unmount; unbounded history arrays.
- **Cross-Platform Path & Case Sensitivity Bugs:** Windows vs. Linux path separators (`\` vs `/`), hardcoded drive paths, or case-insensitive local imports breaking in Linux CI/production containers.
- **Unchecked Parsers:** `BigInt()`, `JSON.parse()`, `new URL()`, `atob()`, `decodeURIComponent()` called outside `try/catch` crashing the React tree.

## 2. Advanced API & Backend Bugs (Node.js / Express / Next.js / FastAPI / PHP)
- **Method, Schema & Contract Drift:** Enum/alias mismatch (`extension-3num` vs `extension`, `vip-elite` vs `vipelite`); missing validation allowing mass assignment or `NaN`/`Infinity`/negative quantities.
- **Entitlement & Polling Leaks:** `GET` polling endpoints returning gated/paid payloads without checking per-user ownership or active entitlement.
- **Auth & Authorization Bugs:** Missing ownership checks (IDOR/BOLA), missing role checks (BFLA), trusting client-supplied `uid`/`email`/`role` instead of verified token claims, JWT `alg` confusion or unrotated refresh tokens.
- **Missing Error Handling & Timeouts:** Empty `catch {}` blocks hiding failures; polling intervals without terminal failure handling (`FAILED`/`EXPIRED`); missing upstream HTTP timeouts causing connection pool exhaustion and hung workers.
- **Runtime & Resource Exhaustion:** Unbounded event loops, sync I/O blocking Node.js, unclosed DB connections/streams, CPU spikes from ReDoS or large JSON payloads.

## 3. Database & Data Integrity Bugs
- **Concurrency, Race Conditions (TOCTOU) & Deadlocks:** Read-then-write quota/balance checks without atomic `UPDATE ... WHERE remaining > 0` or `SELECT ... FOR UPDATE`; inconsistent lock ordering causing deadlocks.
- **Missing Constraints & Duplicates:** Missing `UNIQUE` indexes on `(uid, mode, period_id)` or `(uid, date)` allowing duplicate records/claims under concurrent requests.
- **Timezone, NULL & Precision Traps:** UTC vs local timezone (`Asia/Kolkata`) boundary drift; SQL `NULL != value` surprises; floating-point math on money instead of integer minor units (paise/cents).
- **Migration & Pagination Bugs:** Non-transactional schema migrations; unstable `OFFSET` pagination skipping/duplicating rows during concurrent inserts (use keyset/cursor pagination).

## 4. Payment & Transaction Bugs
- **Status & Webhook Verification Errors:** Trusting redirect query params (`?status=success`) without verifying signed webhook + server-to-server gateway status, amount, and currency.
- **Duplicate Crediting / Double-Spend:** Polling `/payment/status` or replaying webhooks without an atomic `credited = false -> true` guard.
- **Refund / Payout / Settlement Math:** Partial refund rounding errors, missing merchant isolation, missing immutable double-entry ledger entries.

## 5. Security Bug Classes
- SQLi, NoSQLi, XSS (Stored/Reflected/DOM), CSRF, SSRF, Path Traversal, LFI/RFI, SSTI, XXE, Insecure Deserialization, Prototype Pollution, Open Redirect, CORS/CSP misconfiguration, Cache Poisoning/Deception, Secret leakage, Vulnerable dependencies.
