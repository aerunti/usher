# Technical Specification — usher

Product goals live in [PRD.md](PRD.md); this document describes *how* the
system works and must be updated before any tag. Items marked **planned**
do not exist in the code yet — do not treat them as a current contract.

## 1. Overview

Usher is a single edge process: it listens for plain HTTP/1.1 on the
configured `listen_addr` (IPv4 or IPv6, default `0.0.0.0`, all interfaces),
reads the published config, routes each request to one upstream and passes the
response back. It terminates TLS (TLS 1.3, ALPN h1.1/h2), speaks HTTP/2
and HTTP/3 (QUIC) at the edge, and issues certificates itself (ACME
HTTP-01) — no front proxy required. Multi-upstream load balancing with
health, static files, cache, modern compression (gzip/zstd/brotli),
WebSocket, JWT/CORS/rate limiting and hybrid post-quantum key exchange
are implemented on top of the same core (Phases 0–9 of
`PLANO-USHER.md`). Operational state that must outlive one connection —
rate-limit buckets, health ejections, round-robin/least-conn counters
and metrics — lives in one shared sync page owned by the process, not
in per-connection structs.

Components:

| Piece | Home | Role |
|---|---|---|
| Main loop | `seed-apps/usher/src/main.sd` | epoll accept, signalfd, publish/drain |
| Task per connection | `serve_conn` (main) | reads snapshot, repeats keep-alive requests |
| Routing and forwarding | `seed-libs/proxy` | prefix match, head rewrite, reframing, compression (br/zstd/gzip), JWT/CORS, cache, health (lib) |
| HTTP parser and limits | `seed-libs/http` | limited reads, strict parser, static serving |
| TLS 1.3 | `seed-libs/tls` (wired, Phase 1a) | termination at the edge (`listen_tls`), ALPN http/1.1 |
| ratelimit, ws, httpcache, zstd, brotli | libs in `seed-libs` (done) | rate limit, WebSocket, response cache, compression codecs |
| ACME, http2, quic, http3, mlkem | libs in `seed-libs` (done) | ACME issuance, HTTP/2, QUIC connection driver, HTTP/3 endpoint, ML-KEM hybrid — see PRD §2.1 and PLANO-USHER |

## 2. Architecture

Flow of one request today:

```text
client ──► loopback listener (main, epoll)
             │ accept → spawn serve_conn(sock, snapshot_path)
             ▼
serve_conn: loads the snapshot (proxy_config_load) ONCE per connection
             │ http_read_request_with_limits(head ≤ 65536, body ≤ max_body, 5 s)
             │ proxy_route_find (longest prefix, segment boundary)
             ▼
net_connect(host, route port)          ← reused across keep-alive requests
             │                            (closed on route change/keep_upstream=false)
             ▼
proxy_serve_parsed: proxy_request_head (hop-by-hop strip + Connection
  tokens, upstream Host, XFF overwritten with the client IP,
  CL/length reframed) ──► upstream ──► http_read_response_keep
             │ proxy_response_head (hop-by-hop out, delivered-body CL)
             │ compression (br/zstd/gzip by qvalue) when body ≥256B, no origin
             │ Content-Encoding, client accepts, result smaller
             ▼
client (keep-alive when stays_open on both sides; otherwise closes)
```

Configuration lifecycle (central invariant):

- `publish(config, snapshot)`: reads and validates the whole file; **only
  writes the snapshot when valid** (validated text is always re-parseable).
  Invalid → log `usher: config refused: ...` and the previous snapshot
  keeps serving.
- Each connection loads the snapshot **at connect time**; a reload midway
  does not change its routes.
- `SIGHUP` → publish again. `SIGTERM` → leaves the loop, removes the
  listener from epoll ("draining"), and the runtime joins the tasks before
  exiting.
- Startup without a valid config is fatal (`die`) — never serve a partial
  configuration.

## 3. Data model

Current types in `seed-libs/proxy/src/proxy.sd`:

- `ProxyRoute { prefix, host, port, kind, root, fails, window_start_ms,
  eject_until_ms, last_probe_ms }` — one upstream per entry (textual IPv4
  dotted quad; manual parse in `address_of`); `kind` is `proxy` or
  `static`; the last four fields carry per-route health state.
- `ProxyTable { routes: List[ProxyRoute] }` — insertion order; matching by
  the longest prefix that matches at a segment boundary.
- `ProxyConfig { version: int, table, max_body: int, valid: bool,
  error: string }` — `error` carries the line number; an invalid config
  returns `valid=false` with an empty table.
- `ProxyMetrics { requests, s2xx, s3xx, s4xx, s5xx, upstream_errors,
  total_ms }` — in-process counters; JSON builders exist, endpoints
  **planned** (metrics out of focus by current decision).
- `ProxyResult { status, error, keep_client, keep_upstream, bytes_out }` —
  outcome of one forward; `bytes_out` is the byte count handed to the
  client writer (0 on paths that never wrote).

Invariants: the on-disk snapshot is always validated text; no task reads a
mutable global (config travels as a file path + scalars); request/response
bodies are buffered whole in memory (bounded by `max_body`/http caps).

## 4. Interfaces

### 4.1 CLI and signals

`usher <port> <config> <snapshot> <ready-file>`

- `ready-file` receives the listener's effective port once it is up.
- `SIGHUP`: republishes the config. `SIGTERM`: stops accepting and drains.
- Operational diagnostics go to stderr (`usher: ...`), collected by journald.

### 4.2 Configuration format v1 (current)

Lines `directive args...`, `#` comments, spaces separate fields:

```text
version 1
route <prefix> <ipv4-host> <port>
max_body <bytes>          # optional, default 1048576
```

Fail-closed rules (any violation refuses the whole file): `version`
required, unique, =1; at least one route; unique prefix starting with `/`;
port 1..65535; positive unique `max_body`; unknown directive refused.
v2 (implemented): `listen_addr <ipv4|ipv6>` selects the interface for the
plain, TLS and UDP edge listeners (default `0.0.0.0`; strict IPv4 or IPv6
literal, at most once, fixed at startup — changing it on reload is refused
whole; `::` gives a dual-stack listener on Linux). The admin listener remains
`127.0.0.1` only. `upstream` lines add members to a
prefix group (exact duplicates refused), global
`lb ip_hash|first|round_robin|least_conn` (selection in `proxy_route_pick`;
round-robin ticket and least-conn in-flight counts live on the shared sync
page), global `read_ms` (default 5000). Upstream hosts may be IPv4 or IPv6
literals or DNS names (`usher_connect_upstream` via `seed-libs/net` system
resolvers). The HTTP/1.1 exchange reuses one upstream connection across
keep-alive requests on the same client connection (checked with a
nonblocking MSG_PEEK before reuse; a stale connection is retried once for
idempotent methods). An `upstream` line may carry a fifth `h2` field
(v2 only): that upstream speaks HTTP/2 prior-knowledge (h2c) instead of
HTTP/1.1; the h2 exchange is single-stream over a fresh connection per
request (GOAWAY at the end; never pooled or reused). Response bodies are
capped at 1 MiB and header blocks at 80 KiB, trailers and push are
unsupported, and a protocol failure after connect answers 502 with no
in-request retry to the next upstream (connect failures still fail over as
described under Health). There is no upstream TLS: h2c only, like the
HTTP/1.1 upstreams today.
Implemented in v2 today: upstream groups, `lb`, `read_ms`, `static`
routes, `req_header`/`resp_header` ops (`set|add|del`, applied in
`proxy_serve_parsed` before the head builders run, so hop-by-hop
filtering, the XFF overwrite and Content-Length reframing still win over
ops) and rate rules (`rate` global, `rate_route` per matched route
prefix; excess gets 429 + `Retry-After`).
Health (implemented): `health <max_fails> <window_ms> <timeout_ms>` sets
passive ejection counters per route; ejected routes are skipped by
selection (least-sick when all are ejected); a connect failure records
and retries the next upstream within the same request;
`health_probe <interval_ms>` enables lazy TCP-connect probes (250 ms
deadline) of expired ejections before picking.
Auth/CORS (implemented, §4.6): `auth_jwt`/`auth_exempt` and the `cors_*`
directives. Still planned: per-route timeouts. Cache is
implemented (§4.8). Reading v1 remains mandatory after v2.

TLS (implemented at the edge): `listen_tls <port> <cert.pem> <key.pem>`
(v2 only, at most once) opens a second listener on the given port with
one EC P-256 certificate (PEM cert + SEC1 or PKCS#8 key; parsed at
publish time — an unreadable/invalid pair refuses the whole config,
unless `acme` below is configured to issue it — and re-read per
connection, so rotating the files needs no reload).
ACME (implemented): `acme <domain> <email> <cert.pem> <key.pem>
[directory_url]` (v2 only, at most once; plain DNS name — wildcards
refused, HTTP-01 only). At startup and after each accepted reload a
task in the `acme` lib (RFC 8555, ES256 JWS, EC P-256 account key)
issues/renews the certificate unless the existing one is valid for
more than 30 days; the key authorization is written to
`<cert dir>/acme-challenge/<token>` and served by the plain listener
at `/.well-known/acme-challenge/<token>` while issuance runs. The
operator must make the plain port reachable as port 80 for the
issuer's HTTP-01 fetch. Failures leave previous files untouched and
are logged; there is no renewal scheduler beyond startup/reload
checks. The directory URL defaults to Let's Encrypt production; the
optional fifth field overrides it (staging or a loopback fake).
The listener port is fixed at startup: a reload that changes
`listen_tls` (or `listen_udp`, §4.10, or `admin`) is refused whole
(restart to move it). Material for either listener is validated at
publish time. Termination reuses
`seed-libs/tls`: TLS 1.3 only (one suite,
TLS_AES_256_GCM_SHA384, X25519MLKEM768 hybrid key share preferred
with plain x25519 fallback — share layout is the ML-KEM part first
(client `pk‖x25519pub`, server `ct‖x25519pub`; 1216/1120 bytes) and
the combined secret is `mlkem_ss‖x25519_ss` — ECDSA P-256
CertificateVerify), ALPN `http/1.1` or `h2` (§4.9). Inherited `tls` limitations are
not solved here: no HelloRetryRequest, no tickets/0-RTT, no client
certificates, no RSA certificates, no TLS 1.2 server. A mismatched
cert/key pair parses but fails clientside CertificateVerify checking.
Each TLS connection is handshaken and pumped (epoll, nonblocking
`tls_read_now`/`tls_write_now`) between the encrypted socket and one
end of a loopback pair whose other end runs the ordinary plaintext
connection task — routing, proxying, statics and the websocket tunnel
all work over TLS unchanged. Verified with curl and openssl s_client
(TLS 1.3, ALPN http/1.1; TLS 1.2 refused) on Linux, and the hybrid
group against OpenSSL 3.5 in both directions (our client and server
each complete — and actually decrypt — with `X25519MLKEM768`, plain
x25519 still answers); on macOS arm64 the
lib suites pass but the usher binary itself is blocked by the
pre-existing `io` overlay issue in §10.

### 4.3 HTTP behavior

- Request: head ≤ 65536 B, body ≤ config `max_body`, read timeout 5000 ms.
  HTTP/1.0 and 1.1; 1.1 requires exactly one `Host`. Origin-form.
- Forwarding: hop-by-hop headers and those named in `Connection` are
  removed in both directions; incoming `X-Forwarded-For` is **discarded**
  and rewritten with the client IP; `Content-Length` is recomputed from
  the buffered body (a chunked-read body becomes CL upstream).
- Response: same in reverse; compression negotiated from
  `Accept-Encoding` qvalues when body ≥256B and the origin sent no
  `Content-Encoding`: brotli (`br`, own encoder, literals-only v1) wins
  ties, then zstd (own encoder, literals-only v1), then gzip; the
  compressed result is used only when smaller than the body, identity
  otherwise or when nothing is accepted.
- Static routes (`kind="static"`, v2 directive `static <prefix> <root>`):
  the route prefix is stripped and the remainder served from `root` by
  `http_serve_static` — GET/HEAD only (405 otherwise), MIME by extension,
  content-hash `ETag` with `If-None-Match` → 304, single-range support
  (206/416; multi-range ignored → 200), directory `index.html` fallback,
  parent segments/backslashes/NUL refused (400). A prefix is either static
  or proxied, never both (parse-time refusal). No `Last-Modified` (no mtime
  source in io yet); file size is bounded by the beneath-reader cap (413).

### 4.4 Access log (implemented)

One logfmt line per request, 100% (no sampling), on stderr:

```text
ts_ms=… client=… method=GET path=/… status=200 ms=… upstream=192.0.2.1:9000 bytes_out=… [error="…"]
```

`ts_ms` is epoch clock; `ms` is the monotonic duration of the forward;
`bytes_out` comes from `ProxyResult`. Values containing space/`=`/`"` are
quoted with escaping. Usher-generated errors (no route, unreachable
upstream) also log, with `status=502`.

### 4.5 Admin API + dashboard (implemented)

`admin <port>` (v2, at most once) opens a loopback-only listener
(127.0.0.1, like Caddy's local endpoint; the trust boundary is the
machine — remote-admin authentication is still PRD decision D-G,
open). Endpoints: `GET /` serves the dashboard page (inline HTML/JS,
no external assets: routes table, certificate state, config editor);
`GET /config` returns the current model as JSON (routes, tls/acme
paths, rate; the JWT key is never included, only `key_configured`);
`GET /config/text` returns the snapshot text verbatim;
`GET /certificates` reports the serving certificate's subject/SANs/
validity (or `present:false`) plus the ACME block; `POST /config`
publishes a whole new config text through the **same validation** as
file reloads (refused whole with 400 + reason, previous snapshot keeps
serving; listen_tls/listen_udp/admin port changes refused — restart required);
`POST /reload` republishes from the config file. A successful publish
from the API also triggers the ACME issuer via a marker file the
accept loop consumes (tasks may not spawn). `GET /health` answers on
the admin port too. Records are not retained in memory — the complete
access log streams to stderr/journal (see RUNBOOK).

### 4.6 JWT and CORS (implemented)

- `auth_jwt <alg> <key> [issuer|-] [audience|-]` (v2): HS256 shared
  secret, ES256 uncompressed-point hex, RS256 RSAPublicKey DER hex.
  `proxy_jwt_validate` pins the alg (header must equal config), verifies
  the signature (HMAC / ECDSA-P256 / RSA PKCS#1), requires a future
  `exp`, honors `nbf`, and checks `iss`/`aud` when configured (`aud` as
  string or array member). Zero leeway.
- A Bearer token is required on routed paths except `auth_exempt`
  prefixes and `GET /health`; failure → 401 + `WWW-Authenticate: Bearer`,
  logged as `error=unauthorized` (the failure reason is not leaked).
  Rate limiting runs first (cheap shed before signature CPU).
- CORS: `cors_origin` repeatable (exact origin or `*`), `cors_methods`,
  `cors_headers`, `cors_credentials`, `cors_max_age`. Preflight
  (OPTIONS + Origin + Access-Control-Request-Method) is answered at the
  edge with 204 — CORS headers only for allowed origins. Actual
  responses gain `Access-Control-Allow-Origin` (+ credentials/Vary) from
  `proxy_serve_parsed` when the origin is allowed.

### 4.7 WebSocket (implemented)

- `ws <prefix> <host> <port>` (v2) marks a route group as WebSocket; a
  prefix is exactly one of static/proxy/ws (parse-time refusal).
- Handshake validation and the frame codec live in the reusable `ws` lib
  (`ws_handshake_ok`, `ws_accept_key`, `ws_encode_frame`/`ws_decode_frame`
  with masking and control-frame rules, RFC 6455 accept vector covered by
  `ws_test`).
- On a ws route the usher validates the opening handshake (400 otherwise,
  body must be empty), forwards it through the normal request-head
  filtering plus `Upgrade`/`Connection` re-added, verifies the upstream
  101 + `Sec-WebSocket-Accept`, answers 101 to the client, then splices
  both sockets raw (`ws_tunnel`, epoll-driven). Auth and rate limiting
  apply before the handshake; browsers cannot set `Authorization` on a
  WebSocket — token-in-query is deliberately not supported in v1.
- Known limits: single attempt per ws request (no in-request failover to
  the next group member), no output queueing under backpressure in the
  tunnel, connect probe is TCP-level only.

### 4.8 Response cache (implemented)

`cache <capacity_bytes>` (v2, ≥65536, off when absent) enables the
reusable `httpcache` lib inside `proxy_serve_parsed`: GET-only, skips
requests with `Authorization` or request `Cache-Control: no-cache/no-store`
(bypass), key = method + Host + origin-form target. Store rules live in
the lib (200 only; max-age/s-maxage/Expires TTL; no-store/private/no-cache
and Set-Cookie refused; Vary honored, `Vary: *` refused; FIFO eviction by
bytes). Hits replay the stored status/headers/body with `Age` and
`X-Cache: HIT` and never touch the upstream; misses store then answer
with `X-Cache: MISS`, bypasses with `X-Cache: BYPASS`. No revalidation in
v1: entries live until their TTL, then are dropped on sight. State is per
connection (§10).

### 4.9 HTTP/2 (implemented, server only)

On a `listen_tls` listener the TLS server now prefers ALPN `h2` over
`http/1.1` (Phase 1a's selection widened; clients offering neither keep
HTTP/1.1 semantics). An `h2` connection is served by the new
`seed-libs/http2` lib directly on the TLS session: preface + SETTINGS
exchange, HEADERS/DATA with CONTINUATION assembly and padding/priority
stripping, full HPACK decode (dynamic table, Huffman, size updates
bounded by the advertised table size) and a raw-literal encoder,
SETTINGS/PING/WINDOW_UPDATE/GOAWAY/RST_STREAM handling, and
per-stream + per-connection flow control both ways (eager
replenishment on receive; stalled responses resume on WINDOW_UPDATE
while other streams keep buffering). Advertised limits: header table
4096, initial window 1MiB, max frame 64KiB, header list 1MiB, 100
concurrent streams (streams beyond that get REFUSED_STREAM; bodies
over `max_body` likewise). Streams are processed in END_STREAM order
through the same loopback-pair HTTP/1.1 translation as TLS pump
connections — routing, proxying, statics, JWT/CORS, cache and health
all apply unchanged; logs show the translated request. HEAD is
translated as GET with the body suppressed. Limitations: sequential
stream processing (no interleaved responses), no server push, no
trailers translation, no WebSocket over h2 yet (extended CONNECT is
post-7b), no cleartext h2c (prior knowledge or upgrade), HPACK header
strings must be valid UTF-8 (same boundary as HTTP/1.1 bodies).
The upstream h2c client is implemented as a single-stream exchange
(no multiplexing or pooling; see §4.8/upstream notes above).

### 4.10 HTTP/3 (implemented, multiple connections and requests per connection)

`listen_udp <port> <cert.pem> <key.pem>` (v2 only, at most once,
same certificate rules and `listen_addr` binding as `listen_tls`) opens
the HTTP/3 edge: QUIC v1 with TLS 1.3 (ALPN `h3` is the only offer; X25519MLKEM768 hybrid
preferred — the same `tls` QUIC mode as TCP), served by the
`seed-libs/quic` connection driver (`quic_conn_feed`/
`quic_conn_send`: packet spaces, ACK/loss/PTO, NewReno congestion,
stream reassembly, flow control) under the `seed-libs/http3`
endpoint (QPACK included). The usher demands Retry on every new
connection (stateful per-connection token; handshake sends are
gated until a valid token arrives, and the server transport
parameters then carry `retry_source_connection_id`). Interop gate:
`curl --http3` (ngtcp2/nghttp3) and `openssl s_client -quic` both
complete the Retry exchange, handshake, settings, request and
response against usher itself (12/12 sequential GET/POST smokes).

Wiring: the accept loop keeps the public UDP listener open and routes
datagrams by peer address to per-connection tasks over connected
loopback relay sockets (the loop forwards task batches to the public
peer with UDP GSO); multiple connections run concurrently and one
connection carries sequential requests (reset after each ACKed
response, guarded by the finished stream id). Requests are translated to HTTP/1.1
onto a loopback pair and run through the ordinary `serve_conn`
sequentially in the conn task — routing, proxying, statics,
JWT/CORS, cache and health apply unchanged; the access log shows
the translated request. Response field names are lowercased on the
way out (RFC 9114 §4.1.2; nghttp3 refuses mixed case). HEAD is
translated as GET with the body suppressed, as in §4.9. Per-
connection tasks also bound the task arena: a single long-lived
owner task accumulates nested `serve_conn` allocations until the
runtime aborts OOM (measured on the second connection). The QUIC
hot paths therefore avoid per-packet rebuilds (memoized packet
keys and GCM contexts, caller-owned AES tables, seal-into-tail
scratch, compacting endpoint/spool pools with drain
backpressure, throttled loss sweeps, mark-and-compact ACK
removal), and the connection ends proactively once the response
is fully ACKed rather than burning arena on tail CLOSE/idle
polling. Verified end-to-end (2026-12-12): a 262144-byte HTTP/3
response through the edge arrives intact (curl exit 0, md5
match) and the server survives immediate sequential
connections afterwards (two consecutive big+GET+POST rounds,
zero OOM). The remaining arena costs were structural, not
traffic-proportional: dummy whole-struct copies on the take/
ready paths (a full `QuicConn` copy per call), non-atomic h3
frame appends (orphan DATA headers on retry corrupted bodies
past ~80 KiB), segment-table rebuilds per STREAM packet, and
per-datagram socket allocations — all removed (in-place table
updates, atomic frame appends, caller-owned GCM keystream and
packet-key scratch, MAX_DATA/MAX_STREAM_DATA window
replenishment in the driver, and a connected-UDP task socket
using zero-allocation `io_read_into`/`io_write_from`).

Response bodies no longer pass through the pair socket: for a
large `Content-Length` response the proxy writes only the head and
hands back a `dup` of the upstream descriptor plus the remaining
byte count (`proxy_serve_parsed_h2`'s `defer_remaining`/`defer_fd`
out parameters, seed-libs `fee4161`). The h3 pump reads that
descriptor in 16 KiB chunks, so neither the pair's kernel buffers
nor a whole-body buffer bounds the response size. The transfer is
bounded by lack of progress (120 s with no bytes sent), not by an
iteration count: the previous 200k-chunk guard would have died at
3.2 GiB on the way to 20 GiB.

The task arena used to die at ~1.1 MiB; two runtime defects fixed
in seed-lang (`29bcc8d`, `c4c3239`) removed the leak: a returned
bytes descriptor and a materialised slice descriptor were never
dead-marked, so a dead 16-byte block sat at the top of every loop
iteration and blocked the scope scan's rewind. A third growth was
not the runtime but the QUIC space itself: `acked_ms_hist` kept
the send time of every ACKed packet, and each backing-array growth
stranded the old array in the arena (doubling steps at
8/16/32/64 MiB). It is now a fixed 4096-entry window pruned to
2048 (seed-libs `23d3c0d`), with persistent-congestion detection
reporting "not persistent" when the window was truncated. The
arena stays flat at ~3.7 MB for the whole transfer (scope-scan
rewind `6015715`, aggregate/local-unsafe/loop marks `876ab6c`).

The head scan can also consume the first body bytes when a fast
origin coalesces head and body into one read; those bytes are
re-emitted on the client leg and counted in `defer_prefix`, so the
deferred pump drains the pair prefix before reading the upstream
descriptor (seed-libs `06372b9`, covered by `deferred_case`).

Verified 2026-12-13: 1 MiB through 4 GiB arrive md5-identical
through the edge with zero OOM. The 20 GiB acceptance run passes
too: md5-identical, curl exit 0, 509 s (~42 MB/s), and the task
arena ends at 5.88 MB (the 8 MiB cap). The last arena growth was
the loss sweep allocating three lists every 25 ms (~192 KiB/GiB);
the lists are now reused in place (seed-libs `cc18f8c`).

Throughput: pacing is burst-window lite (one window of new data
per RTT-min window, ACKs/probes exempt — no per-packet timer) and
sends are not coalesced beyond the driver's packet walk. The RTT
is measured in whole milliseconds, so a loopback path samples
0 ms; that was treated as "no sample" and fell back to a 25 ms
window, which capped every bulk transfer near 5 MiB/s. A zero
rtt_min now means a real sub-millisecond path and uses a 1 ms
window (a negative value still means "no sample"), with the burst
capped at 64 KiB so a larger cwnd is not released in one go
(seed-libs `d2b1836`). Measured 2026-12-13 on loopback:
41 MB/s for 1 GiB (3/3 runs), 42 MB/s for 2 GiB, and 42 MB/s
for the 20 GiB acceptance run (509 s), md5-identical.
Larger in-flight windows (256 KiB-1 MiB spool/cwnd) reached 60+
MB/s but stalled under loss; deterministic loss injection (UDP
proxy dropping datagrams server->client) later found the causes
(seed-libs `02e43d8`): a connection-flow-control accounting leak
on loss rewind (sendable stuck at 0 with everything acked), segment
retirement before hole declaration, segment-tail resend
amplification (now exact-size hole resend), and per-ACK arena
leaks (now caller-threaded scratch, in-place range reversal).
Spool is 128 KiB (two 64 KiB segments) and the cwnd cap 128 KiB:
the spool was raised from 64 KiB specifically so that a segment
waiting on its unacked tail frees room for the next one instead of
stalling the whole pipeline.

The next two ceilings, both removed the same day, were the pump:
the body pump read 16 KiB per iteration into 17 KB scratch buffers
(in flight pinned at ~17 KB) and every 64 KiB cycle paid ~410 us in
four interpreted byte-copy loops plus ~770 us of per-packet work.
The pump now reads 64 KiB chunks into a 128 KiB h3 out pool, and the
hot copies (h3_out_append, h3_take, spool queue, STREAM frame
payload) run through io_bytes_copy — one process_vm_readv against
our own pid, a kernel memcpy worth ~6x on 64 KiB (seed-libs
`a71b375`).

All driver timers are microseconds on the monotonic clock
(seed-libs `6b1431e`): sent times, RTT, loss, PTO and congestion
recovery; the wall clock is gone from the QUIC path. Measured
loopback RTT is 181 us (it sampled 0 ms before), and a tail loss
now meets a 1 ms time-threshold floor instead of 5 ms.

Two tail defects were found by level-by-level testing. (1) The
120 s idle teardown fired while bytes were still owed; teardown now
waits while the response is owed (hard cap 300 s). (2) The real
cause of the 20 GiB shortfall was not a QUIC defect at all:
`usher_udp_stream_body` carried its own copy of `last_recv_ms`,
while the connection loop — suspended inside the pump for the whole
body — uses that timestamp for its idle teardown. After any body
longer than the idle window the loop resumed against a timestamp
from before the body started, declared an instant idle, and closed
the socket while the endpoint still held the tail; the client then
got ICMP port-unreachable (`recvmmsg errno=111`) and aborted. The
pump now updates the caller's timestamp. PTO probes also carry
retransmitted data instead of only a PING (seed-libs `24f54d0`,
RFC 9002 §6.2.4).

Measured 2026-12-14 on loopback: **the 20 GiB acceptance run
passes — md5-identical (`5e70035661e8bdb0b595c0d513c013a7`), curl
exit 0, 354 s (~61 MB/s)**. 8 GiB in 140 s, 1 GiB in 18 s, zero
OOM. The loss matrix is green: 9% burst (20 of every 220 datagrams
dropped) in 13 s, 1% random in 26 s, 5% random in 73 s, all
md5-identical — the burst case previously timed out at 900 s.
The last throughput enabler was the spool at 128 KiB (two segments)
so one stuck, unacknowledged segment cannot pin the whole window. The h3 path is 15x the 3.7 MB/s
of the morning of 2026-12-13, and the remaining ceiling is
per-packet framing/crypto/send work (~13 us/packet, 55 packets per
cycle).

Final 2026-12-15 optimization round (results16): HTTP/3 DATA frame
headers are written directly into the QUIC send pool and the payload
is read from the upstream descriptor into the same pool region
(`quic_conn_spool_reserve`/`commit`), eliding the endpoint pool and
drain-buffer copies. QUIC datagrams use 1452 bytes when the peer permits
(Ethernet MTU assumption; no PMTU probing yet), sends batch equal-sized datagrams through
`io_udp_send_gso` (`sendmsg` + `UDP_SEGMENT`, one syscall per 64 KiB
batch), and stream payloads are encrypted straight from the send pool
with `quic_protect_ctx_from` + `gcm_seal_split` (only the frame header
lives in the packet before sealing). ACK/loss record application is a
linear merge instead of a nested scan, flow-control checks are cached
per consumed offset, stream-slot lookups carry a hint, and the packet
loop skips secret/key/context work via fingerprinted markers in the
ctx tails. The 256 MiB h3 edge response stays md5-identical and runs at
233–235 MiB/s on the reference host (2.5x behind Caddy/nginx, down
from ~8x); h2 over TLS reaches 439 MB/s.

The HTTP/3 edge supports multiple concurrent connections: the accept loop
keeps the public UDP listener open and routes datagrams by peer address to
per-connection tasks over connected loopback relay sockets; each task sends
batched packets to the relay (2-byte segment-size framing) and the loop
forwards them to the public peer with UDP GSO, preserving batching. The
loopback relay task also queries the kernel path MTU (`IP_MTU`/`IPV6_MTU`)
per new peer and clamps its QUIC datagram budget to `path_mtu - IP/UDP
headers` (capped at 1452, floor 1200) instead of assuming a 1500-byte path;
there is no active DPLPMTUD probe beyond the kernel route MTU.

Limitations (foundation): sequential requests per connection are bounded
to 256 requests, with one outstanding delivered request in the endpoint at
a time; the pending request state (headers, trailers, body) is cleared
after each translation, and a second request arriving before the first is
drained is refused with `h3: request already pending` instead of merging
state; request (upload) bodies are still translated through the pair; no
0-RTT, migration/CID rotation (frames are validated and skipped), or
DATAGRAM; each connection is driven from one task with a 50 ms epoll
cadence and a 120 s idle timeout (300 s while a response is still owed).
Server-initiated 1-RTT key updates are enabled (1 MiB sent or 60 s idle,
RFC 9001 `quic ku` derivation); header-protection keys stay fixed across
generations as required by RFC 9001 §6.1. QPACK-blocked request header
sections are re-polled on every stream when encoder bytes arrive.

## 5. Error handling

| Situation | Behavior |
|---|---|
| Invalid/missing config at startup | process dies (`die`) — never serves partial |
| Invalid config on SIGHUP | refused; previous keeps serving; log with the error line |
| Unreadable snapshot on a connection | 503 empty body, connection closes |
| No route for the path | 502 empty body |
| Upstream unreachable at connect | 502 empty body |
| Forward read/write failure | 502 (body from `proxy_send_error` or the edge's `Bad Gateway`), connection closes; one quiet retry for a stale reused idempotent upstream request |
| Client read ends (idle keep-alive) | connection closes, no access-log line (no request happened) |
| http parse errors | request refused by the parser, never a panic |

`Result.Err` carries the message to the edge; fatal only at startup and on
infrastructure `die`s (e.g. `SO_REUSEADDR` — see RUNBOOK).

## 6. Security

- **Trust boundaries:** the client is untrusted (strict parser + caps);
  edge listeners bind `0.0.0.0` by default (like nginx), accept IPv4 or
  IPv6 `listen_addr` (including `::` dual-stack), and record the real peer
  IP for the access log, `X-Forwarded-For`, rate limits and `ip_hash`;
  `listen_addr 127.0.0.1` restricts the edge to loopback when a front proxy
  is used. The admin listener stays loopback-only. Direct
  exposure should terminate TLS (`listen_tls`) and keep caps/rate limits in
  place; plain HTTP is forwarded as-is.
- **Headers:** incoming XFF never trusted; hop-by-hop never forwarded;
  upstream Host comes from config, not the client.
- **Secrets:** none persisted today. With TLS/ACME: private key never
  logged, restrictive file permissions, session keys erased on
  reset/close (already done in `tls_wipe_keys`), core dumps off at launch
  (deploy hygiene, RUNBOOK).
- **Resources:** head/body/time caps; bodies buffered, bounded by
  `max_body`. Rate limit and cache table caps are Phases 2/5.
- Security audit of the stack: `AUDITORIA-RELATORIO.md` (workspace root).

## 7. Performance

- Measured on the reference host (`evolua`): end-to-end TLS 1.3 keep-alive
  in pure Seed ≈ 13,717 req/s (10k requests; `seed-bench/tls/m1.json`),
  AES-256-GCM ≈ 512 MiB/s, X25519 ≈ 0.46 ms per scalar multiplication.
- Current model: 1 process, 1 task per connection (cooperative blocking),
  upstream keep-alive reused per client connection (no cross-connection
  pool yet).
- Roadmap target: sustain 10k req/s on the reference host; re-measure per
  phase with the existing load harness (`make bench-load`).

### 7.1 Comparative benchmark (loopback, Podman containers, 2026-12-15)

Host: AMD Ryzen 9 5900X (24 threads), Linux 7.2.15, page-cached payloads;
nginx/Apache/Caddy run in host-network Podman containers, usher as a fresh
host process per group (`seed-bench/http/compare/bench.sh results16.txt`,
summary in `seed-bench/http/compare/RESULTS.md`; previous runs
`results15.txt`, `results14.txt`, `results13.txt`, `results12.txt` and
`results11.txt`). h2 is measured over TLS for all four servers (the product
h2 listener is TLS-only; competitors' h2c listeners were replaced by TLS
listeners for a like-for-like comparison).

| Metric | nginx | Apache | Caddy | usher |
|---|---:|---:|---:|---:|
| h1 req/s (wrk 4x50, 30 s x2) | 34.2k–35.4k | 33.3k–33.5k | 182.7k–184.8k | 232.1k–232.6k |
| h1 256 MiB file (MiB/s) | 4745–4819 | 4247–5339 | 2523–2626 | 4554–5297 |
| h2 req/s (h2load 300k, c50, TLS) | 33.0k | 31.8k | 84.7k | 55.2k |
| h2 4x256 MiB (h2load, TLS) | 992 MB/s | 1.13 GB/s | 585 MB/s | 439 MB/s |
| h3 256 MiB (curl --http3) | 573–595 MiB/s | n/a | 599–615 MiB/s | 233–235 MiB/s |

Reading: h1 request rate is the highest in this run and h1 large-body
throughput matches nginx/Apache (at the Python origin 19101 ceiling); h2
request rate is above nginx/Apache and behind Caddy; over matching TLS, h2
large-body is within 1.33x of Caddy and 2.3x of nginx (pure-Seed TLS/h2
single-stream); h3 is 2.5x behind Caddy/nginx (down from ~8x in results15),
CPU-bound on pure-Seed TLS/QUIC framing, crypto and send.

### 7.2 Runtime allocator and memory behavior

Usher runs on the Seed dual-path allocator (language DECISIONS 2026-12-14):
explicitly released blocks up to 4 KiB (strings, list/Buf/Map backings,
small descriptors) use the per-desk size-class heap; temporaries and larger
blocks stay in the bump arena reclaimed by the scope scan to the topmost
live block; string literals are static data descriptors. This is what makes
long-lived h2/h3 connection tasks flat: h1
keep-alive stays ~7–8 MB RSS, h2 50-connection batches stabilize ~100–120 MB
instead of growing per batch, and the 20 GiB h3 stream completes with a
bounded task arena (SPECS §4.10). Accepted limits: blocks >4 KiB remain on
the arena path, heap blocks are recycled rather than returned to the OS, and
`mem_live()` reports charged bytes + open files, not object counts.

## 8. Compatibility and migration

- Config: the `version` field governs the format; v2 reads v1, never the
  reverse.
- Log: the JSON→logfmt switch (§4.4) is *breaking* for parsers of the old
  builder — the JSON builder goes away with the change, no alias.
- HTTP: error behaviors (usher's empty-body 502 vs proxy's
  `{"error":...}` body) are documented in §5; unifying them is backlog,
  not a silent change.

## 9. Test strategy

- `seed-libs/proxy/tests/proxy_test.sd`: routes/header ops/fail-closed
  config/metrics/log over real loopback (includes a live exchange).
- `seed-libs/http/tests/`: parser, limits, fuzz (`make http-fuzz`).
- `seed-bench/proxy/reload_test.sh` (`make proxy-reload-test`): automated
  reload/drain drill from the RUNBOOK.
- New libs are born with their own suite + differential against a
  reference (openssl/zstd/brotli/curl — per phase in PLANO-USHER).
- Platform gates: Linux local + lab (`./lab.sh --mode libs macmini macbook
  windows`) for touched packages, with manual checkout sync first (the
  lab does not sync).

## 10. Open questions

- [ ] PRD §9 decisions (ACME scope, certificate types, dashboard v1,
      admin API access) — the decided ones (build HTTP/3, brotli yes,
      JWT standard) are already incorporated above and in PLANO-USHER.
- [x] Upstream connection reuse across keep-alive requests on one client
      connection (per-connection lease in `usher_serve_loop`, closed when
      the route changes or the proxy reports `keep_upstream=false`; idle
      liveness probe plus one retry on a stale idempotent request).
      Cross-connection pooling still needs a supervisor-held connection
      table; upstream TLS/DNS/IPv6 via `usher_connect_upstream` in the
      app (DNS through `seed-libs/net` system resolvers).
- [x] Rate-limiter, health and metrics state are shared across
      connections: one sync page opened by main and passed as an integer
      address to connection tasks. Rate buckets use a separate page lock
      (byte 6272); health records use the page lock only on state changes
      (success fast path is lock-free) and preserve in-flight counters on
      reset; counters use 32-bit atomics with a carry into the high word
      for bytes-out. Cache state remains per connection (§4.8) — bodies
      are task-arena objects and cannot live in the shared page; sharing
      them waits on a supervisor task/channel design with bounded message
      sizes.
- [x] HTTP/3 serves multiple concurrent connections and sequential
      requests per connection, bounded to 256 requests per connection
      (§4.10). QUIC foundation limits (no 0-RTT/migration,
      burst-window-lite pacing, pair-buffered h1 translation) are listed
      in §4.10. The driver supports 1-RTT key-phase updates both ways
      (initiate + receive-rotate with previous-generation tolerance);
      the usher initiates at 1 MiB sent or 60 s idle and keeps fixed
      header-protection keys across generations.
- [x] Lab gates (`./lab.sh --mode libs`, 2026-12-14, isolated clones
      `--depth 1` from GitHub at seed-lang `f91f190` + seed-libs
      `be294fc`/`c68bd57`): Linux **90 pass / 0 fail** (the previously
      failing installed-HTTPS-consumer case was a stale test-driver
      setup missing the `io` copy — fixed `c68bd57`). macmini arm64
      (isolated clone, host checkout untouched): initially **51 pass /
      1 fail / 4 skip** with `io` SO_REUSEADDR failing; root-caused to
      a cascade bug in the seed-lang macOS-arm64 syscall trampoline
      (mapping Linux opt 2→Darwin 4 fell into the next check 4→0x1007;
      reorder fixed it, seed-lang `2cfdebb`) plus the missing
      REUSEPORT/SNDBUF/RCVBUF mappings on the x86-64 trampoline
      (`b644318`). Re-run: **52 pass / 0 fail / 4 skip**. macbook
      (isolated clone, x86-64 runner): **49 pass / 0 fail / 7 skip**;
      windows (own checkouts fast-forwarded): **39 pass / 0 fail /
      6 skip** (DLLs absent). All four hosts green. Previous run for
      reference:
      `./lab.sh --mode libs` at seed-libs `70b6c80`,
      run 2026-12-12 on isolated workspaces cloned from bundles —
      the hosts' own checkouts were left untouched, windows took a
      clean fast-forward): windows PASS (39 pass / 0 fail / 6
      skip). macmini arm64 50 pass / 2 fail / 4 skip — io
      (SO_REUSEADDR, pre-existing) and process (rc=142, the macOS
      capture family; both reproduce on pre-change commits).
      macbook x86_64 48 / 1 / 7 — term only (rc=139 segfault, same
      pre-existing family; improved from 45/4/7 in December).
      Linux (run-tests direct, no toolchain rebuild to avoid the
      in-tree compiler work): 89 pass / 1 fail — postgres_ffi
      (parallel work area, untouched here). A sortfield packaging
      cache-miss flake seen in two earlier runs passed on rerun.
      All remaining failures are pre-existing or in other lanes'
      work areas, none in the packages touched here.
- [ ] Unify error bodies (§5) — backlog, not a blocker.
- [ ] Platform-variant imports for usher (`io_macos` on macOS): the
      `seed.toml` now exists and declares the seed-libs dependencies,
      but `main.sd` still imports `io.sd` by path. **Usher is
      formally Linux-only until this closes** (explicit scope
      decision; the user deprioritized macOS binary support).
      Re-verified 2026-12-12 on macmini arm64 (isolated tree):
      the duplicate `poll` extern (`io_macos` vs `http_tls`) is
      still open — centralizing `poll` in the io package was
      tried and reverted (an io extern in io.sd makes every io
      consumer dynamically linked, and an io import in http_tls
      breaks its installed-package layout); the overlay gained
      `io_set_sock_buffers` parity meanwhile. The build then
      fails with "task function
      'serve_conn' / 'https_serve_routes_worker_with_timeouts'
      touches mutable global" — the macOS backend's epoll
      registration/signal tables are process globals, and the
      checker forbids tasks from touching mutable globals;
      closing this needs per-instance epoll state in io_macos or
      a checker change (compiler lane). Without the overlay
      (Linux `io.sd`, macos-arm64 target) `--check` passes but
      codegen aborts with "index out of bounds in List" (seedc
      bug, compiler lane). The lib suites run on macOS (arm64 +
      x86_64 runners); only the usher binary is Linux-only.
