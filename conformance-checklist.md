# `SUITE.md` Conformance Checklist

Use this checklist to audit an existing app repository (and optionally a running instance) against a suite's `SUITE.md`.

## Agent Audit Prompt

> Read the suite's `SUITE.md` (and `DESIGN.md` if referenced) alongside this repository. Identify the app's `surface` (`web-app`, `static-web`, `native-client`, `cli`, or `service`), check every applicable item below, and report a concise **Pass / Fail / N/A** table with file paths and line numbers for any failures. Do not modify files unless asked.

---

## 1. Identity & Pinning (All Surfaces)
- [ ] App ID is `kebab-case`.
- [ ] App pins `suite_version` (in `/.well-known/suite-app.json`, `AGENTS.md`, or `README.md`).
- [ ] Data store is isolated, OR shared-store `Schema Owner` + `Backup Owner` + safe concurrency (`WAL` + `busy_timeout >= 5000ms` / Postgres / atomic writes) are explicitly declared.

## 2. Visual & UX (`web-app`, `static-web`, `native-client`, `cli`)
- [ ] **`web-app` / `static-web`:** `suite-tokens.css` (or `DESIGN.md`-derived CSS) is vendored locally—app renders offline/cold-start without external CSS.
- [ ] **`web-app` / `static-web`:** Defaults to OS `prefers-color-scheme`; manual toggle (if present) uses `[data-theme]`.
- [ ] **`web-app` / `static-web`:** Interactive targets are `>= 44×44px` on mobile; primary navigation is free of operator chrome (export/backup/MCP/version tucked in Settings or palette).
- [ ] **`web-app` / `static-web`:** If a Suite Switcher is present, it reads static/`SUITE_APPS` config and does **not** perform browser cross-origin `fetch()` discovery.
- [ ] **`native-client`:** Semantic token roles match `SUITE.md` / `DESIGN.md` in light and dark modes.
- [ ] **`cli`:** Supports `--version`, `--json`, `--export`, respects `NO_COLOR`, and writes errors to `stderr` with non-zero exit codes.

## 3. Auth & Access Boundary (`web-app`, `service`)
- [ ] **Lane A:** Matches suite profile (`127.0.0.1` bind for `local-loopback`; trusted proxy CIDR check for `proxy-header`; `HttpOnly`/`Secure`/`SameSite=Lax` for `app-session`).
- [ ] **Lane B:** Unauthenticated requests to `/api/*`, `/mcp`, and `/api/export` return `401` or `403` JSON—**never** an HTML login redirect.
- [ ] **Lane C *(if `/share/*` exists)*:** High-entropy token, zero suite nav/operator chrome, isolated from `/api/*`, `/mcp`, and discovery.
- [ ] **`small-team`:** Mutable records store `created_by` and `updated_by`.

## 4. Ops, Health, Backups & Anti-Lock-In (Stateful Apps)
- [ ] **`web-app` / `service`:** `GET /healthz` is unauthenticated, fast, and returns minimal `200 {"status":"ok"}` or `503 {"status":"error"}` without leaking versions or stack traces.
- [ ] Backup mode (`local-snapshot`, `remote-export`, or `provider-native`) is implemented safely (never blind-copying live SQLite/Postgres files).
- [ ] Full user-data export works (`GET /api/export`, `cli --export`, or in-UI Export/Import JSON).

## 5. Opt-In Modules (Check Only If Enabled)
- [ ] **Discovery:** `GET /.well-known/suite-app.json` is behind auth (or static `public/` for `static-web`), includes `spec_version`, `suite_version`, `id`, `surface`, `lifecycle`, `backup_mode`, `data_store`, and `endpoints`.
- [ ] **API:** Errors use RFC 9457 (`application/problem+json`), timestamps are UTC ISO-8601 (`Z`), and money uses integer minor units.
- [ ] **MCP:** Tool names use `<app_slug>_<verb>_<noun>`, call the validated service layer (never raw SQL), and mark destructive actions.
- [ ] **AI / BYOK:** Uses `AI_PROVIDER`, `AI_BASE_URL`, `AI_MODEL`, `AI_API_KEY` env vars; no secrets in client bundles; degrades gracefully when offline.
