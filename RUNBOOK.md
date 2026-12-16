# Usher runbook

The usher (`src/main.sd`) is one process, one listener and one task per client
connection. It terminates TLS/h3 when configured, proxies to an upstream per
route, reloads its config on SIGHUP and drains on SIGTERM. Edge listeners bind
`0.0.0.0` by default (configured by `listen_addr` on v2 configs); the admin
listener is loopback-only. This is the operator's page; the design is in the
roadmap and in `seed-lang/docs/DECISIONS.md`.

## What runs

```
usher <port> <config> <snapshot> <ready-file>
```

- `<config>` is the file an operator edits.
- `<snapshot>` is written by the usher itself and is what each connection task
  reads when it starts: only validated text ever lands there.
- `<ready-file>` receives the bound port once the listener is up.
- Validate a config offline with `usher --check <config>` (prints `ok`,
  or the refusal reason on stderr with exit 1; it does not bind and also
  checks TLS/UDP certificate/key material like startup/publish does).
- `GET /metrics` on the admin port returns Prometheus-text counters
  (requests by status class, upstream errors, rate-limited, bytes out)
  accumulated in the shared sync page across all connections.
- The route table is `route <prefix> <host> <port>` lines, plus `max_body`.
  An invalid file is refused as a whole. `listen_addr <ipv4|ipv6>` (v2)
  selects the edge listener interface (`::` is dual-stack on Linux); changing
  it needs a restart like the ports.
- Access logs record the real peer address; `client=192.0.2.10` is the TCP/UDP
  client, not a fixed loopback value.

## Start and stop (systemd sketch)

```ini
[Unit]
Description=Seed usher
After=network-online.target

[Service]
ExecStart=/usr/local/bin/usher 8080 /etc/seed/usher.conf /run/seed/usher.snapshot /run/seed/usher.ready
ExecReload=/bin/kill -HUP $MAINPID
KillSignal=SIGTERM
TimeoutStopSec=30
LimitNOFILE=1048576
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

SIGTERM stops accepting and drains: connections in flight finish, then the
process exits (the runtime joins the connection tasks). `TimeoutStopSec` must
be larger than the slowest upstream call (5 s today, plus the handshake).

## Reload

1. Edit `<config>`.
2. `systemctl reload usher` (SIGHUP).
3. Read the log:
   - `usher: config published, routes=N` - the new file is live for **new**
     connections. Existing connections keep the routes they snapshotted at
     start.
   - `usher: config refused: line N: ...` - nothing changed; fix and repeat.

A reload never drops a connection. If the file is removed, the reload is
refused and the snapshot stays valid.

## Rollback

- Routes: restore the previous `<config>` and SIGHUP. The snapshot always holds
  the last accepted text.
- The whole usher: point DNS/the front proxy back at the previous listener
  (Caddy stays in front until gate M4; do not remove it without the external
  audit).
- A hung drain: `systemctl kill -s SIGKILL usher` after `TimeoutStopSec`; the
  upstream sockets die with the process.

## Observability (what exists today)

- Logs go to stderr (`usher: ...`), collected by journald.
- Access log: one logfmt line per request on stderr, 100% (no sampling),
  e.g. `ts_ms=… client=127.0.0.1 method=GET path=/api/x status=200 ms=1
  upstream=127.0.0.1:9001 bytes_out=121`. Errors carry `error="…"`.
- `GET /health` answers `ok` (reserved path, checked before routing).
- `GET /metrics` on the loopback admin port returns Prometheus-text
  counters (requests, status classes, upstream errors, rate-limited,
  bytes out) from the shared sync page.
- Useful alert shapes when it is: 5xx rate per route, `upstream_errors`
  growing, `status != "ok"` from health, a drain that outlives
  `TimeoutStopSec`.

## Incident drill (run before a canary)

1. Start the usher with a two-route config.
2. Open a keep-alive request stream (a client doing requests with a gap).
3. SIGHUP with a bad config: the stream must continue and the log must say
   refused.
4. SIGHUP with a valid change: new connections take the new route; the open
   stream keeps its answer.
5. SIGTERM during the stream: no new connections, the stream finishes, the
   process exits before `TimeoutStopSec`.
6. Record what the log said at each step.

`seed-bench/proxy/reload_test.sh` (`make proxy-reload-test`) automates steps
1-5 for the dev loop; the drill is the same sequence against the deployed unit.

## Capacity notes

Measured on `evolua` (8 vCPU i7-6700): TLS 1.3 keep-alive with the pure-Seed
client and server at 13,717 req/s for 10k requests (`seed-bench/tls/m1.json`);
AES-256-GCM records at about 512 MiB/s and X25519 at 0.46 ms per scalar
multiplication (`seed-bench/crypto/gates.json`). The usher is one process today;
the N-process `SO_REUSEPORT` model is proven in the load harness
(`seed-bench/crypto/load/supervisor.sh`) and is not wired into the usher yet.
