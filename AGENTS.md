# AGENTS.md

This is the entry point for AI agents and LLMs working on this project.
Read it before changing code.

## 1. Language and libraries

This project is written in **Seed**.

- Seed language and compiler: <https://github.com/aerunti/seed-lang>
  - `docs/LANGUAGE.md` is the language contract.
  - `docs/TESTING.md` explains project tests, case tests and TAP output.
  - `BUILDING.md` explains the toolchain.
- Seed libraries: <https://github.com/aerunti/seed-libs>
  - `catalog.json` lists the packages; each package has `src/` and `tests/`.
- The sibling checkouts live two levels up from this directory
  (`../../seed-lang/docs/`, `../../seed-libs/`). Declare dependencies in
  `seed.toml`, then run `seed pkg resolve` and `seed pkg install` before
  using them. (The usher's `seed.toml` declares its seed-libs
  dependencies with relative paths; it still builds against the sibling
  checkouts directly with `seedc` — see README.)

Architecture rule (PRD §2.1, ADR-0004): anything reusable by other
projects is a **library in `seed-libs`** with its own test suite; this app
keeps only the loop, config syntax and admin surface.

## 2. Project documents

Keep these current; they are part of the deliverable, not optional notes.

- `README.md` — what the project is, quickstart, layout.
- `docs/PRD.md` — product requirements: vision, pillars, open decisions.
- `docs/SPECS.md` — technical specification: architecture, interfaces, errors.
- `docs/ROADMAP.md` — now / next / later and version targets.
- `docs/CHANGELOG.md` — user-visible changes, Keep a Changelog style.
- `docs/DECISIONS.md` — architecture decision records (append-only).
- `docs/DOCS.md` — code documentation standard and `seed doc` usage.
- `docs/RELEASE.md` — the pre-tag checklist.
- `RUNBOOK.md` — operations: systemd unit, reload, rollback, drill.

## 3. Before every commit

1. Add or update **unit tests** and **e2e tests** for the change.
2. Run the affected suites (`seed-libs/proxy/tests/proxy_test.sd`,
   `http` tests, `make proxy-reload-test`) and the lab gates for touched
   packages (`./lab.sh --mode libs <host>`; sync the host checkout first —
   the lab does not sync). All must pass. Do not commit red tests.
3. Update the documentation affected by the change: README, SPECS, PRD,
   ROADMAP, CHANGELOG, DECISIONS and this file when the workflow changes.
   Run `seed doc --check` after changing code docs or guides.
4. Never commit build artifacts, caches, generated binaries, secrets or
   local scratch files. Keep `seed.lock` in the commit when one exists.
5. One logical change per commit, with the *why* in the message.

Invariants that must not break:

- Invalid config is refused whole; the previous snapshot keeps serving.
- A reload never drops a connection in flight (snapshot per connection).
- Incoming `X-Forwarded-For` is never trusted; hop-by-hop headers are
  never forwarded.
- Access log is complete (no sampling) — see ADR-0003.

## 4. Tags and releases

Never create a tag unless all of these are true:

- the tree is clean and the test suites plus lab gates are green;
- `seed doc --check --strict` passes;
- `docs/CHANGELOG.md` has a dated section for the version;
- the version in `seed.toml` matches the tag (once the usher gets one);
- README, SPECS, PRD, ROADMAP and AGENTS are current;
- `docs/RELEASE.md` is complete;
- security, compatibility and migration notes are handled.

Tag a reviewed commit, never a dirty tree. Prefer a signed tag.

## 5. PRD rule

If `docs/PRD.md` is still a stub, ask the user for the product goals, users,
constraints and success metrics. If the user asks you to proceed, generate a
draft from the project structure, mark it `DRAFT - needs review`, and list the
open questions. Never present guesses as facts.

## 6. Style

- Small, direct functions; comments explain why, not what.
- Errors are explicit (`Result`/`Option`); resources are scope-owned.
- Tests are deterministic: no network beyond loopback fixtures, no clock
  ordering assumptions (inject the clock where timing is asserted).
