# `SUITE.md` Specification

* **Version:** `0.1` (alpha)
* **Status:** Draft Open Standard

`SUITE.md` is an open, stack-agnostic Markdown specification for describing shared conventions across a personal or small-team software suite to both human developers and AI coding agents. It is the companion to [`AGENTS.md`](https://agents.md/) (per-repo coding rules) and [`DESIGN.md`](https://github.com/google-labs-code/design.md) (visual design systems).

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHOULD**, **SHOULD NOT**, and **MAY** in this document are to be interpreted as described in RFC 2119.

---

## 1. File Structure

A `SUITE.md` file has two layers:

1. **YAML Metadata** — Machine-readable suite configuration placed in YAML front matter (`---` fences at the top of the file) and/or interleaved fenced ```` ```yaml ```` blocks within `##` sections. When interleaved blocks are used, consumers merge all blocks into a single configuration tree; duplicate top-level keys across front matter and blocks MUST be rejected as an error.
2. **Markdown Prose** — Human- and agent-readable rationale, rules, and concrete Do's & Don'ts organized under `##` headings.

### External References (`@path`)

`SUITE.md` MAY reference external files in inline code spans using `@<path>[#<fragment>]` syntax (for example, `@DESIGN.md` or `@suite-tokens.css`). Consumers resolve referenced files on demand; if a fragment is unsupported for the target file type, consumers ignore the fragment and read the whole file.

### Canonical Section Order

Sections use `##` headings. Any section MAY be omitted (and listed in `omitted:` if intentional), but present sections SHOULD appear in this order:

| # | Section | Required / Opt-In |
| :- | :------ | :---------------- |
| 1 | `Surface Profiles` | Core |
| 2 | `Topology & Data Ownership` | Core |
| 3 | `Visual & UX Contract` | Core *(UI surfaces)* |
| 4 | `Auth & Access Boundary` | Core *(networked surfaces)* |
| 5 | `Ops, Health, Backups & Anti-Lock-In` | Core |
| 6 | `Suite Discovery` | Opt-In |
| 7 | `API & MCP Conventions` | Opt-In |
| 8 | `AI / BYOK Adapter` | Opt-In |
| 9 | `Hard Invariants` | Recommended recap |

---

## 2. Frontmatter / Schema Reference

```yaml
spec_version: "0.1"              # Required. Specification version.
suite_version: "2026-12"         # Required. User's revision pin (date or semver).
name: "My Software Suite"        # Required. Human-readable suite name.
tenancy: "solo-remote"           # Required: solo-local | solo-remote | small-team
design: "./DESIGN.md"            # Optional. Path or URL to shared DESIGN.md.
omitted:                         # Optional. Sections intentionally excluded.
  - "AI / BYOK Adapter"
modules:                         # Optional. Explicit opt-in flags.
  discovery: true
  api_mcp: true
  ai_byok: false
```

---

## 3. Surface Profiles

Every app in a suite MUST declare one `surface` profile. Rules apply only to surfaces for which they are defined:

| Surface | Description | Applies | Skips |
| :------ | :---------- | :------ | :---- |
| `web-app` | Server-backed web app or PWA | Topology, Visual (CSS), Auth, Ops (`/healthz`, Backup, Export), opt-in modules | CLI flags |
| `static-web` | Client-only web app (Pages, local HTML, IndexedDB/OPFS) | Topology, Visual (CSS), Static Discovery, in-UI Export/Import JSON | `/healthz`, server auth/backups, server BYOK secrets |
| `native-client` | Desktop or mobile native app (SwiftUI, Compose, Tauri) | Topology, Visual (semantic token mapping), Client Auth, in-UI Export | `/healthz`, discovery server, CSS |
| `cli` | Terminal command or local daemonless utility | Topology, CLI UX (`--version`, `--json`, `--export`, `NO_COLOR`), Backup/Export | CSS, HTTP auth, `/healthz` |
| `service` | Headless API, worker, MCP server, or AI proxy | Topology, Auth (Lane B), Ops (`/healthz`, Backup, Export), opt-in API/MCP/BYOK | Visual/UI |

---

## 4. Topology, Stack Defaults & Data Ownership

* **App IDs:** MUST use `kebab-case` (e.g., `invoice-tracker`).
* **Addressing:** Remote suites SHOULD use a consistent subdomain pattern (`https://<app-id>.<suite-domain>`). Local suites SHOULD assign non-colliding `127.0.0.1:<port>` ports from a documented band (e.g., `4100–4199`).
* **Overridable Stack Defaults:** `SUITE.md` MAY declare a preferred stack (e.g., `Go + SQLite + HTMX`). Coding agents SHOULD honor it unless the problem domain has a concrete incompatibility, which MUST be flagged before diverging.
* **Data Ownership:**
  * **Default (`SHOULD`):** Each stateful app owns one isolated datastore. Cross-app links use stable deep URLs, HTTP APIs, or MCP.
  * **Shared-Store / Multi-Lens Exception (`MAY`):** Multiple apps (for example, Calendar, Notes, and Kanban acting as separate lenses over a single SQLite database or Markdown vault) MAY share a datastore **only if** the suite declares:
    1. Exactly **one Schema Owner** (sole repository permitted to run DDL/migrations).
    2. Exactly **one Backup Owner** (sole repository or job responsible for snapshots).
    3. Safe concurrency (SQLite `WAL` mode with `busy_timeout >= 5000ms`, Postgres, or atomic file writes for vaults).

---

## 5. Visual, UX & Suite Switcher Contract (`DESIGN.md`-Compatible)

* **Source of Truth:** If `design` is set, `DESIGN.md` is the visual source of truth (compatible with `@google/design.md` linting and exports), and its semantic roles MUST bind to the `--suite-*` CSS variables. Otherwise, define the semantic token table inline in `SUITE.md` using platform-agnostic role names (`bg`, `surface`, `surface-raised`, `text`, `text-muted`, `border`, `accent`, `accent-contrast`, `success`, `warn`, `danger`, `font-sans`, `font-mono`, `radius-sm`, `radius-md`, `radius-lg`, `space-sm`, `space-md`, `space-lg`) with light and dark values so `native-client` apps can map the same palette to SwiftUI or Jetpack Compose.
* **Vendored-First CSS (`web-app`, `static-web`):** Apps MUST bundle a local copy of `suite-tokens.css` so offline PWAs and cold-start local apps render reliably. An optional central URL MAY be layered as an override when reachable.
* **Theme Sync:** Apps SHOULD default to OS `prefers-color-scheme` (which synchronizes across `localhost:<port>` origins automatically). Explicit manual toggles MAY override per app via `[data-theme="light" | "dark"]`.
* **UX & Accessibility Floor:**
  * Web apps SHOULD support `Cmd/Ctrl+K` (command/jump), `/` (search focus), `Esc` (dismiss), and explicit confirmation before destructive actions.
  * Interactive touch targets MUST be at least `44×44px` on mobile viewports with responsive single-column layouts.
  * **Quiet Operator Chrome:** Export buttons, backup status, MCP endpoints, and `suite_version` badges SHOULD live in Settings, a footer, or a command palette—never cluttering primary daily navigation for non-technical users.
* **Optional Zero-CORS Suite Switcher:** `web-app` and `static-web` headers MAY render a 9-dot app switcher populated from a static config or `SUITE_APPS` environment variable:
  ```json
  [
    { "id": "invoices", "name": "Invoices", "url": "https://invoices.home.arpa", "icon": "receipt" },
    { "id": "budget", "name": "Actual Budget", "url": "https://budget.home.arpa", "external": true }
  ]
  ```
  Launchers and switchers MUST NOT rely on browser-side cross-origin `fetch()` calls to discover apps.
* **CLI Binding (`cli`):** CLI tools MUST support `--version`, `--json`, `--export`, respect `NO_COLOR`, and write errors to `stderr` with non-zero exit codes.

---

## 6. Auth & Access Boundary (3 Lanes)

Networked apps (`web-app`, `service`) split authentication into explicit lanes so human browsers, automated agents, and guest share links do not collide:

* **Lane A — Interactive Auth (Human Browser):** Select one profile per suite or app:
  * `local-loopback`: Bind strictly to `127.0.0.1`; zero app auth.
  * `proxy-header`: Trust identity headers (`Tailscale-User-Login`, `Cf-Access-Authenticated-User-Email`, or `Remote-User`) **only** when the request arrives from loopback or a configured trusted proxy CIDR. Reject or strip spoofed headers from untrusted sources.
  * `app-session`: First-party authentication (passkey, magic link, or password) issuing `HttpOnly`, `Secure`, `SameSite=Lax` cookies.
* **Lane B — Service & Agent Auth (MCP, Backup Runners, Scripts):**
  * Non-browser endpoints (`/api/*`, `/mcp`, `/api/export`) MUST NEVER return HTML login redirects; unauthenticated requests MUST return `401` or `403` JSON.
  * Authenticate via scoped `Authorization: Bearer <token>`, proxy service tokens, or loopback/tailnet-only binding.
* **Lane C — Scoped Share Routes *(Optional)*:**
  * External guest or client links (e.g., `/share/<high-entropy-token>`) MAY bypass Lane A if they are narrowly scoped, optionally expiring, stripped of all suite navigation and operator chrome, and strictly isolated from `/api/*`, `/mcp`, and discovery.
* **Actor Attribution (`small-team`):** Multi-user apps MUST record `created_by` and `updated_by` using the canonical user identifier from Lane A or Lane B.

---

## 7. Ops, Health, Backups & Anti-Lock-In

* **Health Endpoint (`web-app`, `service`):** Expose unauthenticated `GET /healthz` returning `200 {"status":"ok"}` or `503 {"status":"error"}`. It MUST execute quickly and MUST NOT leak app versions, database schemas, or stack traces publicly.
* **Backup Mode:** Every stateful app MUST declare one backup mode:
  * `local-snapshot`: Ships a safe snapshot command or `suite-backup` hook (e.g., `sqlite3 .backup`, `pg_dump`). Automated runners MUST NOT blind-copy hot database files.
  * `remote-export`: Exposes Lane-B authenticated `GET /api/export` returning a complete JSON or archive snapshot for external backup runners (works across Docker, VPS, and serverless/edge).
  * `provider-native`: Documents managed continuous snapshots (e.g., Litestream, Cloudflare D1 Time Travel, managed RDS).
* **Anti-Lock-In Escape Hatch:** Every stateful app MUST provide full user-data export (`GET /api/export`, `cli --export`, or in-UI Export/Import JSON for `static-web` and `native-client`).

---

## 8. Suite Discovery *(Opt-In)*

Apps opting into Discovery expose `GET /.well-known/suite-app.json` **behind the app's auth boundary** (or as a static asset in `public/` for `static-web`). Discovery MUST be fetched server-side or orchestrator-side, and suite launchers/monitors MUST handle `404` gracefully so third-party open-source apps coexist cleanly.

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
  "endpoints": {
    "health": "/healthz",
    "export": "/api/export",
    "mcp": "/mcp"
  }
}
```

* `lifecycle`: `"always-on"` | `"scale-to-zero"` (monitors SHOULD avoid aggressive `/healthz` polling on `scale-to-zero` apps).
* `data_store`: `"isolated"` or `"shared:<store-id>"`. When shared, include `"store_role": "owner" | "reader-writer"`.

---

## 9. API & MCP Conventions *(Opt-In)*

* **Error Envelope:** HTTP APIs MUST return [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) Problem Details (`Content-Type: application/problem+json`):
  ```json
  {
    "type": "about:blank",
    "title": "Not Found",
    "status": 404,
    "detail": "Invoice #42 does not exist"
  }
  ```
* **Data Representation:** Timestamps MUST use UTC ISO-8601 (`2026-12-02T21:00:00Z`). Currency MUST use integer minor units (e.g., cents). List endpoints SHOULD use cursor or `limit`/`offset` pagination.
* **MCP Surface (Explicit Per-App Opt-In):**
  * Tool names MUST follow `<app_slug>_<verb>_<noun>` (e.g., `invoice_tracker_list_unpaid`).
  * Tools MUST invoke the app's validated service/API layer and MUST NOT execute raw SQL that bypasses domain invariants.
  * Tools MUST declare read-only vs. mutating/destructive behavior; destructive actions require confirmation or explicit policy opt-in.
  * Transport: Streamable HTTP at `/mcp` (Lane B authenticated, stateless-friendly) for networked apps, or `stdio` for `cli` tools.

---

## 10. AI / BYOK Adapter *(Opt-In)*

* Isolate LLM, vision, and speech calls behind one thin provider adapter configured via `.env`: `AI_PROVIDER`, `AI_BASE_URL`, `AI_MODEL`, `AI_API_KEY`.
* Keep `AI_API_KEY` strictly server-side (NEVER in client JS bundles or `static-web` builds; client-only apps must prompt the user at runtime or call a Lane-B authenticated `service`).
* Store system prompts and rubrics as editable config, enforce request timeouts and bounded retries (1–2 max), and degrade gracefully when a local runtime (e.g., Ollama) is offline.

---

## 11. Version Pinning & Consumer Behavior

### Version Pinning Rule

Each app stamps its target `suite_version` (in `/.well-known/suite-app.json`, `AGENTS.md`, or `README.md`). When making routine bug fixes or feature additions to an existing app, coding agents MUST match that app's pinned `suite_version` and MUST NOT silently rewrite the app to a newer `SUITE.md` revision unless explicitly asked to upgrade.

### Consumer Behavior for Unknown Content

| Scenario | Behavior |
| :------- | :------- |
| Unknown `##` section heading | Preserve; do not error |
| Unknown YAML key in frontmatter or blocks | Preserve as user/suite extension |
| Unknown entry in `capabilities` | Accept without error |
| Unknown `surface` value | Warn and skip surface-specific checks |
| External `@`-reference in prose | Resolve referenced file on demand |
| `404` on `/.well-known/suite-app.json` | Treat as non-conforming / third-party OSS app; do not fail launcher |
| Duplicate `##` section heading | Error; reject the file |
| Duplicate top-level YAML key | Error; reject the file |
