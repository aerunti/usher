# usher

> Status: early development — internal canary behind Caddy until gate M4.

Usher is a **pure-Seed** HTTP/proxy server (an alternative to nginx,
Apache and Caddy): terminates strict HTTP/1.1, routes by prefix to
upstreams, applies fail-closed config with reload that never drops a
connection, and drains on SIGTERM. The product source of truth is
[docs/PRD.md](docs/PRD.md); the technical contract is
[docs/SPECS.md](docs/SPECS.md).

License: **MIT** (open source — see PRD §3/§7).

## Quickstart

Usher has no `seed.toml` of its own yet: it builds directly with the
sibling `seed-lang` checkout's `seedc`, as the lab does:

```sh
# from the workspace root (/home/x/opt/seed)
cat > /tmp/usher.conf <<'EOF'
version 1
route / 127.0.0.1 19001
max_body 1048576
EOF
# listens on 0.0.0.0:<port> by default; add `listen_addr 127.0.0.1` or
# `listen_addr ::` on v2 configs to pick the edge interface family
python3 -m http.server 19001 --bind 127.0.0.1 >/dev/null 2>&1 &
SEED_ROOT=$PWD/seed-lang ./seed-lang/.build/seedc \
  seed-apps/usher/src/main.sd /tmp/usher
chmod +x /tmp/usher
/tmp/usher 18080 /tmp/usher.conf /tmp/usher.snapshot /tmp/usher.ready &
curl -s http://127.0.0.1:18080/ | head -3
kill %2 2>/dev/null; kill %1 2>/dev/null; true
```

`SIGHUP` republishes the config (an invalid one is refused whole, the
previous keeps serving); `SIGTERM` drains. Full operations:
`RUNBOOK.md` (repository root).

## Layout

```
src/main.sd      main loop: accept (epoll), signals, publish/drain
RUNBOOK.md       operations: systemd, reload, rollback, drill
docs/            PRD, specs, roadmap, changelog, decisions, release checklist
```

Reusable pieces live in `seed-libs` (`io`, `http`, `proxy`, `tls`, …) —
see PRD §2.1. This app is only the shell: loop, config and admin surface.

## Documentation

- [docs/PRD.md](docs/PRD.md) — product requirements
- [docs/SPECS.md](docs/SPECS.md) — technical specification
- [docs/ROADMAP.md](docs/ROADMAP.md) — roadmap and milestones
- [docs/CHANGELOG.md](docs/CHANGELOG.md) — changes by version
- [docs/DECISIONS.md](docs/DECISIONS.md) — architecture decisions (ADRs)
- [docs/DOCS.md](docs/DOCS.md) — code documentation standard
- [docs/RELEASE.md](docs/RELEASE.md) — pre-tag checklist

Agents must read [AGENTS.md](AGENTS.md) first.

## Tests

```sh
# proxy suite (routing, config, log, live loopback exchange)
(cd seed-libs && SEED_ROOT=$PWD/seed-libs SEED_LANG=$PWD/seed-lang \
  ../seed-lang/.build/seedc proxy/tests/proxy_test.sd /tmp/proxy_test && \
  chmod +x /tmp/proxy_test && /tmp/proxy_test)

# automated reload/drain drill
make proxy-reload-test
```

Platform gates for touched packages: `./lab.sh --mode libs <host>` (see
[SPECS §9](docs/SPECS.md)).

## License

MIT — anyone may use, audit, fix and redistribute.
