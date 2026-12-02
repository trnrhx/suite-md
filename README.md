# `SUITE.md`

An open format specification for describing shared conventions across a personal or small-team software suite to coding agents. `SUITE.md` turns loose single-serving apps, home-cooked tools, and internal utilities into one cohesive suite—like your own private Google Workspace or Microsoft Office—without forcing a shared framework, programming language, or monorepo.

It is the companion to [`AGENTS.md`](https://agents.md/) and [`DESIGN.md`](https://github.com/google-labs-code/design.md).

## The Trio

| Standard | Scope | What It Governs |
| :------- | :---- | :-------------- |
| **`AGENTS.md`** | Single repository | Build commands, test runners, code style, and repo rules for coding agents |
| **`DESIGN.md`** | Visual identity | Palette, typography, spacing, aesthetic intent, and `@google/design.md` linting |
| **`SUITE.md`** | Multi-app suite | Topology, `--suite-*` token bindings, 3-lane auth, `/healthz`, safe backups/exports, discovery, and optional API/MCP/BYOK contracts |

## Quick Example

```md
---
spec_version: "0.1"
suite_version: "2026-12"
name: "Homelab Suite"
tenancy: "solo-remote"
design: "./DESIGN.md"
---

## Visual & UX Contract
- Vendor `@suite-tokens.css` locally so offline PWAs never lose styling.
- Default to OS `prefers-color-scheme`; keep export/backup chrome in Settings.

## Auth & Access Boundary
- **Lane A (Browser):** `proxy-header` trusting `Tailscale-User-Login` from trusted proxy CIDRs.
- **Lane B (MCP / Backups):** `/api/*` and `/mcp` return `401`/`403` JSON—never HTML login redirects.

## Ops, Health & Anti-Lock-In
- `GET /healthz` returns minimal `200 {"status":"ok"}` publicly.
- Backups use `sqlite3 .backup` (`local-snapshot`); every stateful app exposes `GET /api/export`.
```

Point any app's `AGENTS.md` at your suite file:

```markdown
This repository conforms to `../SUITE.md` (`surface: web-app`, `suite_version: 2026-12`).
```

## Quick Start

1. **Pick a preset** from [`presets/`](./presets) (or start from [`templates/SUITE.md`](./templates/SUITE.md)):
   - [`presets/solo-local.md`](./presets/solo-local.md) — Laptop web, CLI, and local AI (`127.0.0.1`)
   - [`presets/homelab-tailscale.md`](./presets/homelab-tailscale.md) — Docker + Tailscale hybrid suite (custom apps + OSS apps)
   - [`presets/small-team-vps.md`](./presets/small-team-vps.md) — 2–15 person VPS suite with proxy/session auth, guest share links, and actor attribution
2. **Vendor [`templates/suite-tokens.css`](./templates/suite-tokens.css)** into your web apps (or generate overrides from `DESIGN.md` with `npx @google/design.md export`).
3. **Optional — Install the companion agent skill (`suite-md`):**

```bash
# Skills CLI (from GitHub)
npx skills add trnrhx/suite-md

# Antigravity (global skill, macOS / Linux)
cp -r skills/suite-md ~/.gemini/config/skills/suite-md

# Antigravity (global skill, Windows PowerShell)
Copy-Item -Recurse -Force skills\suite-md "$HOME\.gemini\config\skills\suite-md"
```

You can also copy `skills/suite-md` into `.agents/skills/suite-md` in any project workspace.

## Condensed Specification Reference

The full normative specification lives at [`docs/spec.md`](./docs/spec.md), and the design rationale lives in [`PHILOSOPHY.md`](./PHILOSOPHY.md).

### Surface Profiles

Apps declare one `surface` so non-web tools never inherit browser-only rules:

| Surface | Applies | Skips |
| :------ | :------ | :---- |
| `web-app` | Topology, Visual (CSS), Auth, Ops (`/healthz`, Backup, Export), opt-in modules | CLI flags |
| `static-web` | Topology, Visual (CSS), Static Discovery, in-UI Export/Import | `/healthz`, server auth/backups, server BYOK keys |
| `native-client` | Topology, Visual (semantic tokens), Client Auth, in-UI Export | `/healthz`, discovery server, CSS |
| `cli` | Topology, CLI UX (`--version`, `--json`, `--export`, `NO_COLOR`), Backup/Export | CSS, HTTP auth, `/healthz` |
| `service` | Topology, Auth (Lane B), Ops (`/healthz`, Backup, Export), opt-in API/MCP/BYOK | Visual/UI |

### Section Order

| # | Section | Scope |
| :- | :------ | :---- |
| 1 | `Surface Profiles` | Core |
| 2 | `Topology & Data Ownership` | Core |
| 3 | `Visual & UX Contract` | Core *(UI surfaces)* |
| 4 | `Auth & Access Boundary` | Core *(networked surfaces)* |
| 5 | `Ops, Health, Backups & Anti-Lock-In` | Core |
| 6 | `Suite Discovery` | Opt-In |
| 7 | `API & MCP Conventions` | Opt-In |
| 8 | `AI / BYOK Adapter` | Opt-In |
| 9 | `Hard Invariants` | Recommended recap |

### Suite Discovery & Zero-CORS Switcher

Apps opting into Discovery expose `GET /.well-known/suite-app.json` **behind auth** for server-side launchers, backup runners, and MCP aggregators:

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

For in-browser navigation, web headers MAY render a 9-dot **Suite Switcher** from a static or `SUITE_APPS` JSON list (supporting both conforming apps and external OSS apps without browser-side cross-origin fetches).

### Consumer Behavior for Unknown Content

| Scenario | Behavior |
| :------- | :------- |
| Unknown `##` heading or YAML key | Preserve; do not error |
| Unknown `capabilities` entry | Accept without error |
| External `@`-reference | Resolve referenced file on demand |
| `404` on `/.well-known/suite-app.json` | Treat as non-conforming / OSS app; do not fail launcher |
| Duplicate `##` heading or top-level YAML key | Error; reject the file |

## Interoperability

* **`DESIGN.md`:** Reference a shared `DESIGN.md` via `design: ./DESIGN.md` and use `@google/design.md` for contrast linting and CSS/Tailwind token exports.
* **`AGENTS.md`:** Link each repository to its suite's `SUITE.md` and stamp its pinned `suite_version`.
* **RFC 9457:** Standard `application/problem+json` error envelopes for HTTP APIs.
* **`build-ssa`:** Designed to pair cleanly with [`single-serve-application`](https://github.com/trnrhx/single-serve-application) as an optional suite standard, while remaining completely usable with any agent or hand-written app.

## Repository Structure

```text
suite-md/
├── LICENSE
├── README.md
├── PHILOSOPHY.md
├── CONTRIBUTING.md
├── conformance-checklist.md
├── docs/
│   └── spec.md
├── templates/
│   ├── SUITE.md
│   └── suite-tokens.css
├── presets/
│   ├── solo-local.md
│   ├── homelab-tailscale.md
│   └── small-team-vps.md
└── skills/
    └── suite-md/
        └── SKILL.md
```

## Status

`SUITE.md` is at version `0.1` (`alpha`). The specification, presets, and companion skill are ready for real-world testing and may evolve as multi-app patterns mature.

## License

[Apache License 2.0](./LICENSE)
