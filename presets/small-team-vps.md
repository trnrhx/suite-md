---
spec_version: "0.1"
suite_version: "2026-12"
name: "Small-Team VPS Suite"
tenancy: "small-team"
design: "./DESIGN.md"             # Optional; remove to use vendored suite-tokens.css
omitted:
  - "AI / BYOK Adapter"
---

# `SUITE.md` — Small-Team VPS Preset

> **Agent Rule:** Read this file before building or editing any app in this suite.
> Apps serve 2–15 trusted staff on a public VPS behind an access proxy or session auth. Match each app's pinned `suite_version` on routine edits.

---

## 1. Surface Profiles

* **`web-app`:** Staff web tools (`https://<app-id>.<team-domain>`). Applies Topology, Visual CSS, 3-Lane Auth, Actor Attribution, `/healthz`, Backups, Discovery, API/MCP.
* **`service`:** Headless workers, webhook receivers, or MCP services. Applies Lane B Auth, `/healthz`, Backups, Discovery, API/MCP.

---

## 2. Topology & Data Ownership

* **App IDs:** `kebab-case` (e.g., `client-crm`).
* **Addressing:** `https://<app-id>.<team-domain>`.
* **Data Ownership:** Isolated Postgres schema/DB or SQLite volume per app (`SHOULD`). Shared-store apps MUST declare one **Schema Owner**, one **Backup Owner**, and safe concurrency.

---

## 3. Visual & UX Contract

* **Vendored-First CSS:** Bundle `@suite-tokens.css` locally; default to OS `prefers-color-scheme`.
* **UX & Mobile Floor:** Support `Cmd/Ctrl+K`, `/`, `Esc`, destructive confirmations, and `>= 44×44px` touch targets. Keep operator chrome (export, backup status, `suite_version`) inside Admin/Settings.
* **Suite Switcher:** Render a 9-dot switcher from `SUITE_APPS` JSON so staff move between CRM, Time Tracker, and Wiki seamlessly.

---

## 4. Auth, Actors & Guest Links (3 Lanes)

* **Lane A (Staff Browser):** `proxy-header` (trust `Cf-Access-Authenticated-User-Email` or `Remote-User` **only** from trusted proxy CIDRs) or `app-session` (passkey/magic-link/password with `HttpOnly`, `Secure`, `SameSite=Lax` cookies).
* **Lane B (Service & Agent Auth):** `/api/*`, `/mcp`, `/api/export` MUST return `401`/`403` JSON (never HTML login redirects) and accept scoped `Authorization: Bearer <token>` or proxy service tokens.
* **Lane C (Client / Guest Links):** External links (e.g., `/share/<high-entropy-token>` for invoices or bookings) MUST be read-only or narrowly scoped, support expiry, omit all suite navigation/operator chrome, and stay isolated from `/api/*`, `/mcp`, and discovery.
* **Actor Attribution:** Record `created_by` and `updated_by` on mutable records using Lane A/B user identity.

---

## 5. Health, Backups, Discovery & API/MCP

* **Health:** Unauthenticated `GET /healthz` returns `200 {"status":"ok"}` or `503 {"status":"error"}`—never leak versions, DB details, or stack traces.
* **Backups & Anti-Lock-In:** Declare `remote-export` (Lane-B `GET /api/export`) or `local-snapshot` (`pg_dump` / `sqlite3 .backup`) with tested restore.
* **Discovery:** Expose `GET /.well-known/suite-app.json` behind auth; handle `404` gracefully for OSS tools.
* **API & MCP:** RFC 9457 (`application/problem+json`) errors; UTC ISO-8601 (`Z`) timestamps; integer cents for currency; opt-in MCP at `/mcp` (`<app_slug>_<verb>_<noun>`) calling validated service logic with destructive-action confirmations.

---

## 6. Hard Invariants

1. Never trust proxy auth headers from untrusted source IPs.
2. Never return HTML login redirects on Lane B (`/api/*`, `/mcp`, `/api/export`).
3. Isolate Lane C (`/share/<token>`) completely from suite navigation, `/api/*`, `/mcp`, and discovery.
4. Keep `GET /healthz` unauthenticated and minimal; keep `/.well-known/suite-app.json` behind auth.
5. Record `created_by`/`updated_by`, store money in integer cents, and test backup restores.
