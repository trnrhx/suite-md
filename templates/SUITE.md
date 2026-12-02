---
spec_version: "0.1"
suite_version: "2026-12"
name: "My Software Suite"
tenancy: "solo-remote"            # solo-local | solo-remote | small-team
design: "./DESIGN.md"             # Optional path/URL to DESIGN.md; omit to use inline tokens
omitted: []                       # List intentionally excluded sections
modules:
  discovery: true
  api_mcp: true
  ai_byok: false
---

# `SUITE.md` — Shared Suite Conventions

> **Agent Rule:** Read this file before designing or modifying any app in this suite.
> Match each app's pinned `suite_version` during routine edits; only migrate an app to a newer `suite_version` when explicitly asked.

---

## 1. Surface Profiles

Each app declares one `surface`. Only rules for that surface apply:

| Surface | Applies | Skips |
| :------ | :------ | :---- |
| `web-app` | Topology, Visual (CSS), Auth, Ops (`/healthz`, Backup, Export), opt-in modules | CLI flags |
| `static-web` | Topology, Visual (CSS), Static Discovery, in-UI Export/Import | `/healthz`, server auth/backups, server BYOK keys |
| `native-client` | Topology, Visual (semantic tokens), Client Auth, in-UI Export | `/healthz`, discovery server, CSS |
| `cli` | Topology, CLI UX (`--version`, `--json`, `--export`, `NO_COLOR`), Backup/Export | CSS, HTTP auth, `/healthz` |
| `service` | Topology, Auth (Lane B), Ops (`/healthz`, Backup, Export), opt-in API/MCP/BYOK | Visual/UI |

---

## 2. Topology & Data Ownership

* **App IDs:** MUST use `kebab-case` (e.g., `invoice-tracker`).
* **Addressing:** `https://<app-id>.<suite-domain>` (remote) or `http://127.0.0.1:<port>` (local port band `4100–4199`).
* **Preferred Stack *(Overridable)*:** `<e.g., Go + SQLite + HTMX>` — honor unless the domain has a concrete incompatibility (flag it first).
* **Data Ownership:**
  * **Default (`SHOULD`):** One isolated datastore per app. Link across apps via URLs, HTTP APIs, or MCP.
  * **Shared-Store Exception (`MAY`):** Apps sharing one DB or vault MUST declare: (1) one **Schema Owner**, (2) one **Backup Owner**, and (3) safe concurrency (SQLite `WAL` + `busy_timeout >= 5000ms`, Postgres, or atomic file writes).

---

## 3. Visual & UX Contract (`DESIGN.md`-Compatible)

* **Source of Truth:** If `design` is set, inherit palette, typography, and component rules from `@DESIGN.md` and bind semantic roles to `--suite-*`. Otherwise, use this semantic table (for CSS and `native-client` mapping):

| Semantic Role | CSS Variable (`web`) | Light | Dark |
| :------------ | :------------------- | :---- | :--- |
| Background | `--suite-bg` | `#FAF9F6` | `#121214` |
| Surface | `--suite-surface` | `#FFFFFF` | `#1A1A1E` |
| Raised surface | `--suite-surface-raised` | `#F3F2EE` | `#242429` |
| Primary text | `--suite-text` | `#18181B` | `#F4F4F5` |
| Muted text | `--suite-text-muted` | `#63636B` | `#A1A1AA` |
| Border | `--suite-border` | `#E4E4E7` | `#2E2E34` |
| Accent | `--suite-accent` | `#2563EB` | `#60A5FA` |
| Accent contrast | `--suite-accent-contrast` | `#FFFFFF` | `#0B1220` |
| Success / Warn / Danger | `--suite-success` / `-warn` / `-danger` | `#16A34A` / `#D97706` / `#DC2626` | `#4ADE80` / `#FBBF24` / `#F87171` |
| Radius / Fonts | `--suite-radius-md`, `--suite-font-sans`, `--suite-font-mono` | `8px`, `system-ui`, `ui-monospace` | *(same)* |

* **Vendored-First CSS (`web-app`, `static-web`):** Bundle a local copy of `@suite-tokens.css` so offline PWAs and cold-start local apps never lose styling; optionally layer a remote override.
* **Theme Sync:** Default to OS `prefers-color-scheme`; manual toggles use `[data-theme="light" | "dark"]`.
* **UX Floor:** Support `Cmd/Ctrl+K`, `/`, `Esc`, destructive confirmations, and `>= 44×44px` mobile touch targets. Keep operator chrome (export, backups, MCP, `suite_version`) inside Settings or a command palette.
* **Suite Switcher *(Optional)*:** Headers MAY render a 9-dot switcher from static/env `SUITE_APPS` JSON (`[{"id","name","url","icon","external?"}]`) — never browser-side cross-origin `fetch()`.
* **CLI Binding (`cli`):** Support `--version`, `--json`, `--export`, `NO_COLOR`, and non-zero exit codes with `stderr` errors.

---

## 4. Auth & Access Boundary (3 Lanes)

* **Lane A — Interactive Auth (Human Browser):** `<local-loopback | proxy-header | app-session>`
  * `local-loopback`: Bind strictly to `127.0.0.1`; zero app auth.
  * `proxy-header`: Trust `Tailscale-User-Login`, `Cf-Access-Authenticated-User-Email`, or `Remote-User` **only** from loopback or trusted proxy CIDRs.
  * `app-session`: Passkey, magic link, or password with `HttpOnly`, `Secure`, `SameSite=Lax` cookies.
* **Lane B — Service & Agent Auth (MCP, Backups, Scripts):** Non-browser routes (`/api/*`, `/mcp`, `/api/export`) MUST return `401`/`403` JSON (never HTML login redirects). Authenticate via scoped `Bearer` token, proxy service token, or loopback/tailnet bind.
* **Lane C — Scoped Share Routes *(Optional)*:** `/share/<high-entropy-token>` for guests/clients; narrowly scoped, optional expiry, zero suite nav/operator chrome, isolated from `/api/*`, `/mcp`, and discovery.
* **Actor Attribution (`small-team`):** Record `created_by` and `updated_by` from Lane A/B identity.

---

## 5. Ops, Health, Backups & Anti-Lock-In

* **Health (`web-app`, `service`):** Unauthenticated `GET /healthz` returning `200 {"status":"ok"}` or `503 {"status":"error"}`. Fast; MUST NOT leak versions, DB schemas, or stack traces.
* **Backup Mode:** Declare `local-snapshot` (`sqlite3 .backup`/`pg_dump`, never blind-copy hot DBs), `remote-export` (Lane-B `GET /api/export`), or `provider-native` (Litestream, D1 Time Travel, RDS).
* **Anti-Lock-In:** Every stateful app MUST provide full user-data export (`GET /api/export`, `cli --export`, or in-UI Export/Import JSON).

---

## 6. Suite Discovery *(Opt-In)*

Expose `GET /.well-known/suite-app.json` **behind auth** (or static `public/` for `static-web`), fetched server-side only. Launchers MUST handle `404` gracefully for OSS apps.

```json
{
  "spec_version": "0.1",
  "suite_version": "2026-12",
  "id": "invoice-tracker",
  "name": "Invoice Tracker",
  "surface": "web-app",
  "lifecycle": "always-on",
  "version": "1.2.0",
  "backup_mode": "local-snapshot",
  "data_store": "isolated",
  "capabilities": ["export", "mcp"],
  "endpoints": { "health": "/healthz", "export": "/api/export", "mcp": "/mcp" }
}
```

---

## 7. API & MCP Conventions *(Opt-In)*

* **Errors:** RFC 9457 (`Content-Type: application/problem+json`):
  `{"type":"about:blank","title":"Not Found","status":404,"detail":"Invoice #42 does not exist"}`
* **Data:** UTC ISO-8601 timestamps (`Z`), integer minor units (cents) for money, cursor or `limit`/`offset` pagination.
* **MCP:** Explicit per-app opt-in. Name tools `<app_slug>_<verb>_<noun>`, call the validated service layer (never raw SQL), annotate read-only vs. destructive, and expose Streamable HTTP at `/mcp` (Lane B) or `stdio` (`cli`).

---

## 8. AI / BYOK Adapter *(Opt-In)*

* Configure via `.env`: `AI_PROVIDER`, `AI_BASE_URL`, `AI_MODEL`, `AI_API_KEY`.
* Keep `AI_API_KEY` server-side only (never in client JS / `static-web`). Store prompts as editable config, enforce timeouts + 1–2 retries, and degrade gracefully if local runtimes are offline.

---

## 9. Hard Invariants

1. Vendor `suite-tokens.css` locally and default to OS `prefers-color-scheme`.
2. Keep `GET /healthz` unauthenticated and minimal (`{"status":"ok"}`); keep `/.well-known/suite-app.json` behind auth.
3. Never return HTML login redirects on Lane B (`/api/*`, `/mcp`, `/api/export`) — return `401`/`403` JSON.
4. Never blind-copy live databases; ship a safe snapshot hook or `GET /api/export` escape hatch.
5. Respect each app's pinned `suite_version` on routine edits; only upgrade conventions when explicitly asked.
