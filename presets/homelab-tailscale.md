---
spec_version: "0.1"
suite_version: "2026-12"
name: "Homelab Tailscale Suite"
tenancy: "solo-remote"
design: "./DESIGN.md"             # Optional; remove to use vendored suite-tokens.css
omitted:
  - "Actor Attribution"
  - "AI / BYOK Adapter"
---

# `SUITE.md` — Homelab Tailscale Preset

> **Agent Rule:** Read this file before building or editing any app in this suite.
> This suite mixes custom apps and third-party OSS apps behind Tailscale. Match each app's pinned `suite_version` on routine edits.

---

## 1. Surface Profiles

* **`web-app`:** Dockerized self-hosted apps (`https://<app-id>.<tailnet>.ts.net`). Applies Topology, Visual CSS, Proxy-Header Auth, `/healthz`, Safe Backups, Discovery, and optional MCP.
* **`static-web`:** Static PWAs / calculators. Applies Visual CSS, Static Discovery, and in-UI JSON Export/Import.
* **`service`:** Headless workers or MCP bridges. Applies Lane B Auth, `/healthz`, Backups, Discovery.

---

## 2. Topology & Data Ownership

* **App IDs:** `kebab-case` (e.g., `home-inventory`).
* **Addressing:** `https://<app-id>.<tailnet>.ts.net` (or reverse-proxy subpath/subdomain).
* **Data Ownership:** Isolated SQLite/Postgres volume per app by default (`SHOULD`). Shared-store apps MUST declare one **Schema Owner**, one **Backup Owner**, and SQLite `WAL` + `busy_timeout >= 5000ms`.

---

## 3. Visual & UX Contract

* **Vendored-First CSS:** Bundle `@suite-tokens.css` inside every `web-app` and `static-web` container so mobile PWAs work offline (e.g., grocery lists in a store).
* **Theme & Mobile Floor:** Default to OS `prefers-color-scheme`; enforce `>= 44×44px` touch targets and responsive single-column mobile layouts.
* **Quiet Operator Chrome:** Tuck export buttons, backup status, and `suite_version` into Settings—keep daily UI clean for household members.
* **Suite Switcher *(Optional)*:** Render a 9-dot switcher from `SUITE_APPS` JSON, including both custom apps and OSS apps (`"external": true`). Never fetch discovery manifests from browser JS.

---

## 4. Auth & Access Boundary

* **Lane A (Browser):** `proxy-header` trusting `Tailscale-User-Login` only from loopback or the local Tailscale/Caddy proxy CIDR.
* **Lane B (MCP & Backup Runners):** `/api/*`, `/mcp`, `/api/export` MUST return `401`/`403` JSON (never HTML redirects) and accept a scoped `Authorization: Bearer <token>` or tailnet-only bind.
* **Lane C (Guest Links, Optional):** `/share/<high-entropy-token>` stripped of suite nav and isolated from `/api/*` and `/mcp`.

---

## 5. Health, Backups & Discovery

* **Health:** Unauthenticated `GET /healthz` returns `200 {"status":"ok"}` or `503 {"status":"error"}` with zero version/DB details.
* **Backups:** Declare `local-snapshot` (`sqlite3 .backup` / `pg_dump` via `suite-backup` hook) or `provider-native` (Litestream). Every stateful app also exposes `GET /api/export`.
* **Discovery:** Expose `GET /.well-known/suite-app.json` behind Lane A/B auth for server-side launchers and backup runners. Launchers MUST treat `404` gracefully for third-party OSS apps.

---

## 6. API & MCP *(Opt-In)*

* **Errors:** RFC 9457 (`application/problem+json`); UTC ISO-8601 (`Z`) timestamps; integer cents for currency.
* **MCP:** Explicit per-app opt-in; `<app_slug>_<verb>_<noun>` tool names calling the validated service layer; Streamable HTTP at `/mcp` (Lane B).

---

## 7. Hard Invariants

1. Vendor `suite-tokens.css` locally so offline PWAs never break.
2. Trust `Tailscale-User-Login` only from loopback or trusted proxy CIDRs.
3. Never return HTML redirects on `/api/*`, `/mcp`, or `/api/export`.
4. Keep `GET /healthz` minimal; keep `/.well-known/suite-app.json` behind auth and handle `404` for OSS apps.
5. Never blind-copy live SQLite files; use `sqlite3 .backup`, Litestream, or `GET /api/export`.
