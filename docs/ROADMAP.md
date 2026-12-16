# Roadmap — usher

The roadmap is directional; the [PRD](PRD.md) defines the product and the
[specs](SPECS.md) define the current contract. Detailed phase sequencing:
`PLANO-USHER.md` at the workspace root.

## Now

- [x] Complete logfmt access log (100%, no sampling) wired into `serve_conn`
      with `bytes_out` in `ProxyResult`; `GET /health` endpoint.
- [x] Phase 0: config v2 upstream groups + `ip_hash`/`round_robin`/
      `least_conn` selection on the shared sync page, per-connection
      upstream reuse across keep-alive requests, `read_ms`, and a
      Prometheus-text `/metrics` endpoint on the admin port. Remaining:
      cross-connection upstream pooling (supervisor-held table).

## Next

- [x] TLS termination over the `tls` lib: `listen_tls` config (EC P-256
      cert, TLS 1.3, ALPN http/1.1), pump + loopback pair serving the
      plaintext task unchanged. RSA certs, HRR/tickets and TLS 1.2
      server inherit the `tls` lib limitations (see SPECS §4.2).
- [x] `acme` lib: Let's Encrypt client (account, order, HTTP-01,
      finalize/download; renewal check at startup/reload) wired into
      usher via the `acme` directive — the PRD's "automatic HTTPS" path.
      TLS-ALPN-01 and DNS-01 remain open.
- [x] `mlkem` lib (FIPS 203, 512/768/1024) + X25519MLKEM768 hybrid in
      the TLS handshake: client offers hybrid + plain x25519 shares,
      server prefers the hybrid when usable; validated against
      OpenSSL 3.5 in both directions. HelloRetryRequest interaction is
      unchanged (still refused — see SPECS §10).
- [x] Generalized statics in `http` (binary, MIME, ETag/304, Range) and a
      `static` route in usher.
- [x] `ratelimit` lib (token bucket, injectable clock) + header set/add/del
      wired into usher config v2 (429 + Retry-After).
- [x] JWT (HS256/ES256/RS256, alg-pinned) + CORS (preflight + actual)
      at the edge (API protection, market standards).
- [x] Passive ejection + lazy TCP-connect probes and failover between
      upstreams (per-connection state — see SPECS §10).
- [x] `ws` lib (HTTP/1.1 WebSocket handshake + frame codec + tunnel)
      wired into marked routes.
- [x] `httpcache` lib + caching policy in the proxy (per-connection
      state, like the limiter).

## Later

- [x] `zstd` lib (RFC 8878 decoder complete; encoder literals-only v1)
      and compression negotiation in the proxy.
- [x] `brotli` lib (full RFC 7932 decoder incl. static dictionary;
      encoder literals-only v1) and `br` compression negotiation in the
      proxy (qvalues; brotli wins ties). Match-based encoder is later,
      behind the same API.
- [x] `http2` server lib (HPACK/frames/flow control), h2→h1.1 translation
      wired via ALPN on the TLS listener (sequential streams; no push).
- [x] Upstream h2 client (7b): `upstream <prefix> <host> <port> h2`
      (prior-knowledge h2c, single stream, fresh connection per
      request) via `http2_client_exchange`; verified against nghttpd
      and in-suite (proxy + http2).
- [ ] WebSocket over h2 (extended CONNECT, RFC 8441).
- [x] Management dashboard over the admin API: loopback `admin` port,
      JSON config/certificates endpoints, fail-closed POST publish,
      embedded dashboard page (routes, certificates, config editor).
- [x] `quic` + `http3` libs (QPACK): built even though it is the most
      expensive item — completeness of the web stack; own interop gate
      passed (`curl --http3` against usher, SPECS §4.10). Retry, 1-RTT key
      updates, loss recovery/pacing and the 20 GiB streaming acceptance are
      done; multiple concurrent connections and sequential requests per
      connection (bounded to 256) work; remaining before Caddy removal on
      h3: the external audit (gate M4) and the foundation limits in SPECS
      §10 (no 0-RTT/migration/DATAGRAM).

## Milestones

| Version | Scope | Status |
|---|---|---|
| 0.1.0 | Current skeleton: loopback h1.1 proxy, fail-closed config, reload/drain | done (base) |
| 0.2.0 | Complete logfmt + Phase 0 (config v2, LB, pool) | logfmt + LB selection done; pool + round-robin/least-conn next |
| 0.3.0 | TLS + ACME + hybrid post-quantum (ML-KEM) | done |
| 0.4.0 | Statics, headers, JWT/CORS, rate limit, health, WS, cache | done |
| 0.5.0 | zstd + brotli | done (encoders literals-only v1) |
| 0.6.0 | HTTP/2 server (+ dashboard over the admin API) | done |
| 1.0.0 | HTTP/3 (QUIC) at the edge + Caddy removal after external audit (gate M4) | h3 done and hardened (20 GiB acceptance); removal gated on M4 |

## Risks

- **HTTP/3/QUIC** is 3–5× the HTTP/2 work in code and opens new attack
  surface (UDP amplification, pre-auth parsing); mitigation: own phase
  with its own interop gate, nothing else depending on it.
- **ACME operations**: Let's Encrypt rate limits and challenge
  reachability (HTTP-01 needs the right public port) can delay the
  "declare the domain, it works" experience.
- **Hybrid post-quantum**: a ~1.2KB larger ClientHello breaks
  ill-behaved middleboxes; measure interop with curl/browsers before it
  becomes the default, even though it is a requirement.
- **Single-process ceiling**: 1 process today; 10k req/s is the roadmap
  target on the reference host — if per-phase measurement shows a lower
  ceiling, multi-process `SO_REUSEPORT` enters as a course correction,
  not a redesign.
- **Shared trees**: a parallel actor works in the same checkouts (libs
  and apps) — sync before blaming a lab failure on the code; the `io`
  (macmini) and `web→crawler` rename failures are already mapped as
  unrelated.
