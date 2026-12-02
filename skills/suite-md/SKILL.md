---
name: suite-md
description: >-
  Create, adopt, audit, or upgrade a SUITE.md specification for a cohesive personal or
  small-team software suite. Use when the user wants to generate a new SUITE.md, wire an
  existing or new app to SUITE.md conventions (visual tokens, 3-lane auth, /healthz,
  backups/export, discovery, MCP), audit an app against SUITE.md, or migrate an app to a
  newer suite_version.
---

# `suite-md`

Manage and enforce [`SUITE.md`](../../docs/spec.md) conventions across a personal or small-team software suite—the companion to `AGENTS.md` and `DESIGN.md`.

## Mode Router

Determine which mode the user needs:

1. **Init (`create`)** — No `SUITE.md` exists yet, or the user wants to start a new suite convention file.
2. **Adopt (`apply`)** — A `SUITE.md` exists and the user wants to wire a new or existing app to conform to it.
3. **Audit (`check`)** — The user wants to verify an app repository (or running instance) against `SUITE.md`.
4. **Upgrade (`migrate`)** — An existing app pins an older `suite_version` and the user explicitly asks to upgrade it.

---

## Mode 1: Init (`create`)

1. Ask **1–2 concise questions** if not already clear:
   * Deployment & tenancy profile: `solo-local` (laptop), `homelab-tailscale` (Docker/Tailnet), or `small-team-vps` (2–15 users).
   * Existing `DESIGN.md` to reference? Opt-in modules (`discovery`, `api_mcp`, `ai_byok`)?
2. Start from the closest preset (`solo-local`, `homelab-tailscale`, or `small-team-vps`) or the full template, **physically removing unused sections** and listing them in `omitted:` so the resulting `SUITE.md` stays lean (~90–150 lines) and ends with `## Hard Invariants`.
3. If `web-app` or `static-web` apps are part of the suite and no `DESIGN.md` overrides it, also write `suite-tokens.css` alongside `SUITE.md`.

---

## Mode 2: Adopt (`apply`)

1. Read the suite's `SUITE.md` (and `DESIGN.md` if `design:` is set).
2. Identify the app's `surface` (`web-app`, `static-web`, `native-client`, `cli`, or `service`) and apply **only** rules for that surface:
   * **Hook `AGENTS.md`:** Add a 1-line pointer (`This repo conforms to SUITE.md (surface: <surface>, suite_version: <version>).`).
   * **Visuals:** Vendor `suite-tokens.css` locally (or map semantic tokens for `native-client`); default to OS `prefers-color-scheme`; keep operator chrome in Settings/palette; wire optional `SUITE_APPS` switcher if requested.
   * **Auth:** Implement Lane A (`local-loopback`, `proxy-header` with trusted CIDR check, or `app-session`) and ensure Lane B (`/api/*`, `/mcp`, `/api/export`) returns `401`/`403` JSON—never HTML redirects.
   * **Ops:** Add minimal unauthenticated `GET /healthz` (`web-app`, `service`), safe backup hook (`local-snapshot`, `remote-export`, or `provider-native`), and full user-data export hatch.
   * **Opt-In Modules:** Add authenticated `GET /.well-known/suite-app.json` (if `discovery`), RFC 9457 error responses + `<app_slug>_<verb>_<noun>` MCP tools (if `api_mcp`), and `.env`-driven AI adapter (if `ai_byok`).
   * **Pin Version:** Stamp `suite_version` in `/.well-known/suite-app.json`, `AGENTS.md`, or `README.md`.

---

## Mode 3: Audit (`check`)

1. Read `SUITE.md` (and `DESIGN.md` if referenced).
2. Run through the applicable items in [conformance-checklist.md](../../conformance-checklist.md) for the app's `surface`.
3. Output a concise **Pass / Fail / N/A** table citing exact file paths and line numbers for any failures. **Do not modify files** unless the user asks you to fix the findings.

---

## Mode 4: Upgrade (`migrate`)

> **Rule:** Never silently upgrade an app's `suite_version` during routine bug fixes. Only run this mode when the user explicitly requests a convention upgrade.

1. Compare the app's pinned `suite_version` against the current `SUITE.md`.
2. Present a short migration diff (what changed in tokens, endpoints, auth, or manifest fields) and confirm before editing.
3. Apply changes without risking live user data (preserve DB schemas/migrations), update the pinned `suite_version`, and re-run Mode 3 (Audit) to confirm compliance.
