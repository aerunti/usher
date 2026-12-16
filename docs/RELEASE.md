# Release checklist

A tag is a promise. Do not create one until every item below is true.

## 1. Code and tests

- [x] Affected suites pass on Linux (`proxy_test`, `http` tests,
      `crypto`/`tls`/`x509` when touched). Lab libs on Linux:
      90 pass / 0 fail at `c68bd57` (2026-12-14).
- [ ] `make proxy-reload-test` passes (reload/drain without drops).
- [x] Lab libs green on all three hosts for touched packages
      (`./lab.sh --mode libs macmini macbook windows`, checkouts synced
      first). 2026-12-14: macmini 52/0/4, macbook 49/0/7, windows
      39/0/6 — see SPECS §10 lab record.
- [ ] No skipped tests or known-gap cases affecting the release,
      unrecorded.

## 2. Documentation

- [x] `README.md` matches the behavior.
- [x] `docs/PRD.md` goals and metrics are current.
- [x] `docs/SPECS.md` interfaces, errors and compatibility are current.
- [x] `docs/ROADMAP.md` marks what shipped.
- [ ] `docs/CHANGELOG.md` has a dated `[X.Y.Z]` section.
- [ ] `docs/DECISIONS.md` records decisions made since the last tag.
- [x] `seed doc --check --strict` passes for code docs and guides. (2026-12-14: 0 errors, 0 warnings.)
- [x] `AGENTS.md` workflow still matches the repository.
- [x] `RUNBOOK.md` still matches the deployed unit.

## 3. Version and compatibility

- [ ] `seed.toml` version (once it exists) equals the tag (`vX.Y.Z`).
- [ ] Breaking changes documented with a migration path
      (e.g. log format, config format v1→v2).
- [ ] Deprecations have a removal version.

## 4. Security and supply chain

- [ ] No secrets or credentials in the tree or history.
- [ ] Dependencies reviewed; lockfile updated intentionally.
- [ ] Threat model/security notes updated if the surface changed.
- [ ] Removing Caddy from the front only after external audit approval
      (gate M4) — cutting an usher release tag does not imply this.

## 5. Release

- [ ] Tag created from a reviewed, clean commit (prefer signed).
- [ ] Release notes generated from the changelog.
- [ ] Artifacts/checksums published where applicable.
- [ ] Rollback plan and owner documented.

## 6. After the tag

- [ ] Post-release smoke check (start with the README's example config).
- [ ] Close the milestone and update the roadmap.
- [ ] Open the next `Unreleased` section.
