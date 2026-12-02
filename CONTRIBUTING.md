# Contributing to `SUITE.md`

Thank you for contributing to `suite-md`.

## Guiding Principles

1. **Keep the structural floor minimal.** `SUITE.md` is designed to be read by both humans and coding agents (including smaller, fast models). Every rule in the core specification must earn its keep from a real interoperability or operational failure mode.
2. **Propose spec changes in an issue first.** Before submitting a pull request that alters `docs/spec.md` or changes required fields in `/.well-known/suite-app.json`, open an issue describing the concrete multi-app scenario and why existing extension points (`omitted:`, `@`-references, or custom keys) are insufficient.
3. **Presets should be lean and opinionated.** New presets in `presets/` should physically omit unused sections rather than leaving disabled flags, and end with a concise `## Hard Invariants` recap.
4. **Keep examples valid.** Any JSON or YAML snippets in docs, templates, or presets must parse cleanly.

## License

By contributing to this repository, you agree that your contributions will be licensed under the [Apache License, Version 2.0](./LICENSE).
