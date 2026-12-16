# Changelog

All notable changes to this project are recorded here.
The format is based on [Keep a Changelog](https://keepachangelog.com/) and
this project follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

Product documentation created to the `seed new` standard
([PRD](PRD.md), [SPECS](SPECS.md), [ROADMAP](ROADMAP.md),
[DECISIONS](DECISIONS.md)) from the existing code — no behavior change in
this round.

### Added

- HTTP/1.1 edge on loopback: epoll listener, one task per connection,
  keep-alive on both sides.
- Routing by longest prefix (segment boundary) to one `host:port` upstream
  per route.
- Fail-closed v1 text config (`version`/`route`/`max_body`): invalid file
  refused whole, validated snapshot per connection.
- Reload on `SIGHUP` without dropping connections; graceful drain on
  `SIGTERM`; `ready-file` with the effective port.
- Forwarding with hop-by-hop stripping (including `Connection` tokens),
  `X-Forwarded-For` always overwritten, `Content-Length` reframed, and
  gzip when the client accepts it (body ≥ 256B).
- Automated reload/drain drill (`make proxy-reload-test`) and an operations
  runbook with an example systemd unit.
- Config v2: upstream groups per prefix (`upstream` lines), global
  `lb ip_hash|first` selection, global `read_ms`; v1 configs keep working.
- Complete access log (see Changed) and a reserved `GET /health` endpoint.
- Static file serving: typed `static` routes in config v2, served by a
  generalized `http_serve_static` — binary bodies, MIME by extension,
  content-hash ETag/304, single-range 206/416, HEAD, directory index
  fallback, traversal refused.
- Header operations in config v2 (`req_header`/`resp_header` set/add/del),
  applied by the proxy before its safety filtering.
- New `ratelimit` lib (token bucket, injectable clock, bounded table)
  wired into usher config v2 (`rate`/`rate_route`): excess traffic gets
  429 + `Retry-After` (per-connection state — see SPECS §10).
- Health checks: passive ejection counters and lazy TCP-connect probes
  in the proxy (`health`/`health_probe` directives), health-aware
  selection, and in-request failover to the next upstream on connect
  failure (per-connection state).
- Response cache: new `httpcache` lib (bounded FIFO store, TTL from
  max-age/s-maxage/Expires, Vary secondary keys) wired into
  `proxy_serve_parsed` and the `cache` config directive; hits replay with
  `Age` + `X-Cache: HIT`, misses/bypasses marked likewise.
- New `zstd` lib: full RFC 8878 decoder (frames, Huffman literals with
  FSE-compressed weights, FSE sequences with repeat offsets) validated
  against the reference CLI corpus, plus a literals-only encoder
  (Huffman-coded literals, no match search yet). The proxy negotiates
  zstd/gzip by Accept-Encoding qvalues (zstd wins ties).
- New `brotli` lib: full RFC 7932 decoder (context modeling/maps, block
  types, simple/complex prefix codes, static dictionary with transforms)
  validated against a reference-CLI corpus (levels 1/5/11, text, random,
  zeros, pattern), plus a literals-only encoder (valid streams, never
  emits dictionary references; output decode-checked with the reference
  CLI and Node zlib). The proxy negotiates br/zstd/gzip by
  Accept-Encoding qvalues (brotli wins ties, then zstd).
- WebSocket: new `ws` lib (handshake validation, frame codec, epoll
  tunnel) and typed `ws` routes in config v2 with a raw splice after the
  101 (single attempt per request; see SPECS §4.7).
- Admin API + dashboard: `admin <port>` opens a loopback-only listener
  serving `GET /` (embedded dashboard page: routes, certificates,
  config editor), `GET /config` (JSON model, secrets never included),
  `GET /config/text`, `GET /certificates`, and fail-closed
  `POST /config` / `POST /reload` publishing through the same
  validation as file reloads (listener port changes refused).
- HTTP/2 server: new `http2` lib (RFC 7540 frames/settings/flow control,
  full HPACK decode incl. Huffman and dynamic table, raw-literal
  encoder) wired into the TLS listener via ALPN (`h2` now preferred
  over `http/1.1`). Streams translate to HTTP/1.1 over the existing
  loopback pair, so routing/proxy/statics/JWT/cache/health all apply
  over h2 (sequential stream processing; no push, no trailers, no
  WebSocket-over-h2 yet, no cleartext h2c). The tls server prefers
  `h2` in ALPN selection and exposes the negotiated protocol.
- HTTP/2 upstream client (Phase 7b): an `upstream` line may carry a
  fifth `h2` field (config v2) — the proxy then speaks prior-knowledge
  h2c to that upstream (single stream over a fresh connection per
  request, response capped at 1 MiB; verified against nghttpd,
  including a 100 KB body through the edge, and over TLS+h2 clients).
  Also: usher gained its `seed.toml` declaring the seed-libs
  dependencies (relative paths; builds still go through `seedc`
  against the sibling checkouts).
- ACME issuance: new `acme` lib (RFC 8555; ES256 JWS account/order flow,
  HTTP-01 challenge, CSR, certificate download; badNonce retry) and the
  `acme <domain> <email> <cert.pem> <key.pem> [directory]` config
  directive. An issuer task runs at startup and after accepted reloads
  (skipped while the cert is valid >30 days), publishes the key
  authorization under `<cert dir>/acme-challenge/` for the plain
  listener to serve at `/.well-known/acme-challenge/`, and writes the
  SEC1 key + PEM chain the TLS listener already re-reads per
  connection. Validated against a loopback fake ACME server (in-lib
  suite: full flow with signature verification) and end-to-end against
  a Python fake that fetched the challenge from usher and signed the
  driver's CSR (issued cert verifies, HTTPS works with it). Also:
  allocation-free constant-time tails in bignum (`bn_tail_ct`,
  `bn_submod_ct`, new `bn_square`) and hoisted scratch in the ECDSA
  scalar multiplication, bringing repeated signing/verification in
  spawned tasks under the task arena limit.
- TLS termination at the edge: `listen_tls <port> <cert.pem> <key.pem>`
  config directive (v2, at most once; EC P-256 cert, SEC1 or PKCS#8 key,
  validated at publish, re-read per connection; port fixed at startup —
  reloads changing it are refused). TLS 1.3 via the `tls` lib (one
  suite, x25519, ALPN http/1.1; no HRR/tickets/client certs/RSA/TLS 1.2
  server). Each TLS connection is pumped between the encrypted socket
  and a loopback pair running the ordinary plaintext task, so routing,
  statics and WebSocket all work over TLS. Also: `bignum` now reserves
  list capacity in `bn_zeros`, which brings `ecdsa_sign` (and therefore
  the TLS handshake) under the spawned-task arena limit.
- Post-quantum hybrid key exchange: new `mlkem` lib (FIPS 203 ML-KEM
  512/768/1024; validated byte-identical keygen and cross-decapsulation
  against OpenSSL 3.5) and X25519MLKEM768 (0x11EC) in the `tls` lib —
  the client offers hybrid + plain x25519 shares and the server prefers
  the hybrid when the client's share is usable, otherwise x25519. The
  hybrid handshake is verified against OpenSSL in both directions and
  through the edge (curl, `curl --http2`, s_client).
- Edge API protection: JWT bearer validation (HS256/ES256/RS256,
  alg-pinned, exp/nbf/iss/aud checks; `auth_jwt`/`auth_exempt` directives,
  401 + `WWW-Authenticate: Bearer` on failure) and CORS (preflight at the
  edge, actual-response headers, `cors_*` directives).
- HTTP/3 edge: `listen_udp <port> <cert.pem> <key.pem>` config directive
  (v2, at most once, port fixed at startup like `listen_tls`) serving
  QUIC v1 + HTTP/3 from the new `quic` connection driver and `http3`
  endpoint libs (packet spaces, ACK/loss/PTO, NewReno, stream
  reassembly, QPACK). Requests translate to HTTP/1.1 through the
  ordinary `serve_conn`, so routing/proxy/statics/JWT/cache/health
  apply over h3. One connection at a time (per-connection task owns
  the port; see SPECS §4.10 for the hand-off and foundation limits).
  Interop verified with `curl --http3` (ngtcp2/nghttp3): handshake
  (X25519MLKEM768), GET/POST/HEAD through the edge, plus the
  SHA-384 packet-key derivation fix (32-byte key/hp) and full frame
  walker that interop exposed. Retry address validation is on by
  default at the edge (connection-bound token, gated handshake
  sends, `retry_source_connection_id` transport parameter);
  `openssl s_client -quic` traces the same exchange cleanly.

- Large-response streaming and runtime reclamation: h2/h3 responses with a
  known large `Content-Length` defer the upstream descriptor and stream it
  without buffering the whole body; the scope scan rewinds to the topmost
  live block and the runtime dual-path allocator (size-class heap for
  released blocks ≤4 KiB + bump arena for temporaries/larger blocks) keeps
  long-lived connection tasks flat. Comparative benchmark recorded in
  `seed-bench/http/compare/RESULTS.md` (usher h1 232.6k req/s, h1
  4554–5297 MiB/s large-body, h2 55.2k req/s, h2 439 MB/s over TLS, h3
  233–235 MiB/s on the reference host; raw run `results16.txt`).

### Changed

- Edge gaps closed: `listen_addr` accepts IPv6 literals (`::`, `::1`, ...)
  across the plain, TLS and HTTP/3 listeners and `io_peer_ip` formats IPv4
  and IPv6 peers; HTTP/3 now supports multiple concurrent connections via
  an accept-loop loopback relay with UDP-GSO batching preserved; QUIC
  datagram size is derived from the kernel path MTU (`IP_MTU`/`IPV6_MTU`)
  per connected peer (capped at 1452, floor 1200) instead of assuming a
  1500-byte path. Verified h1/h2/h3 over `[::1]` and IPv4-mapped dual-stack,
  parallel h3 downloads to distinct connections (two concurrent 256 MiB
  downloads each ~220–240 MB/s, md5-identical), and single-stream 256 MiB
  h3 at ~233 MB/s with the relay.

- Review-fix round: HTTP/3 sequential requests now clear the endpoint's
  pending request state (headers, trailers, body) after each translation,
  refuse a second concurrent pending request instead of merging it, re-poll
  QPACK-blocked header sections on all streams when encoder bytes arrive,
  and cap sequential requests per connection at 256 so unpruned
  QUIC/HTTP-3 stream tables stay bounded. Server-initiated 1-RTT key
  updates are re-enabled (1 MiB sent / 60 s idle): the interop failure was
  the derivation label (`quic ku`, not `quic ap traffic`) plus
  header-protection keys being regenerated on key update; HP keys are now
  fixed across generations per RFC 9001 §6.1. Upstream keep-alive reuse is
  actually active (the unconditional close before routing was removed),
  with an idle liveness probe and one quiet retry for stale idempotent
  requests; health reset preserves in-flight counters; shared health/lock
  fast paths and separate rate-limit/metrics locking remove the per-request
  global lock from hot paths; `--check` runs the full publish validation
  (certificate/key material included). Tests added for the `quic ku`
  vector, cleared HTTP/3 pending state, and in-flight preservation on
  health reset. Still deferred: cross-connection upstream pooling and
  shared response cache, upstream TLS, concurrent HTTP/2 streams,
  TLS 1.2/RSA/SNI/mTLS and ACME beyond HTTP-01, streaming statics above
  the 1 MiB beneath-reader cap, and active DPLPMTUD probing.
- Competitive-parity round: shared sync-page state across connections
  (rate-limit buckets in `ratelimit` via `ratelimit_shared_take` with a
  separate page lock, health ejections/probes and round-robin/least-conn
  selection in `proxy`, lock-free atomic metrics counters), upstream
  connection reuse across keep-alive requests on one client connection,
  DNS and IPv6 upstream connects (`usher_connect_upstream` via
  `seed-libs/net` system resolvers, also used by health probes),
  `round_robin`/`least_conn` directives, a Prometheus-text `GET /metrics`
  on the admin port, and `usher --check <config>` for offline validation.
  GHASH via PCLMUL was measured at 114 ns/block against the table fold's
  49 ns/block and was not adopted.
- Edge listening: IPv4 non-loopback listening is now the default (`0.0.0.0`)
  for the plain HTTP, TLS and HTTP/3 listeners, with a v2 `listen_addr <ipv4>`
  directive to pin a specific interface (e.g. `127.0.0.1` behind a front
  proxy); changing it requires a restart. The admin listener stays loopback.
  Access logs, `X-Forwarded-For`, rate limits and `ip_hash` selection use the
  real peer IPv4 from `io_peer_ip` instead of a fixed `127.0.0.1`.

- Data path: h2 DATA frames are laid out once (header in the send buffer,
  body read directly behind it; no per-frame allocation or byte copy), TLS
  record payload copies use `io_bytes_copy`/`io_bytes_copy_inplace`, the
  proxy body copy uses a 256 KiB scratch buffer, and QUIC caches the
  header-protection round key, seals packets in place and reuses caller-owned
  tag scratch. The h2/h3 follow-up round streams h3 DATA headers and upstream
  payload straight into the QUIC send pool, batches sends with UDP GSO
  (`io_udp_send_gso`), uses 1452-byte loopback datagrams, encrypts stream
  payloads directly from the pool (`gcm_seal_split`), linearizes ACK/loss
  record processing, and tags ctx key/context caches with secret
  fingerprints. On the reference host h1 large-body reached 4554–5297 MiB/s
  (matching nginx/Apache, at the Python origin ceiling), h2 over TLS
  439 MB/s and h3 233–235 MiB/s (results16; h2 competitors also measured over
  TLS); `seed-libs` full suite is 90 pass / 0 fail / 0 skip.
- Tests: `http2_test` ref-argument calls now match `h2_write_frame`'s ref
  payload signature (including non-empty bodies) and `io_test` arms the
  second client descriptor in epoll so the no-allocation soak does not wait
  out epoll timeouts on every turn; `quic_test` covers UDP GSO batching and
  `crypto_test` covers split GCM sealing against the contiguous path.
- Access log: JSON builder replaced by one complete logfmt line per
  request (100%, no sampling), emitted by the usher main on stderr
  (ADR-0003, SPECS §4.4). The old JSON builder is removed.

## Release process

Before tagging, move the `Unreleased` entries into a dated
`## [X.Y.Z] - YYYY-MM-DD` section, bump `seed.toml` (when it exists), and
complete [RELEASE.md](RELEASE.md). Never tag with an empty or stale
changelog.
