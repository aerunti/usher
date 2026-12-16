# PRD — Usher: the in-house web server

**Status:** v1 draft, written for executive reading. Detailed technical
version of what remains to build: `PLANO-USHER.md` (workspace root).
Unfamiliar technical term? See the **Glossary** at the end — no term is
used without an explanation there.

> Language note: project documentation is kept in English (AGENTS.md,
> docs/DOCS.md).

---

## 1. The product in one sentence

**Usher** is the server standing at the front door of our web services: it
receives whoever arrives from outside, delivers pages and data securely,
distributes the work among the machines inside, and is **written entirely
in our own language (Seed)** — no third-party program involved in making
the core of the service work.

It exists to be an **in-house alternative to nginx, Apache and Caddy**,
the three most used web servers in the world. Not out of stubbornness:
whoever writes their own server controls security, cost and the product's
destiny — they can **audit the security, update and redistribute** as
needed, without depending on third parties or anyone's license.

## 2. Why it exists (the problem)

Every internet-facing service needs someone at the door doing four jobs
at once:

1. **Prove identity and encrypt the conversation** — the visitor must
   know they are talking to us, and nobody on the path may read or tamper
   with the traffic.
2. **Not fall over when traffic rises** — distribute work among several
   machines and divert around a sick one.
3. **Answer fast** — keep copies of what repeats and compress what travels.
4. **Be operable** — configure without mistakes, know what is happening,
   and fix a route without dropping whoever is being served.

Today we would have to hand all four jobs to Caddy (or nginx/Apache)
installed in front. They work well — but they are third-party black boxes
on the critical path, and the security certificate (HTTPS) depends on them.

## 3. Who it is for

**Whoever operates their own web services** — from ourselves (the public
test environment, the "canary") to any company or person who downloads
the project. Usher will be released as an **open-source project (MIT
license)** for market use: anyone may use, audit, fix and redistribute it.
External adoption is strategic — it brings visibility and users to the
Seed language and opens the path to **support and custom-development
contracts**. That, not closed-source licensing, is the business model.

## 4. What usher does, in business language

### 4.1 Serves securely

- **End-to-end encryption (HTTPS)** with a valid certificate — the browser
  padlock — **obtained and renewed automatically** (the Caddy model:
  declare the domain and the rest happens). Without this, "easy to use"
  does not exist.
- **Secrets protected against the future**: a fundamental requirement of
  this product. Standard post-quantum cryptography (ML-KEM, the official
  American NIST standard) enters the key exchange **combined with today's**
  (hybrid): if a quantum computer one day breaks today's cryptography,
  what was spoken with usher stays secret. In plain terms: today's
  conversation cannot be decrypted by
  tomorrow's technology.
- Malformed traffic and intrusion attempts are refused by contract —
  the doorman checks documents; he does not just open the door.

### 4.2 Does not fall over, and shares the work

- **Load balancing**: several machines serving together, work spread
  among them.
- **Health watching**: if a machine gets sick, usher notices by itself,
  takes it out of the queue, and puts it back when it recovers.
- **Abuse brake**: a speed limit per visitor — whoever knocks too fast
  gets a "come back later" (429), without taking the service down for
  everyone else.

### 4.3 Answers fast

- **Smart copy (cache)**: what does not change stays in the doorman's
  memory and is delivered without going to the machines inside.
- **Modern compression (zstd and brotli)**: content travels smaller —
  pages open faster, less bandwidth spent. The two formats the market
  uses today (zstd, the most efficient open standard; brotli, widely
  adopted by browsers), plus the classic gzip that already exists.

### 4.4 Talks to other systems (integration and APIs)

- Understands the protocols modern systems use to talk (the current
  versions of HTTP — 1.1, 2 and 3 — and the browser's real-time channel,
  WebSocket).
- **API support** as a differentiator: rules letting other systems
  (browsers included) call our services safely, using **market
  standards** — JWT tokens (the standard API pass), origin permission
  (CORS) and per-client limits.
- **Configurable through its own API**: like Caddy, usher can be
  reconfigured by local electronic calls (no hand-editing files), with
  the same mistake protection as the file: an invalid configuration is
  refused whole and the service carries on as it was.

### 4.5 Is easy to operate

- **Short, mistake-proof configuration**: a few readable lines; a mistake
  is refused on the spot, never drops the service.
- **Change without downtime**: adjust a route, it applies immediately —
  whoever is being served finishes undisturbed.
- **Complete record**: every served request is logged in full (who, what,
  how long it took) — no sampling, because the complete record is what an
  incident is investigated from. (Aggregated metrics come later; by
  current decision, the focus is the record.)
- **One piece**: a single program, no external cryptography or protocol
  dependencies — what runs is exactly what we audited.
- **Visual management dashboard**: a screen for non-technical operators
  to run the server without hand-editing files — see routes, machine
  health, certificates and records, and reconfigure through the admin API
  behind the panel. A direct differentiator for laypeople that none of
  the big three ships built-in the same way.

## 5. How it differs from the big three

| | **Usher (this product)** | **Caddy** | **nginx** | **Apache** |
|---|---|---|---|---|
| Who made it | Us, in Seed | External project/company (Go) | Community/company (C) | Apache Foundation (C) |
| Automatic HTTPS, free certificate | **Yes (central goal)** | Yes, its brand | No (manual) | No (manual) |
| Configurable via API | **Yes (goal)** | Yes | No (open version) | No |
| Visual panel for non-technicals | **Yes (differentiator)** | Not built-in | Not built-in | Not built-in |
| Wrong configuration | Refused whole, service stays up | Refused | Takes the service down | Takes the service down |
| Surface size | Closed and auditable | Moderate | Large | Enormous (decades of modules) |
| Our trump | Total sovereignty + new standards by design | Consecrated simplicity | Consecrated performance | Consecrated ecosystem |

In one sentence: from Caddy we take the simplicity; from nginx, the focus
on proxying; from Apache, nothing — we trade the endless module surface
for a closed one we can audit entirely (the security audit of the
cryptography has been done internally; external audit pending, see §8).

## 6. Where we stand today (honest summary)

The **whole product is built; the adoption gate is external**:

- **Works today:** strict HTTP/1.1, HTTP/2 and HTTP/3 at the edge
  (QUIC built in-house, interoperable with curl/ngtcp2/OpenSSL),
  automatic HTTPS (TLS 1.3 + ACME, EC P-256), hybrid post-quantum key
  exchange (X25519MLKEM768) from the first version, load balancing with
  health watching and failover, response cache, zstd/brotli/gzip,
  WebSocket (HTTP/1.1), JWT/CORS/rate limiting, fail-closed
  configuration via file or admin API with reloads that never drop a
  connection in flight, a complete access record of every request, and
  a management dashboard. A 20 GiB HTTP/3 response streams end-to-end
  md5-identical at ~55 MB/s on loopback, and the full 256 MiB matrix
  (9% burst, 1%/5% random loss) passes under injected loss.
- **What still limits it:** HTTP/3 is a foundation build — sequential
  requests on one connection are capped at 256, uploads are still
  translated through the h1 pair, and there is no 0-RTT or migration yet.
  HTTP/2 streams are processed sequentially. And per §8, usher stays
  **behind Caddy until the external security audit** — that gate, plus
  lab/release gates, is what remains, not the feature list.

The technical detail, item by item, is in `PLANO-USHER.md`; the
current contract and limits are in `SPECS.md`.

## 7. Product commitments

- **Open, current standards**, not favors: hybrid post-quantum
  cryptography is a requirement from the first public version, not an extra.
- **Security by design**: invalid configuration never takes the service
  down; the visitor's self-declared address is never trusted; secrets are
  erased from memory at the end of each use.
- **Reusable pieces become in-house libraries** (`seed-libs`): what serves
  other projects of the ecosystem is born as a tested library, not as code
  trapped inside usher.
- **Operational transparency**: complete record of every served request;
  nothing sampled where incidents are investigated.
- **No opaque dependency**: no external cryptography or protocol component
  on the critical path.
- **Complete stack, no shortcuts**: HTTP/3 (QUIC) will be built even
  though it is the most expensive part — it is the proof of completeness
  of our web stack.
- **Truly open code**: MIT license — anyone may audit security, fix,
  update and redistribute without asking a third party for permission.
  Project revenue comes from support and development contracts, not from
  license sales.

## 8. What the product is not

- It is not a replacement for the clients' own systems: usher is the
  doorman; the systems behind it belong to whoever operates them.
- It is not a cluster of machines working together: one installation is
  one program. (The visual management panel *is* part of the product —
  see §4.5.)
- It does not inherit Apache's endless module pile: closed scope on purpose.
- It stays **behind Caddy until the external security audit** — an
  already-agreed safety condition, not invented by this document.

## 9. Decisions we need from you

1. **Automatic certificate**: confirm the scope — usher obtains, stores
   and renews the free certificate by itself (the Let's Encrypt standard),
   which is the heart of "easy to configure".
2. **Certificate types**: only the modern EC (what we have today) or the
   classic RSA as well, with one more step of work?
3. **Visual panel (v1)**: which screens in the first version — routes and
   health, certificates, records, full configuration?
4. **Admin API**: who may use it — only from inside the machine itself,
   or also with a password/token to operate from outside?

## 10. Glossary (for laypeople)

- **HTTP / HTTPS**: the language of the web. The version with **S**
  (*secure*) is the encrypted conversation, with the browser padlock.
- **TLS**: the technology that makes the "S" in HTTPS — proves the
  server's identity and encrypts the conversation.
- **Digital certificate**: a website's public identity card, signed by a
  recognized authority. Without it, browsers distrust the site.
- **Let's Encrypt / ACME**: the non-profit issuing **free** certificates,
  and the automatic protocol to request and renew them. It removes the
  "upload the certificate by hand" chore.
- **Reverse proxy**: the doorman who receives the outside public and
  distributes it to the machines inside, hiding the internal structure.
- **Load balancing**: spreading work across several machines so none
  drowns alone.
- **Health check**: knocking on the inside machine's door from time to
  time to know it woke up; if not, taking it out of the queue until it
  returns.
- **Cache**: keeping a copy of what was asked for, to deliver fast
  without repeating the work.
- **Compression (gzip, zstd, brotli)**: packing content into a smaller
  parcel to travel faster. Zstd is the most efficient current open
  standard; brotli is Google's, widely adopted by browsers.
- **HTTP/2 and HTTP/3**: newer versions of the web language — faster and
  more capable (several conversations at once on one connection).
  HTTP/3 uses a new packet technology (QUIC), designed for mobile.
- **WebSocket**: a permanent two-way channel (chat, live scores) instead
  of request-and-response.
- **Header**: the label travelling with each request — who is calling,
  what they accept, how long they can wait.
- **CORS**: permission for a site of another origin to call our API from
  the browser, with an authorization label in the response.
- **Rate limit**: a speed limit per visitor — past the limit, they get
  "come back later" instead of taking the service down.
- **API**: the part of a system made for other systems to call (not for
  humans with browsers).
- **Admin API**: the way to reconfigure usher itself by electronic calls,
  without hand-editing files — Caddy has one, open-source nginx does not.
- **Dashboard**: the visual panel to operate usher without hand-editing
  files — routes, health, certificates and records in one place, made
  for non-technical operators.
- **JWT**: the market-standard way to identify who calls an API — a
  digitally signed pass the client presents on every call, with no
  password stored on the server.
- **Post-quantum cryptography / ML-KEM**: new mathematical protection
  (official American NIST standard, called ML-KEM) that a future quantum
  computer cannot break. It enters **combined** with today's
  (hybrid): it protects today against classical spies and tomorrow
  against the quantum one.
- **OCSP ("check whether the certificate was cancelled")**: a lookup
  service answering "is this identity card still valid, or was it
  revoked?". Out of this version: with certificates renewed
  automatically on short cycles, the risk window stays small without it.
- **IPv6 / non-loopback listening**: serving on all of the machine's
  addresses (including the new address format), not only internally for
  the machine to talk to itself — prerequisite for usher to serve the
  public with nobody in front. Implemented for IPv4 and IPv6
  (`listen_addr`, default `0.0.0.0`, `::` dual-stack on Linux).
- **Access log**: the record book of every served request (who, what,
  how long, what resulted). Here it is **complete, no sampling**.
- **Sampling**: recording only 1 in every N served requests, a common
  practice in *tracing tools*, **not** in access records — removed
  from this product by express decision.
- **FFI / external dependency**: a third-party library called from
  outside. The commitment is none on the critical path.

## 11. Technical annex

For implementers and auditors: item-by-item requirements, verified
current state and phase sequencing live in `PLANO-USHER.md` (workspace
root) and [SPECS.md](SPECS.md). Architecture decisions inherited from the
roadmap (`roadmap_web.md`): order TLS+HTTP/1.1 → proxy → HTTP/2 →
post-quantum, no FFI for crypto/protocols, target of ten thousand
requests per second on the reference server.
