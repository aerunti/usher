# Documentation standard

This project follows the Seed ecosystem's project documentation standard.
The canonical reference is `seed-lang/docs/DOCS.md`; the rules that apply
to this repository are below. **All project documentation is kept in
English** (code comments included), regardless of the language used in
discussions with the maintainer.

## Document set

| File | Role |
|---|---|
| `README.md` (root) | what it is, quickstart, layout — read first |
| `AGENTS.md` (root) | entry point for agents/LLMs: invariants, gates, style |
| `docs/PRD.md` | product: vision, pillars, contractor decisions |
| `docs/SPECS.md` | current technical contract (architecture, interfaces, errors) |
| `docs/ROADMAP.md` | now/next/later, milestones, risks |
| `docs/CHANGELOG.md` | changes by version (Keep a Changelog) |
| `docs/DECISIONS.md` | append-only ADRs (never rewrite; supersede) |
| `docs/RELEASE.md` | pre-tag checklist |
| `RUNBOOK.md` (root) | operations: systemd, reload, rollback, drill |

## Code

- `///` documents the next top-level item; `//!` documents the module.
- Document every `pub` item, every struct field and every enum variant.
- Required sections per item kind (Arguments/Returns/Errors/Safety/
  Ownership/Complexity) and examples in fenced `sd` blocks with real
  code: see `seed-lang/docs/DOCS.md`.
- API facts live in `///`; product/rationale/roadmap live in the Markdown
  guides. Do not duplicate signatures in `SPECS.md`.

## Generate and check

```sh
seed doc                  # writes build/doc
seed doc --check          # validates docs, sections, links and guides
seed doc --check --strict # warnings are errors; use before a tag
```

Run `seed doc --check` before any commit that changes documented code or
guides. `docs/html/` is a generated artifact — publish it only from a
release job, with the generated banner, never by hand.

(Note: usher has no `seed.toml` of its own yet; until it does, `seed doc`
runs from the `seed-lang` checkout with this project as target, or the
guides are checked by hand. Record the change here when that lands.)
