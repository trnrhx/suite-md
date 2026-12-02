---
spec_version: "0.1"
suite_version: "2026-12"
name: "Local Personal Suite"
tenancy: "solo-local"
design: "./DESIGN.md"             # Optional; remove to use Section 3 inline tokens
omitted:
  - "Suite Discovery"
  - "Lane C Scoped Share Routes"
  - "Actor Attribution"
---

# `SUITE.md` — Solo Local Preset

> **Agent Rule:** Read this file before building or editing any app in this suite.
> Match each app's pinned `suite_version` on routine edits; only migrate when explicitly asked.

---

## 1. Surface Profiles

* **`web-app`:** Local browser tools (`http://127.0.0.1:<port>`). Uses Topology, Visual CSS, Loopback Auth, `/healthz`, Local Backup/Export.
* **`static-web`:** Local HTML / IndexedDB tools. Uses Topology, Visual CSS, in-UI JSON Export/Import.
* **`cli`:** Terminal utilities. Uses `--version`, `--json`, `--export`, `NO_COLOR`, `stderr` errors, and `stdio` MCP.
* **`service`:** Local background workers or AI proxies. Uses Loopback Auth, `/healthz`, BYOK Adapter.

---

## 2. Topology & Data Ownership

* **App IDs:** `kebab-case` (e.g., `clip-notes`). Assign ports in `4100–4199`.
* **Data Ownership:** One isolated SQLite DB or folder per app by default (`SHOULD`).
* **Multi-Lens Exception (`MAY`):** Apps sharing one personal DB or Markdown vault MUST declare one **Schema Owner**, one **Backup Owner**, and enable SQLite `WAL` + `busy_timeout >= 5000ms`.

---

## 3. Visual & UX Contract

* **Tokens:** Inherit `@DESIGN.md` if present; otherwise vendor `@suite-tokens.css` locally (`--suite-bg`, `--suite-surface`, `--suite-text`, `--suite-accent`, `--suite-border`, `--suite-danger`).
* **Theme:** Default to OS `prefers-color-scheme` so all `localhost:<port>` apps stay visually synced without cross-origin storage.
* **UX:** Support `Cmd/Ctrl+K`, `/`, `Esc`, and confirmation before destructive deletes.
* **Suite Switcher *(Optional)*:** Read `SUITE_APPS` JSON (`[{"id","name","url","icon"}]`) to link local ports together—no cross-origin `fetch()`.
* **CLI:** Support `--version`, `--json`, `--export`, and `NO_COLOR`.

---

## 4. Auth & Access Boundary

* **Lane A (Human) & Lane B (Local Agent/Scripts):** Bind strictly to `127.0.0.1` (`local-loopback`). Zero app login walls.
* **API Errors:** Return RFC 9457 JSON (`application/problem+json`), never HTML error pages.

---

## 5. Health, Backups & Anti-Lock-In

* **Health (`web-app`, `service`):** `GET /healthz` returns `200 {"status":"ok"}`.
* **Backups (`local-snapshot`):** Ship a safe snapshot script (`sqlite3 .backup` or `tar` of static files)—never blind-copy a live SQLite file.
* **Anti-Lock-In:** Every stateful app provides full user-data export (`GET /api/export`, `cli --export`, or in-UI Export/Import JSON).

---

## 6. MCP & Local AI *(Opt-In)*

* **MCP:** Explicit per-app opt-in. Name tools `<app_slug>_<verb>_<noun>`, call the validated service layer, and expose `stdio` (`cli`) or Streamable HTTP at `/mcp` (`127.0.0.1` only).
* **Local AI / BYOK:** Configure via `.env` (`AI_PROVIDER`, `AI_BASE_URL`, `AI_MODEL`, `AI_API_KEY`). Keep keys server-side and degrade gracefully if Ollama / local runtimes are offline.

---

## 7. Hard Invariants

1. Bind strictly to `127.0.0.1`; never expose unauthenticated local apps to `0.0.0.0`.
2. Vendor `suite-tokens.css` locally and default to OS `prefers-color-scheme`.
3. Never blind-copy live SQLite files; use `sqlite3 .backup` + full JSON/CSV export.
4. Keep `AI_API_KEY` out of client JS bundles and static HTML builds.
5. Respect each app's pinned `suite_version` unless asked to upgrade.
