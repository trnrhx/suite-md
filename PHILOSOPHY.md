# `SUITE.md` Philosophy

`SUITE.md` captures how a collection of personal or small-team applications behaves together as a cohesive software suite—like a private Google Workspace, Microsoft Office, or Adobe Creative Cloud—without forcing a shared framework, programming language, or monorepo.

## The Trio: `AGENTS.md`, `DESIGN.md`, and `SUITE.md`

Modern AI-assisted development already has strong emerging conventions for single repositories and visual systems:

- **`AGENTS.md`** defines how an agent works *inside one repository* (build commands, test runners, code style).
- **`DESIGN.md`** defines how an interface *looks and feels* (colors, typography, spacing, visual intent).
- **`SUITE.md`** defines how multiple independent apps *interoperate as one suite* (topology, visual token bindings, auth lanes, health checks, backups, anti-lock-in exports, discovery, and optional MCP/AI conventions).

Each file solves a distinct layer of context loss. Together, they let you spin up a new Go binary, Python service, static HTML tool, or native client and have it feel like it belongs to the same family on day one.

## Two Layers: Normative Contracts + Human/Agent Rationale

Like `DESIGN.md`, a `SUITE.md` file pairs:

1. **Structured YAML metadata** (frontmatter or fenced `yaml` blocks) for unambiguous defaults: tenancy tier, surface profiles, `suite_version`, `design` reference, and `omitted` sections.
2. **Concise Markdown prose and Do's & Don'ts** explaining *why* those boundaries exist—so coding agents apply judgment rather than blindly guessing.

Vague instructions (*"make sure auth and backups work nicely together"*) cause agents to invent incompatible hacks in every repo. Concrete contracts (*"Lane B API/MCP routes return 401/403 JSON and never HTML login redirects; `GET /healthz` never leaks internal versions"*) eliminate whole classes of integration bugs before a line of code is written.

## Negative Constraints Define the Suite

What you explicitly forbid matters as much as what you specify:

- **Don't** couple unrelated apps through undocumented shared databases; isolate datastores by default, and declare a single Schema Owner and Backup Owner when intentionally sharing a store.
- **Don't** leak operator chrome (raw JSON export buttons, MCP endpoints, health badges) into primary daily navigation for non-technical users.
- **Don't** rely on browser-side cross-origin fetches for suite discovery or remote CSS for offline rendering; vendor CSS locally and fetch discovery manifests server-side.
- **Don't** silently rewrite older apps to a newer `suite_version` during routine bug fixes; match the app's pinned version unless explicitly asked to upgrade.

## Minimal Floor, Open Extension

The specification standardizes only the seams where inconsistency hurts: identity, visual token bindings, auth boundaries, health/backup/export, and optional discovery/API/MCP/BYOK contracts. Everything beyond that floor is yours to extend. Unknown headings and custom keys are preserved, unused sections are cleanly excluded via `omitted:`, and third-party open-source apps coexist gracefully alongside custom-built tools.
