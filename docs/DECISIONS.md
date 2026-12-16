# Decisions (ADRs)

Append one entry per decision. Do not rewrite history; supersede an entry with
a new one and link both.

## ADR-0001: Use Seed for this project

- Date: 2026-12-11 (retroactive record of the existing state)
- Status: accepted
- Context: usher already lives in Seed (`seed-apps/usher/src/main.sd` over
  `seed-libs/{io,http,proxy}`) and the product is a pure-Seed HTTP/proxy
  server, an alternative to nginx/Apache/Caddy ([PRD](PRD.md)).
- Decision: keep usher as a thin app over `seed-libs` libraries; no external
  crypto/protocol dependency on the critical path.
- Consequences: auditable and redistributable end to end; every new protocol
  (ACME, h2, QUIC) is in-house work in the libs.

## ADR-0002: Validated config with snapshot; reload never drops a connection

- Date: 2026-12-11 (retroactive record)
- Status: accepted
- Context: changing routes mid-connection would break keep-alive; applying
  an invalid config would take the service down.
- Decision: `publish()` only writes the snapshot with validated text; each
  connection loads the snapshot at start and serves by it until it closes;
  SIGHUP republishes, SIGTERM drains.
- Consequences: safe reload by construction; the cost is the snapshot file
  as the boundary between tasks (see SPECS §2).

## ADR-0003: Complete access log in logfmt (no sampling)

- Date: 2026-12-11
- Status: accepted
- Context: the current builder is JSON with per-field escaping; sampling
  successes would save CPU but destroy investigability — the market
  standard for origin access logs (nginx/Apache/Caddy) is 100% of
  requests, format varies.
- Decision: one logfmt line per request on stderr (fixed fields, value
  quoted only when it contains space/`=`/`"`), no sampling in any status
  class; volume control stays downstream (journald/collector).
- Consequences: the format switch is breaking for parsers of the old JSON
  (accepted, no commissioned version); `bytes_out` joins `ProxyResult`.

## ADR-0004: Reusable functionality is born as a lib in seed-libs

- Date: 2026-12-11
- Status: accepted
- Context: contractor decision on where each feature lives.
- Decision: reusable protocol/algorithm (ACME, zstd, brotli, h2, QUIC/h3,
  ML-KEM, ratelimit, ws, cache) becomes a new lib in `seed-libs` with its
  own suite; the app keeps loop, config syntax and admin surface.
- Consequences: every new lib enters the catalog with platforms from the
  executed set; avoids duplicated private code across apps.

## ADR-0005: Hybrid post-quantum is a fundamental requirement

- Date: 2026-12-11
- Status: accepted
- Context: harvest-now/decrypt-later makes pure X25519 insufficient for a
  long-lived public product.
- Decision: X25519+ML-KEM hybrid (FIPS 203) in the TLS handshake from the
  first public version, via an in-house `mlkem` lib consumed by `tls`.
  Signatures stay classical (ML-DSA out of scope).
- Consequences: a ~1.2KB larger ClientHello needs an interop gate; variable
  shares in the TLS server (today's layout assumes 32B).

## ADR-0006: HTTP/3 (QUIC) will be built, even though it is the most expensive item

- Date: 2026-12-11
- Status: accepted
- Context: the original roadmap marked h3 as "v1.1 or never" and the plan
  had recommended keeping Caddy only for h3 (split).
- Decision: build `quic`+`http3` in pure Seed as its own phase with its own
  interop gate; completeness of the web stack is part of the product
  proposal.
- Consequences: largest cost and surface of the project; nothing else
  depends on it to be valuable. Supersedes the split recommendation in
  PLANO-USHER.

## ADR-0007: API protection by market standards (JWT)

- Date: 2026-12-11
- Status: accepted
- Context: PRD P4 asks for API protection at the edge as a differentiator.
- Decision: caller authentication by JWT tokens (market standard),
  validated at the edge with the stack's own cryptography; CORS and rate
  limiting ship in the same edge package.
- Consequences: JWT verification (signature + time claims) becomes part of
  the `proxy`/support lib; algorithm choice (HS256 vs ES256/RS256) is
  recorded here when the phase takes it.

## ADR-0008: Open product (MIT) and management dashboard

- Date: 2026-12-11
- Status: accepted
- Context: the product goes to market as open source to drive adoption of
  the Seed language and future support/development contracts; a
  non-technical operator needs an alternative to editing config files.
- Decision: MIT license; visual dashboard served by usher itself, as a
  client of the local admin API (same fail-closed validation).
- Consequences: commits and releases follow the `seed new` project standard
  (docs/PRD/SPECS/ROADMAP/CHANGELOG/DECISIONS/RELEASE); product security is
  a condition of adoption — external audit is a prerequisite for removing
  Caddy (gate M4).

## ADR-0009: HTTP/3 serves one connection per task; the port is handed over, not shared

- Date: 2026-12-12
- Status: accepted
- Context: the usher needs a `listen_udp` edge (ADR-0006) in a subset
  where tasks cannot share mutable state, files cannot be aliased,
  bytes cannot cross spawn, spawn is limited to 6 arguments, a bare
  `close()`/move of a loop-owned file inside the accept loop is
  rejected, and a second stdlib UDP bind of the same port fails
  (SO_REUSEADDR is not honored by `net_udp_bind` despite the docs).
  A first design — one immortal task owning the socket — died on
  the second connection: nested `serve_conn` allocations accumulate
  in the task arena until the runtime aborts OOM.
- Decision: the accept loop receives the first datagram, closes its
  listener by fd, and spawns a per-connection task with the
  datagram string; the task binds the free port itself, serves one
  QUIC connection, then closes and leaves a `.udp-done` marker for
  the loop to rebind and accept the next first datagram. One
  connection at a time; a second client is dropped until the first
  ends.
- Consequences: arena stays bounded per connection (task dies with
  it); rebind gaps drop datagrams to ICMP unreachable (QUIC
  retransmission covers the usual case); removing the one-at-a-time
  limit needs a shareable connection holder that does not exist in
  the subset yet (same blocker as cross-connection limiter/health
  state, SPECS §10).

## ADR-0010: Large bodies are streamed through deferred descriptors; connection tasks use the dual-path allocator

- Date: 2026-12-14
- Status: accepted
- Context: a 20 GiB HTTP/3 acceptance stream exposed both whole-body
  buffering (pair kernel buffers / arena growth) and per-iteration arena
  leaks in long-lived connection tasks; the h3 path also needed the runtime
  to stop pinning dead bytes behind live survivors.
- Decision: for large known-length responses the proxy emits only the head
  and returns a `dup`'d upstream fd plus remaining length (`defer_fd`/
  `defer_remaining`); the h2/h3 pumps stream from that descriptor and
  re-emit any prefix bytes consumed by the head scan. The Seed runtime uses
  the dual-path allocator (size-class heap for explicitly released small
  blocks, scoped bump arena for temporaries and >4 KiB blocks) with the scope
  scan rewinding to the topmost live block and task arenas carving/returning
  segments. Exact `List[string]` ownership holds and transfer/adopt fixes
  were required by the heap path (seed-lang DECISIONS 2026-12-14).
- Consequences: response size is bounded by progress, not memory; h2/h3
  tasks remain flat across batches and the 20 GiB run passes md5-identical.
  Limits: blocks >4 KiB still use the arena, heap memory is recycled rather
  than returned to the OS, h3 remains single-active-connection/one-request
  with no 0-RTT/migration/DATAGRAM, and h3 throughput remains CPU-bound
  (~56 MiB/s in the comparative bench). Caddy retirement still waits on
  the external audit (gate M4).
