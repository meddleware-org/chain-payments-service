# Security Audit — `chain-payments-service`

**Classification:** Internal security review (first pass, awaiting external review)
**Project:** chain-payments-service  (self-hosted crypto payment provider: merchant checkout sessions priced in GBP,
  ed25519-signed exact quotes from an agreed price median, on-chain verification of payments by digest over Sui gRPC-web, a
  single-writer worker, a signed webhook outbox, merchant API keys, PostgreSQL)
**Project type:** Rust service (+ container image + a real-chain test script)
**Template:** AUDIT_TEMPLATE.md (2026-11-01) + AUDIT_TEMPLATE_RUST.md (2026-10-08) + AUDIT_TEMPLATE_SUI_CLIENT.md (2026-10-08) +
  AUDIT_TEMPLATE_AUTH.md (2026-10-08) + AUDIT_TEMPLATE_DB.md (2026-10-25) + AUDIT_TEMPLATE_IMG.md (2026-10-08) +
  AUDIT_TEMPLATE_OPS.md (2026-10-08, `scripts/e2e-testnet.sh` only)
  - **Added 2026-11-26 (Part B documentation pass):** AUDIT_TEMPLATE_DOCS.md (2026-11-20); AUDIT_TEMPLATE_RFC.md (2026-11-19), ●: HTTP, JSON, timestamps, ed25519 and the webhook signature; AUDIT_TEMPLATE_IOP.md (2026-11-19), ●: the session API and
    webhooks as the contract, the dependencies; AUDIT_TEMPLATE_PRIV.md (2026-11-20), ●: what the service stores about a payer and logs; AUDIT_TEMPLATE_CONF.md (2026-11-26), ●: the environment and the URLs it holds.
**Deployment status:** *(Current, 2026-11-26: `v0.0.5` is released and pinned in `config/images.yaml` by digest `sha256:e952cda2…7933`; the text below is the 2026-11-17 state.)* Unreleased (no tag; `0.0.1` in `Cargo.toml`). The image `quay.io/meddleware-org/chain-payments-service`
  was not yet published: `config/images.yaml` digest `""`, so nothing ran in the cluster. The deployment is prepared in
  `post-bootstrap/chain-payments/` and the database and keys are provisioned (SOPS, 2026-11-16). Testnet: verified end to end
  2026-11-16 against the throwaway TEST merchant (`scripts/e2e-testnet.sh`).
**Review date:** 2026-11-17
**Reviewer:** Internal review
**Severity ceiling:** High — the service decides whether a payment counts, signs the quotes that set every price, and holds
  the keys merchants trust for webhooks. A verification flaw credits unpaid checkouts; a quoting flaw misprices every sale.
  Realised ceiling at this pass: **Medium** (F24, a paid transaction that is never submitted is never recognised, DEFERRED;
  F1 and F2 were Medium and are RESOLVED).
**Status:** first-pass baseline; Part B documentation pass 2026-11-26; F24 to F31 re-verified 2026-12-06 at 0.0.7 (F26 MITIGATED, F27 to F30 RESOLVED; open: DB-M9, OQ3 mainnet nodes, external review)

**Toolchain:** `rust-version = "1.94"` (MSRV job), stable in CI   **Edition:** 2024
**Crates published:** no (`publish = false`)
**Runtime:** tokio multi-thread; axum 0.8.9 (http1); reqwest 0.13.5 with rustls 0.23.46 (ring), `https_only` towards the full
  node and the price sources
**Sui SDK:** none: gRPC-web through `access-gate-gateway-core` 0.0.33 (the platform's one protobuf/gRPC implementation)
**Transport:** gRPC (`LedgerService/GetTransaction`); no JSON-RPC
**Networks:** testnet today; any network named in `methods.json` with an https `SUI_GRPC_<NETWORK>`
**On-chain packages consumed:** testnet `chain_payments` `0x5f67…bc14` (original-id = published-at, version 1) and merchant
  `0x29d6…63f8`, from `METHODS_FILE` (the workspace's `overlays/default/files/methods.json`); one field for both uses (F29)
**Auth role(s):** issuer of merchant API keys (opaque bearer); verifier of them; ed25519 signer of quotes and webhooks
**Identity provider:** none
**Token formats:** opaque `cpk_` + 48 hex (192 random bits), stored as SHA-256
**Signing / client credentials:** `quote.key`, `webhook.key` (32-byte seeds, Secret `chain-payments-keys`, mounted files,
  rotation by `k8s/scripts/new-chain-payments-secrets.sh keys --force`); `chain-payments-merchant-link-in-bio` (merchant #1's
  API key, shared with the `link-in-bio` namespace)
**Authorization model:** static: an API key names one merchant; a session id is a capability for its public endpoints
**Database:** PostgreSQL on the shared tier (namespace `database`), database `chain_payments`, schema `cp`
**Roles:** `chain_payments_migrate` (owner, DDL; migrate Job; `connection_limit=2`, `statement_timeout=60s`,
  `idle_in_transaction_session_timeout=60s`) · `chain_payments_app` (writer, DML on `cp` with `merchants` read-only; api and worker; the merchant-add Job runs as the owner;
  `connection_limit=18`, `statement_timeout=10s`, `idle_in_transaction_session_timeout=30s`) — `k8s/…/database/services.conf`
**Migrations:** sqlx `migrate!` embedded (`crates/store/migrations/0001_init.sql`, `0002_payment_claims.sql`), checksummed,
  applied under sqlx's advisory lock by the `migrate` CronJob template before the workloads roll (`apply.sh`)
**Data classes:**

- internal: merchants (name, webhook URL, enabled methods, key hash), sessions (amount, description, merchant metadata),
  quotes (with the price record), payments, webhooks;
- secret-adjacent: `api_key_hash`;
- personal: the payer's chain address on confirmed payments (public on-chain anyway), plus whatever a merchant puts in
  `metadata` (Link in Bio: its own checkout id only).

**Backups:** included in the shared tier's backup (platform); no restore drill of this database yet (pre-mainnet)
**Images:** `quay.io/meddleware-org/chain-payments-service` (not yet pushed; F31)
**Base images:** `docker.io/library/rust:1-slim@sha256:4df2ae8c…` (build) · `gcr.io/distroless/cc-debian13:nonroot@sha256:cb87acc5…` (runtime)
**Runtime user:** 65532 (distroless nonroot)   **Runtime FS:** read-only root; no writable mount
**Deployed by:** `post-bootstrap/chain-payments/overlays/default` (tag `0.0.1` until the digest exists; F31)
**Build args:** `VERSION`, `VENDOR`, `DESCRIPTION`, `SOURCE_URL`, `DOCUMENTATION_URL`, `IMAGE_URL` (labels only; none secret)
**CLI tools:** sui 1.81.0 (`e2e-testnet.sh`)   **Networks targetable:** testnet (chain id checked, F9)
**Key material:** the operator's active `sui` address (testnet, a few MIST); the public TEST quote key

---

## Executive summary

The service turns a merchant's GBP price into an exact coin quote, and a transaction digest into a "paid" checkout.
Payments are verified the right way:

- The verifier reads the transaction by digest and requires successful effects.
- It matches the event type against `<package>::chain_payments::Paid` in full after normalisation, never by suffix.
  This is the lesson of the gateway's forged-consume bug.
- It compares every quote field the event carries.
- A session is paid once, enforced by a unique index.

The quote message is byte-identical to the Move package's (shared vectors, all four messages and signatures). No quote is
issued without two agreeing price sources.

Webhooks:

- They use asymmetric ed25519 signatures over `<t>.<body>`, re-signed on every attempt, from an outbox written in the same
  transaction as the payment.
- Merchant API keys are 192-bit random and stored as SHA-256.
- SQL is parameterised throughout, and database TLS is `verify-full` only.

**This pass fixed inline (all with tests, 35 passing against PostgreSQL over TLS):**

- **F1 (Medium):** the payment record was keyed by digest alone. Anyone who read a `Paid` event could submit its digest
  against another quote of the same session first, get it rejected, and leave the real payment unrecognised. Claims are
  now `(digest, nonce)` and independent (migration 0002).
- **F2 (Medium):** an hour of full-node RPC errors rejected real payments permanently. Only a transaction that no node
  knows is now given up on.
- **F3:** the API's immediate check and the worker race on every submission, and the loser told the payer "rejected".
- **F4:** units and the subscription reference are now also verified.
- **F5:** a single price source was allowed by configuration.
- **F6:** requests had no time or concurrency bound.
- F7 to F11: `forbid(unsafe_code)`, `SECURITY.md`, the e2e script's chain-id preflight, the webhook-key rotation runbook,
  and the ADR drift.

**Closed since the first pass (re-verified 2026-12-06 at 0.0.7):** F24 (unsubmitted payments are found from their events), F25
(claim cap), F27 (per-process keys), F28 (`unapplied`), F29 (moot), F30 (vector drift check and negatives) and F31 (digest-pinned
deployment) are RESOLVED; F26 is MITIGATED (the maintainer accepted the shared api/worker writer role on 2026-12-06, with `merchants`
read-only to it).

**Still open:** DB-M9 (a dated restore drill of `chain_payments`, needs the node: FU-0027), OQ3's mainnet full nodes (FU-0058,
FU-0103) and the external review (FU-0018, ADR-0009). DB-M10 has a stated retention position (B.PRIV).

**Dispositions (34 findings, 2026-12-06):** RESOLVED 21 (F1–F11, F24, F25, F27–F34) · MITIGATED 2 (F17, F26) · ADJUDICATED 1 (F16) · DEFERRED 0 · Positive 10 (F12–F15, F18–F23).
**Counts by severity:** as at the first pass (Medium 3 · Low 15 · Info 3 · Positive 10) plus F32 to F34 (Low).

**Posture:** sound verification and signing core, careful configuration, and strict TLS and key handling. The remaining work
is mostly about payments the service never hears of (F24, F28) and least privilege between its own processes.

## Threat model / trust boundaries

| Actor | Holds / controls | Can do | Bounded by |
| --- | --- | --- | --- |
| Buyer's browser (public API) | a session id (32 hex, 128 random bits) | read the session, ask ≤ 30 quotes, submit claims, read claim status | session id as capability; quote cap; ingress 5 r/s per IP; body ≤ 4 KiB; 64 concurrent / 30 s per process (F6) |
| Anyone reading the chain | every `Paid` event's session id, nonce, digest | the buyer's public-API powers for that session once paid | claims are independent (F1); a paid session takes no new sale (unique index) |
| Merchant backend (merchant API, in-cluster) | its API key | create, read, cancel its own sessions | key → one merchant; sessions filtered by merchant id; NetworkPolicy (link-in-bio pods only) |
| Merchant's webhook endpoint | its responses | delay or refuse deliveries | at-least-once retries with backoff, 20 attempts, alerting |
| Sui full node | transaction effects and events | lie about or withhold a transaction | https with webpki roots; full-type event match; a lying node is a trust assumption (Risks) |
| Price sources (Kraken, Coinbase, CoinGecko) | the samples | move one sample | median of ≥ 2, all within 200 bps, or no quote (F14) |
| `MerchantCap` holder on-chain | the merchant's quote key and minimums | sign quotes with another key | the service compares units and reference too (F4); the chain's minimums |
| Operator / cluster | Secrets, ConfigMaps, the `merchant add` CLI | everything | platform custody (PLATFORM lens) |

**Primary trust anchor:** the transaction's own effects and its full-typed `Paid` event, bound to a quote this service
signed with its key (merchant object, session, nonce, coin type, amount, units, reference).

### Service actor matrix (RUST lens)

| Actor | Controls | Bounded by |
| --- | --- | --- |
| Network client | request line, headers, ≤ 4 KiB (public) / 16 KiB (merchant) bodies, timing | `DefaultBodyLimit`; nginx `client-max-body-size 4k`; `TimeoutLayer` 30 s; `GlobalConcurrencyLimitLayer` 64 per process (F6); hyper's header limits |
| Upstream services (price sources, merchant webhook endpoints) | response size, status, timing | 6 s / 10 s timeouts, no redirects, no proxy; price bodies ≤ 64 KiB; webhook responses not read |
| Sui full node (gRPC-web) | frames the decoder parses | `access-gate-gateway-core` decoder: frame and message caps (`MAX_GRPC_MESSAGE_BYTES`), bounded varints and recursion (`MAX_VALUE_DEPTH`), required `grpc-status`; fuzzed in that crate |
| Shared state (PostgreSQL) | claim and session state; availability | row locks and status predicates; readiness fails on loss (DB lens) |
| Ingress in front | which address is the client | nginx trusts `X-Forwarded-For` only from cloudflared on the node (`set-real-ip-from 192.168.200.20/32`) |
| Crate registry / build | compiled code | `Cargo.lock`, `cargo deny` (advisories, licences, bans, crates.io only), `--locked` |

### Identity & credential matrix (AUTH lens)

| Authority / credential | Holder | What it confers | Misuse impact | Rotation / revocation |
| --- | --- | --- | --- | --- |
| Quote signing seed | api and worker pods (mounted file) | quotes every merchant's on-chain key accepts | sell at any price down to each merchant's on-chain minimum | new key + `set_quote_key` on every merchant (README Rotation); F27: the worker should not hold it |
| Webhook signing seed | api and worker pods | webhooks every merchant accepts | forge `session.paid` and get products for free | rotate; merchants re-read the key (restart Link in Bio, F10); F27: the api holds the seed but needs only the public key |
| Merchant API key | the merchant backend (Secret) | create, read and cancel that merchant's sessions | create checkouts in the merchant's name; read their metadata | `merchant rotate-key`; `disabled` flag |
| Session id | buyer's browser; public on-chain after payment | the public API for one session | quotes and claims for that session (F25) | expires (≤ 24 h) |
| Database password (`chain_payments_app`) | api, worker, merchant-add (Secret) | DML on `cp` | rewrite merchants, sessions and claims (F26) | `new-service-db-secret.sh --force` |

### Database actor matrix (DB lens)

| Actor / asset | Power | Bounded by |
| --- | --- | --- |
| api process (`chain_payments_app`) | DML on every `cp` table, merchants included | one shared writer role (F26); no DDL; `statement_timeout=10s` |
| worker process (same role) | the same | the same |
| merchant-add Job (same role) | inserts merchants | the same; operator-run, suspended CronJob |
| migrate Job (`chain_payments_migrate`) | schema | runs before the rollout; embedded, checksummed migrations |
| Request author | values in queries; page sizes | bound parameters only; fixed `LIMIT`s (50 claims, 20 webhooks) |
| Another service on the tier | connections, locks | per-role connection limits; `REVOKE … FROM PUBLIC` by the provisioner; its own database |
| Backup storage | a full copy | platform backup controls |

### On-chain dependency matrix (SC lens)

| Object / package | ID (testnet) | Sourced from | Used as | If stale, wrong or attacker-supplied | Fails |
| --- | --- | --- | --- | --- | --- |
| `chain_payments` package | `0x5f67…bc14` | `methods.json` `packageId` | event-type filter (`<id>::chain_payments::Paid`); also handed to the checkout as the call target | an upgraded id in the event filter matches nothing (F29) | closed |
| `Paid` event type | `0x5f67…bc14::chain_payments::Paid` | derived | full-type filter | a look-alike package's `Paid` is ignored (F12) | closed |
| Merchant object | `0x29d6…63f8` | `methods.json` `merchantObject` | the event's `merchant_id` must equal it; signed into the quote | a wrong merchant refuses the quote's signature on-chain | closed |
| Coin types | `0x2::sui::SUI`, `0xa1ec…7e29::usdc::USDC` | `methods.json` (canonicalised) | signed; compared with the event | — | closed |

### Image supply-chain matrix (IMG lens)

| Actor / asset | Power | Bounded by |
| --- | --- | --- |
| Base-image publishers | base layers | both `FROM`s digest-pinned; distroless runtime |
| Build context | files copied in | `.dockerignore` excludes `target`, `.git`, `.github`, `*.md`, `.env*` |
| Build args | labels | none secret |
| Registry | the manifest for a tag | deployment by digest (pending first release, F31); cosign keyless signature |
| CI publish job | what is pushed | Trivy scan before sign; SBOMs (SPDX + CycloneDX checked against `Cargo.lock`); provenance |
| Manifests | how it runs | non-root 65532, read-only root, no privilege escalation, all capabilities dropped, `RuntimeDefault` seccomp, no service-account token, no service links |

### Operations (OPS lens, script inventory)

| Script / job | Signs? | Objects touched | Irreversible? | Dry-run default | Confirmation | Network guard | Writes IDs to |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `scripts/e2e-testnet.sh` | yes (one `pay` on testnet, about a penny) | the TEST merchant's nonce and ledger | no | no (a test) | none (testnet only) | active env `testnet` **and** chain id `4c78adac` (F9) | nothing |
| `scripts/smoke.sh`, `test-postgres.sh`, `check-*.sh` | no | — | — | — | — | — | — |

## Severity scale

Critical / High / Medium / Low / Info / Positive.

## Scope

**In scope (`main` = `678192f` plus this pass's changes):**

- `crates/core/src/{money,price,quote,registry,session,webhook}.rs`
- `crates/chain-sui/src/lib.rs`
- `crates/store/{src/lib.rs,src/config.rs,migrations/*.sql}`
- `crates/service/src/{api,app,config,metrics,prices,worker}.rs` and `crates/service/tests/api.rs`
- `crates/cli/src/main.rs`
- `Cargo.toml`, `Cargo.lock`, `deny.toml`, `Dockerfile`, `.dockerignore`
- `.github/workflows/{rust-ci,docker-publish}.yml`, `.github/dependabot.yml`
- `scripts/*.sh`, `fixtures/*`, `SECURITY.md`, `README.md`, `CHANGELOG.md`

**Cross-repo evidence (read-only unless noted):**

- `chain-payments-sui` (the Move package and vectors);
- `post-bootstrap/chain-payments/` (network policy, Deployments, HPA, ingress, merchant-add, `config.env`, `methods.json`;
  the README's rotation note corrected, F10);
- `k8s/clusters/meddleware-org/database/services.conf`;
- `k8s/base/infrastructure/nginx-ingress/values.yaml` (real-IP trust);
- `k8s/…/monitoring/vmalert/rules/alerts.yaml` (group `chain-payments`);
- `repos/link-in-bio-service/crates/billing/src/chain_payments.rs` (the merchant side);
- `docs/architecture/ADR-0011-chain-payments.md` (amended, F11).

**Out of scope:** `access-gate-gateway-core`'s decoder (its own audit, fuzz targets in `core/fuzz`); the shared PostgreSQL
tier and its backups (platform audit); Link in Bio's billing as a whole.

**Environment / commands (2026-11-17):**

| Command | Result |
| --- | --- |
| `cargo +stable test --workspace --locked` against the throwaway PostgreSQL (TLS `verify-full`, `REQUIRE_TEST_DATABASE=1`) | **35 passed, 0 failed, 0 ignored** (core 10, chain-sui 3, service 6 + api 3, store 13) |
| `cargo +stable clippy --workspace --all-targets --locked -- -D warnings` | clean |
| `cargo +stable fmt --check` | clean |
| `cargo deny check` | advisories ok, bans ok, licences ok, sources ok |
| `cmp fixtures/quote-vectors.json ../chain-payments-sui/tests/vectors.json` | identical |
| Image build, Trivy, `scripts/smoke.sh` | **not run** (no container builds in the review environment); CI runs all three on every push |
| `cargo llvm-cov` | not run this pass; CI publishes the line coverage summary |

## Findings

### F1 — Whoever submitted a digest first chose the quote it was checked against

**Severity:** Medium   **Disposition:** RESOLVED
**Where:** `crates/store/migrations/0001_init.sql` (`cp.payments.digest` was the primary key); `Store::submit_payment`
(`ON CONFLICT (digest) DO NOTHING`); `App::settle(digest)`; `api::post_payment`.
**Issue:** A submission names a digest and a quote nonce. The record was keyed by the digest alone, so the first submission
fixed the nonce for good, and a later one was a no-op. Every `Paid` event publishes its session id and nonce on-chain.
After a payment executes, an observer can:

1. read the event;
2. request a second quote for the same session (the session id is now public, and the session is still open);
3. post `{nonce: <second quote>, digest: <the real digest>}` before the buyer's checkout does.

The check then finds no event for the second nonce and rejects the record. The buyer's own submission changes nothing, and
the payment is never credited.
**Impact:** The buyer pays and gets nothing; the merchant receives the coin but no webhook. The attacker needs only to
watch the chain and win a short race against the checkout's submission. It costs them nothing and works against every
payment.
**Remediation / evidence:**

- A record is now a claim `(digest, nonce)`. Migration `0002_payment_claims.sql` moves the primary key and adds an index on
  `session_id`.
- Every store call takes both values. `settle(digest, nonce)` checks one claim.
- `GET /v1/sessions/{id}/payments/{digest}` reports the best status among the session's claims of that digest (confirmed,
  then pending, then rejected).
- One transaction may now also legitimately pay several quotes.
- Test: `store::tests::a_wrong_claim_of_a_digest_cannot_block_the_right_one` (the attacker's claim is rejected, the buyer's
  claim of the same digest is confirmed, and the session is paid), plus `best_status_prefers_confirmed_then_pending` and
  the API's 404 for an unknown claim.
- No release ever ran 0001 alone (no image exists), so no running process depends on the old key (DB-M2 holds).

### F2 — A full-node outage of an hour rejected real payments for good

**Severity:** Medium   **Disposition:** RESOLVED
**Where:** `crates/service/src/app.rs::settle` (the `retryable` branch); `GIVE_UP_AFTER_SECS = 3600`.
**Issue:** "Not found" and RPC failures were both retryable, and both became a permanent rejection once the claim was an
hour old.
**Impact:** If the configured full node (`fullnode.testnet.sui.io`, a public endpoint) or its egress is down for an hour,
every payment submitted in that hour is rejected and never credited.
**Remediation / evidence:** `app::gives_up` ends a claim only for `VerifyError::NotFound` older than an hour, meaning no node
knows the transaction. RPC errors keep retrying with the capped backoff (≤ 300 s), and `ChainPaymentsPaymentsPending`
alerts after 30 minutes. Test: `app::tests::only_an_unknown_transaction_is_given_up_on`.

### F3 — Two processes settling the same claim told the buyer "rejected"

**Severity:** Low   **Disposition:** RESOLVED
**Where:** `App::settle`; `Store::confirm_payment` returned `false` both for "the session was already paid" and for "this
claim is no longer pending".
**Issue:** `submit_payment` inserts the claim with `next_check_at = now()`, so the worker's next tick (every 3 s) sees it as
due while the API is still running its immediate check. Whichever confirms second took the `false` branch and answered
`rejected`.
**Impact:** The buyer's checkout showed "That transaction did not pay this checkout" and emitted `failed` after a payment
that was in fact confirmed (the merchant got its webhook). The rejected-payments metric was also inflated.
**Remediation / evidence:** `confirm_payment` returns `Settled::{Confirmed, NotOpen, Already(status)}`. The loser of the race
returns the winner's status and counts nothing. Test: `store::tests::a_confirmed_payment_pays_the_session_once_and_queues_one_webhook`
(a second settlement reports `Already("confirmed")`).

### F4 — Verification did not compare units and the subscription reference

**Severity:** Low   **Disposition:** RESOLVED
**Where:** `crates/chain-sui/src/lib.rs::check_response`, `Expected`.
**Issue:** The event was matched on merchant, session, nonce, coin type and amount. Nonce uniqueness implies the rest only if
the service's key is the only one the merchant trusts. A `MerchantCap` holder (a thief, before the recipient delay) can set
another quote key and sign a quote with the session's nonce and amount but 120 units and its own reference.
**Impact:** Small today. Link in Bio credits the months from its own checkout, not from the event (`months: None`), but the
webhook's `paidUntilMs` and the on-chain ledger would disagree with the sale.
**Remediation / evidence:** `Expected` carries the session's `units` and `subscription_ref`, and both must match. A reference
that is absent in the rendered event counts as empty only when an empty one is expected. `Confirmed.units` is the session's.
Test: `recorded_payment_is_confirmed_and_any_difference_is_not` (units 2, reference `acct-other` and an empty reference are
all refused against the recorded testnet transaction).

### F5 — One price source was accepted by configuration

**Severity:** Low   **Disposition:** RESOLVED
**Where:** `crates/service/src/config.rs` (`PRICE_MIN_SOURCES` bounded 1–3).
**Issue:** ADR-0011 §3 requires "at least two". With `PRICE_MIN_SOURCES=1`, a quote could rest on one source with nothing to
agree with (the spread of one sample is 0).
**Impact:** A single manipulated or broken source would set prices. The deployed `config.env` says 2, so this was latent.
**Remediation / evidence:** The bound is now 2–3, and fewer configured sources than that is refused at start. Tests:
`config::tests::a_single_price_source_is_never_enough`, `defaults_are_accepted`, `doubtful_values_are_refused`.

### F6 — Requests had no time or concurrency bound

**Severity:** Low   **Disposition:** RESOLVED
**Where:** `crates/service/src/api.rs` (routers); `tower`/`tower-http` with `timeout` and `limit` were dependencies but
unused.
**Issue:** RUST lens §A *HTTP hygiene*: no handler timeout, and no concurrency limit sized against memory.
**Impact:** Slow upstreams (price sources at 6 s, the full node at 10 s, DB pool waits at 5 s) let requests pile up inside a
128 MiB pod.
**Remediation / evidence:** Both routers get `TimeoutLayer` (30 s, `408`) and `ConcurrencyLimitLayer(64)`. Body caps are
4 KiB and 16 KiB, so 64 requests hold well under a megabyte; the DB pool (4) and the full node queue behind the limit.
Existing router tests pass through the layers.
**Correction (0.0.4, 2026-11-18, FU-0143):** `Router::layer` wraps each route separately and `ConcurrencyLimitLayer` makes a
semaphore per wrap, so the 64 held per route, not per process (found by the link-in-bio-service audit). Both routers now use
`GlobalConcurrencyLimitLayer` (`per_process_limit`), one semaphore for every route. Test:
`api::limit_tests::the_limit_is_shared_by_every_route` (it fails with the per-route layer).

### F7 — `unsafe_code` was `deny`, not `forbid`

**Severity:** Info   **Disposition:** RESOLVED
**Where:** `Cargo.toml` `[workspace.lints.rust]`.
**Issue:** `deny` can be overridden by a local `allow`. There is no `unsafe` in the workspace.
**Remediation / evidence:** `unsafe_code = "forbid"`. Clippy and the build are clean.

### F8 — `SECURITY.md` lacked required sections and the merchant's webhook duties

**Severity:** Low   **Disposition:** RESOLVED
**Where:** `SECURITY.md`.
**Issue:** No Supported versions or Disclosure sections. The model did not say what a merchant must check on a webhook, or
that a submission is a claim.
**Remediation / evidence:** The policy is rewritten with the five sections. The model covers full-type verification, claims,
two price sources, 192-bit keys, request bounds, and the merchant's webhook duties (signature, ±5 minutes, idempotency by
event or session id, only its own sessions).

### F9 — The live script trusted the env's name

**Severity:** Low   **Disposition:** RESOLVED
**Where:** `scripts/e2e-testnet.sh`.
**Issue:** It checked `sui client active-env == testnet` only (OPS §A *Preflight*: the chain identifier must match too).
**Remediation / evidence:** It now hard-fails unless `sui client chain-identifier` reports `4c78adac`, the format checked
against the CLI on 2026-11-17. `bash -n` is clean; shellcheck runs in CI.

### F10 — The rotation runbook said merchants re-read the webhook key

**Severity:** Low   **Disposition:** RESOLVED
**Where:** `post-bootstrap/chain-payments/README.md` (Rotation); `link-in-bio-service/crates/billing/src/chain_payments.rs`
(`OnceCell` key cache).
**Issue:** Link in Bio fetches `/v1/webhook-key` once per process and keeps it. After a rotation, every webhook fails its
signature check until Link in Bio restarts.
**Impact:** Deliveries are retried, not lost, but payments are credited late. The runbook gave no step for it.
**Remediation / evidence:** The README now says to restart Link in Bio's Deployments after the Chain Payments pods roll, and
why.

### F11 — ADR-0011 described other price sources and crates than were built

**Severity:** Info   **Disposition:** RESOLVED
**Where:** `docs/architecture/ADR-0011-chain-payments.md` §1 and §3.
**Issue:** The ADR named DeepBook × Frankfurter and crates `api` and `watcher`. The code uses Kraken, Coinbase and CoinGecko,
all in GBP, and one `service` crate.
**Remediation / evidence:** A dated *Amendment 2026-11-17 (as built)* records the sources, the two-source minimum and the
crate layout.

### F12 — Payment verification: digest-first, full-type, every bound field, fail closed

**Severity:** Positive
**Where:** `crates/chain-sui/src/lib.rs::{verify_payment, check_response}`.

- Reads `LedgerService/GetTransaction` by a validated base58 digest and requires `effects_succeeded`.
- Iterates the events and keeps only those whose type, normalised, equals
  `normalize_move_type("<package>::chain_payments::Paid")`. A look-alike `Paid` from any other package is ignored, which is
  the fix pattern of the gateway's 2026-10 forged-consume bug.
- Then compares: merchant id (normalised address), session and nonce (base64 bytes), canonical coin type, amount, units and
  reference (F4).
- The payer is the normalised event field.
- A missing transaction is `NotFound` (retry); missing fields do not match. Decoding bounds are in the shared core crate.
- Test: the recorded testnet transaction is confirmed, and every single-field difference is refused (amount, session,
  nonce, merchant, package, coin type, units, reference).

### F13 — Quote signing is byte-identical to the Move package

**Severity:** Positive
**Where:** `crates/core/src/quote.rs`.
`QuoteFields::message` implements the domain tag and BCS layout of `chain_payments::quote_message`:

- the merchant id is decoded to exactly 32 bytes;
- identifiers are 1–64 bytes, the reference ≤ 64;
- the coin type must already be canonical (64 hex digits, no `0x`, `::module::Name`).

`matches_the_move_package_vectors` asserts all four shared messages and signatures (seed `0x01`×32). The fixture equals the
Move repo's file at review (`cmp`). Signing uses `ring` ed25519 from a 32-byte seed. One service key serves every merchant;
the merchant object id inside the message keeps a quote to its merchant. Negative vectors and a drift check: F30.

### F14 — Price manipulation: the source-agreement guard

**Severity:** Positive
**Where:** `crates/core/src/price.rs::agree`; `crates/service/src/prices.rs`; `crates/core/src/money.rs`.

- **Sources:** each queried in GBP over https with no redirects and a 6 s timeout. Bodies are ≤ 64 KiB. Each reply is
  shape-checked: Kraken requires `bid ≤ ask` and uses the mid; Coinbase requires `currency == GBP`; CoinGecko requires a
  finite positive number.
- **Agreement:** zero samples are dropped. At least `min_sources` (now ≥ 2, F5) must answer, and the whole spread must be
  ≤ 200 bps, or there is no quote (`503`, metric, alert `ChainPaymentsNoPrice`). The quote is the median.
- **Conversion:** fixed point (pico-pounds), rounding the coin amount up. A property test shows a quote is never worth less
  than the price.
- **Bounds:** the agreed price is cached ≤ 30 s, and every quote stores its samples (the valuation record).
- **Residual:** a coordinated move of all sources within 2 %. The merchant's on-chain minimum bounds the worst case.

### F15 — Webhooks: signature, timestamp, outbox, at-least-once

**Severity:** Positive
**Where:** `crates/core/src/webhook.rs`; `crates/service/src/worker.rs::deliver`; `Store::{confirm_payment, expire_sessions,
claim_webhooks}`.

- The event is written to `cp.webhooks` in the same transaction as the state change.
- The worker claims due rows `FOR UPDATE SKIP LOCKED` with a 60 s lease.
- Each delivery signs `t=<now>,ed25519=<sig over "<t>.<body>">` afresh, with the event id in the body (signed) and in
  `chain-payments-event-id`.
- A 2xx response marks the event delivered. Otherwise it backs off exponentially, capped at 6 h, for 20 attempts, then
  stays in the outbox for a person (`ChainPaymentsWebhooksBacklog`, `ChainPaymentsWebhookFailures`).
- The client follows no redirects, uses no proxy, and has 5 s / 10 s timeouts.
- The signing key is asymmetric, so merchants hold no secret.
- Link in Bio verifies the signature and a ±300 s window, and is idempotent on `paid:<session>`
  (`link-in-bio-service/crates/billing/src/chain_payments.rs`).

### F16 — A webhook does not name the merchant it is for

**Severity:** Info   **Disposition:** ADJUDICATED
**Where:** `worker::deliver` body `{id, event, data}`; one webhook key for every merchant.
**Issue:** Merchant A's signed webhook, replayed within five minutes to merchant B's endpoint, verifies there too.
**Impact:** None for a merchant that accepts only its own sessions. Link in Bio maps `sessionId` to one of its own checkouts
(`provider_ref`) before acting. Today there is one merchant. `SECURITY.md` now makes "accept only sessions you created" a
merchant duty (F8). Adding `merchantId` to the payload is a suggestion.

### F17 — Webhook URLs could reach any https host (SSRF)

**Severity:** Low   **Disposition:** MITIGATED
**Where:** `worker::webhook_url_allowed` (https anywhere; http only to `*.svc` / `*.svc.cluster.local`); the database CHECK
constraint.
**Issue:** The code would POST to `https://10.x/…` or a link-local address if a merchant were configured so.
**Impact:** The worker sends a signed POST to an internal address. This needs the operator: merchants are created only with
the CLI (`merchant add`, a suspended CronJob) and never through the API.
**Remediation / evidence:** `egress-webhooks` (CiliumNetworkPolicy) lets the worker reach only `link-in-bio-api:8081`;
everything else is dropped. Credentials in the URL are refused, and redirects are not followed. Before any self-service
merchant exists, the code must also refuse IP-literal and private hosts. That is recorded in OQ2 / FU-0126's note on
merchant onboarding.

### F18 — Merchant API keys

**Severity:** Positive
**Where:** `crates/cli/src/main.rs` (`cpk_` + `random_id(24)`, mode 0600, never printed); `k8s/scripts/new-chain-payments-secrets.sh`
(`openssl rand -hex 24`); `Store::{hash_key, merchant_by_key}`; `api::merchant_of`.

- Keys carry 192 random bits, and only their SHA-256 is stored, under a unique constraint. A fast hash is appropriate for a
  key of that entropy.
- Lookup is by hash, so there is no string comparison to time.
- Disabled merchants cannot authenticate.
- The header must be `Bearer` with a key of 32–128 characters. A missing or unknown key gets `401` with a uniform body
  before the request body is read.
- Rotation is `merchant rotate-key`.
- Test: `keys_are_hashed_and_disabled_merchants_cannot_authenticate`.

### F19 — Database: query safety, transport, redaction, availability

**Severity:** Positive
**Where:** `crates/store/src/{lib.rs,config.rs}`; `services.conf`; `api::readyz`.

- **Queries:** every one is a static string with bound parameters. The only spliced SQL is test-only (`CREATE DATABASE`
  from a UUID). Listings have fixed `LIMIT`s.
- **Transport:** `DATABASE_URL` must be `sslmode=verify-full` with `sslrootcert`. Anything weaker is refused unless
  `ALLOW_INSECURE_DATABASE=1`, and only `sslmode`, `sslrootcert` and `application_name` parameters are accepted.
- **Redaction:** `Debug` and every error hide the password, and statement logging is off.
- **Integrity in the database:** session status, webhook events and claim status are check-constrained. "A session is paid
  once" is a partial unique index.
- **Availability:** the pool connects lazily. `/readyz` fails when the database does not answer, `/healthz` does not (DB-M8).
  The role's `statement_timeout` (10 s) and `idle_in_transaction_session_timeout` (30 s) bound runaways.
- Tests run on PostgreSQL over TLS with fresh databases. CI fails on a skipped database test.

### F20 — The single-writer lock is not load-bearing

**Severity:** Positive
**Where:** `worker::run` (`pg_try_advisory_lock(7_377_001)` on a held connection); `Store::confirm_payment` (`FOR UPDATE OF
p, s` + `status = 'pending'`); `claim_webhooks` (`SKIP LOCKED` + lease); `expire_sessions` (one transaction).
The API already settles claims concurrently with the worker (F3). Every state change is guarded in SQL, not by the lock. If
the lock's connection dropped and a second worker started, the worst outcome would be a duplicate webhook delivery, which
at-least-once delivery already allows. The deployment also runs one worker with `Recreate`.

### F21 — Abuse limits: rate limits, CORS, quote flooding

**Severity:** Positive
**Where:** `post-bootstrap/chain-payments/base/ingress.yaml`; `api::public_guard`; `App::quote`.

- **Ingress:** nginx limits 5 r/s per client address (burst 20, `429`), keyed on the real client IP. `X-Forwarded-For` is
  trusted only from cloudflared on the node (`set-real-ip-from 192.168.200.20/32`).
- **Exposure:** only `/v1/sessions/` is routed publicly, with bodies ≤ 4k. The merchant API, metrics and webhook key stay
  in the cluster (NetworkPolicies).
- **CORS:** exact origins from `ALLOWED_ORIGINS`; a preflight from any other origin gets `403`.
- **Headers:** no cookies (`Set-Cookie` stripped), `no-store`, `nosniff`, `no-referrer`,
  `CSP default-src 'none'; frame-ancestors 'none'`.
- **Quotes:** at most `MAX_QUOTES_PER_SESSION` (30) per session, sessions only by merchants, prices cached 30 s.
- Tests: `cors_only_for_configured_origins_and_no_cookies`, `a_checkout_reads_its_session_and_gets_exact_quotes` (the quote
  limit).

### F22 — Image and pod hardening

**Severity:** Positive
**Where:** `Dockerfile`; `post-bootstrap/chain-payments/base/*.yaml`.

- **Image build:**
  - both bases are digest-pinned, with a distroless `cc` runtime (no shell);
  - `cargo-chef` 0.1.78 and `cargo-about` 0.9.2 are installed `--locked`, and the binary is built `--locked`;
  - the `cargo-about` notices stage fails on an unaccepted licence;
  - `Cargo.lock` is copied in so scanners list the crates;
  - `USER 65532`.
- **Every pod:**
  - `runAsNonRoot`, `readOnlyRootFilesystem`, `allowPrivilegeEscalation: false`, all capabilities dropped,
    `RuntimeDefault` seccomp, `automountServiceAccountToken: false`;
  - limits of 500m / 128 Mi;
  - liveness on `/healthz` and readiness on `/readyz` (api).
- **Secrets:** keys mounted `0440` read-only.
- Default-deny network policy in both directions, then FQDN egress to the full node and the price hosts only.

### F23 — CI and release integrity

**Severity:** Positive
**Where:** `.github/workflows/{rust-ci,docker-publish}.yml`, `.github/dependabot.yml`, `deny.toml`.

- **Pinning:** every action by SHA; `permissions: contents: read`, with `id-token: write` only on the signing job.
- **Branch CI:** fmt, clippy `-D warnings`, tests on PostgreSQL with no skip and no ignore, llvm-cov, `cargo deny`, the SBOM
  gate, MSRV 1.94, and Trivy config and image scans (fail on fixable CRITICAL/HIGH).
- **Release:** tag-gated, and the verify job is `rust-ci.yml` via `workflow_call`, so the release gate equals CI. Images are
  scanned before signing, then signed keylessly with cosign at the index digest, with SBOM attestations (SPDX and
  CycloneDX) and provenance. The published `cosign verify` pins this repository's workflow and tag refs.
- **Mirror:** the private mirror is best-effort (`continue-on-error`) and listed as such.
- **Dependabot:** Cargo, Docker and Actions.
- Registry pushes use the quay.io and Docker Hub robot tokens; their custody is the key-custody audit's (KEY_CUSTODY rows,
  FU-0013).

### F24 — A paid transaction that is never submitted is never recognised

**Severity:** Medium   **Disposition:** RESOLVED (FU-0124, closed; re-verified 2026-12-06 at 0.0.7)
**Where:** `worker::tick` settles only `cp.payments` rows; rows come only from `POST /v1/sessions/{id}/payments`.
**Issue:** Nothing reads the chain for `Paid` events of a registry merchant. If the buyer's tab closes, or the submission
fails after the wallet executed the transaction (network error, `503` from storage, a timeout), the payment exists only
on-chain. The kit has no retry for this case (kit audit F2).
**Impact:** The buyer paid, and the merchant received the coin, but the session expires (`session.expired` webhook) and the
buyer gets nothing until support matches the on-chain `paid_until` by hand.
**Remediation / evidence:** Two parts, built under FU-0124 (closed 2026-11-17) and re-verified 2026-12-06:

- the kit keeps `{quote, digest}` in `sessionStorage` (scoped by session) and resubmits with back-off until it has an answer
  (`repos/chain-payments-kit/src/ChainCheckout.vue:220-247`, retries at `SUBMIT_ATTEMPTS`; the kit audit's F2);
- the worker reconciles from the chain: `worker::reconcile` / `reconcile_package` (`crates/service/src/worker.rs:203-250`) page the
  `Paid` events of each registry package through GraphQL from a stored cursor (`cp.event_cursors`, migration
  `0004_reconcile_and_watch.sql`) and `Store::claim_found_payment` (`crates/store/src/lib.rs:536`) inserts a claim only for a nonce that
  is one of its own quotes, once; the claim is then verified through the full nodes like any other. The duty runs from the worker loop
  every `SLOW_DUTY_EVERY` (60 s; `worker.rs:150,276-279`). Test: `crates/service/tests/api.rs:250`
  `a_payment_no_checkout_submitted_is_found_from_its_event` (a stand-in GraphQL endpoint with one event for our quote and one
  foreign; the claim is pending, the cursor moves, a second pass adds nothing). It needs `TEST_DATABASE_URL`; it was read here, not run.

### F25 — Claims are unbounded per session

**Severity:** Low   **Disposition:** RESOLVED (FU-0125, closed; re-verified 2026-12-06 at 0.0.7)
**Where:** `api::post_payment`; `Store::submit_payment`.
**Issue:** Anyone who knows a session id (public on-chain once paid) can post claims with random well-formed digests and any
of the session's nonces. Each becomes a pending row. It is re-checked against the full node for an hour and holds the
session open (`expire_sessions` waits for pending claims).
**Impact:** Database growth and full-node calls. This is bounded by ingress rate limits (5 r/s per IP) and the 4 KiB body,
not by the service. There is no effect on payments.
**Remediation / evidence:** Cap pending claims per session (e.g. 5) so that the cap cannot refuse the real claim: a new claim
is settled at once, and only a claim still unknown to the node counts towards the cap. Refuse new unknown claims for
sessions that are paid or cancelled. Tracked in FU-0125.

**Resolved (FU-0125):** `post_payment` (`crates/service/src/api.rs:117,138-148`) settles a new claim at once and, if it is still
`pending` and new, counts the session's pending claims; beyond `MAX_PENDING_CLAIMS` (5) the claim is withdrawn
(`withdraw_pending_claim`) and the answer is 429 (`OpError::TooManyClaims`, `api.rs:44`). A claim already known is answered as before
and not counted again. Test: `crates/service/tests/api.rs:180` `unverifiable_claims_are_capped_per_session` (needs
`TEST_DATABASE_URL`; read here, not run). The last sentence of the proposal (refuse new unknown claims for sessions that are paid
or cancelled) was not built: such a claim is settled at once and recorded `unapplied` or `rejected`, and the cap applies to it
like any other, so the exposure the finding names (pending rows that pile up) is bounded.

### F26 — One writer role for the public API, the worker and merchant administration

**Severity:** Low   **Disposition:** MITIGATED (2026-12-06; the remaining shared writer role is ACCEPTED by the maintainer)
**Where:** `services.conf` (`writer chain_payments chain_payments_app`); the api and worker Deployments mount
`chain-payments-app-db`; the merchant-add Job mounts `chain-payments-migrate-db`.
**Issue:** DB lens: one role per process kind. The public-facing API's role could `UPDATE cp.merchants` (webhook URL, key hash) and
`INSERT` merchants, though it only reads them.
**Impact:** A compromised API pod could redirect a merchant's webhooks (Cilium still limits egress) or mint a merchant key.
**Remediation / evidence:**

- `k8s/clusters/meddleware-org/database/services.conf:72` gives the app role `read_only_tables=merchants`: the provisioner revokes
  INSERT, UPDATE and DELETE on `cp.merchants` from it (`k8s/base/database/scripts/provision.sh:368-376`) and its self-check fails the
  run if the role can still change the table (`provision.sh:399-408`). The merchant writes (`create_merchant`, `rotate_merchant_key`,
  `set_merchant_webhook`; `crates/store/src/lib.rs:244-290`) are used only by the `merchant` CLI, and
  `post-bootstrap/chain-payments/base/merchant-add-cronjob.yaml:66-68` runs it with `chain-payments-migrate-db`, the owner role. No
  other code in the workspace writes `cp.merchants` (`grep 'cp.merchants' crates`; the one other hit is a test).
- Accepted by the maintainer (decision of 2026-12-06): the api and the worker keep one shared writer role, `chain_payments_app`,
  because both write the same tables (`sessions`, `quotes`, `payments`, `webhooks`) and the compromise the finding names (webhook
  redirection, a minted key) now needs the owner role. Link in Bio splits its roles; this service does not. The residual is
  therefore a compromised API pod being able to write sessions, quotes, payments and webhooks, which it can already do through its
  own purpose.
- Not verified here: the live grants on the node (the `provision` run). There is still no role test inside this repository
  (B.DB-1); the provisioner's self-check is the proof.

### F27 — Both processes hold both signing seeds

**Severity:** Low   **Disposition:** RESOLVED (FU-0126, closed; re-verified 2026-12-06 at 0.0.7)
**Where:** `config::Config::from_env` requires `QUOTE_KEY_FILE` and `WEBHOOK_KEY_FILE` in every process; both Deployments
mount `chain-payments-keys`.
**Issue:** The worker never signs quotes. The api never signs webhooks: it serves only the webhook *public* key.
**Impact:** A worker compromise also leaks the quote key, and an api compromise the webhook seed.
**Remediation / evidence:**

- Make each key optional per subcommand: `serve` needs `QUOTE_KEY_FILE` plus `WEBHOOK_PUBLIC_KEY` (hex), and `worker` needs
  `WEBHOOK_KEY_FILE`.
- Split the Secret into two and mount each where it is needed.
- Tracked in FU-0126.

**Resolved (FU-0126):** each key is optional per process (`crates/service/src/config.rs:27-34,110-111`): the signer is read only when
its `*_KEY_FILE` is set, and the public half comes from `QUOTE_PUBLIC_KEY` / `WEBHOOK_PUBLIC_KEY` where the seed is not held
(`config.rs:134-135`; config tests at `:337-355`). The API Deployment sets `QUOTE_KEY_FILE` and `WEBHOOK_PUBLIC_KEY` and mounts only
the `quote.key` item (`post-bootstrap/chain-payments/base/api-deployment.yaml:79-83,138-143`); the worker sets `WEBHOOK_KEY_FILE` and
`QUOTE_PUBLIC_KEY` and mounts only `webhook.key` (`worker-deployment.yaml:73-77,125-130`). The Secret itself stays one object
(`chain-payments-keys`) with one item projected into each pod, so the seeds are not both in either pod.

### F28 — A payment for a session that is already paid or cancelled is kept silently

**Severity:** Low   **Disposition:** RESOLVED (2026-11-17: `unapplied` status and `payment.unapplied` webhook, migration 0003; store tests `a_payment_for_a_cancelled_session_is_unapplied_and_the_merchant_is_told` and the second-payment case)
**Where:** `Store::confirm_payment` (`UPDATE … WHERE status IN ('open', 'expired')`; otherwise the claim is `rejected`);
`cp.webhooks.event` CHECK allows `session.paid` and `session.expired` only.
**Issue:** These situations all produce a valid on-chain payment for a session that can no longer be sold:

- two quotes paid from two tabs;
- a quote paid after the merchant cancelled;
- a gift that lands after the session closed.

The coin is with the merchant, the claim is `rejected`, and no event is sent. The on-chain ledger is extended, so
`paid_until` is longer than the merchant's records.
**Impact:** The buyer is charged twice, or for a cancelled order, and the merchant is not told.
**Remediation / evidence:**

- This pass made the record accurate (`last_error` "paid on-chain, but the session was no longer open"; the payer is
  recorded). Test: `a_payment_for_a_cancelled_session_is_recorded_not_sold`.
- What should happen next is a decision (OQ1): a `payment.unapplied` webhook carrying the payer and amount, so the
  merchant can refund or credit; or refunds by the operator from the merchant's recipient; or both.
- Tracked in FU-0127.

**Re-verified 2026-12-06 at 0.0.7:** `crates/store/migrations/0003_unapplied_payments.sql` allows the `unapplied` payment status and the
`payment.unapplied` webhook event; `confirm_payment` (`crates/store/src/lib.rs:689-760`) records an `unapplied` claim with its reason and
queues the webhook in the same transaction (`:756`); tests at `lib.rs:1058-1078` (second payment) and `:1121-1147` (cancelled
session). FU-0127 is closed.

### F29 — One `packageId` feeds both the event filter and the checkout's call target

**Severity:** Low   **Disposition:** RESOLVED (moot; FU-0123 closed, re-verified 2026-12-06 at 0.0.7)
**Where:** `core::registry::Method.package_id`; `App::method_json` (`packageId` to the checkout); `check_response`
(`<package_id>::chain_payments::Paid`).
**Issue:** SC lens canonical footgun: after an upgrade, calls must target the latest published-at, while the `Paid` type
keeps the original id.
**Impact:** None while version 1 is the only version. After an upgrade, one of the two uses breaks. Both fail closed:
payments would not confirm, or would call superseded code that version gating refuses.
**Remediation / evidence:** Add `publishedAt` to `Method` (call target, sent to the checkout), keep `packageId` as the
original id (type filter), and test that both are carried. Do this before FU-0121's upgrade. Tracked in FU-0123.

**Moot (FU-0123, FU-0121 superseded, FU-0131):** every `chain_payments` release is a fresh package with its UpgradeCap burned, so there
is no later published-at: the call target and the `Paid` type's id are always the one package. The client builds in that id per
network (`repos/chain-payments-client/src/sui.ts:20-23,101,179`, `SUI_PACKAGES`, no option configures it) and refuses a method naming
another; the service's `methods.json` names the same fresh package (`packageId` `0x610cf31f…6af2`,
`post-bootstrap/chain-payments/overlays/default/files/methods.json`). A future package is a new client release and a new
`methods.json` entry, so no split field is needed.

### F30 — The vector fixture is a copy, and the vectors have no negatives

**Severity:** Low   **Disposition:** RESOLVED (FU-0128, closed; re-verified 2026-12-06 at 0.0.7)
**Where:** `fixtures/quote-vectors.json` (`include_str!` in `quote.rs`).
**Issue:** The file is identical to the Move repo's today (`cmp`), but nothing in CI compares them. It also has no negative
vectors (SC and AUTH lenses).
**Remediation / evidence:**

- Compare the fixture with `chain-payments-sui/tests/vectors.json` at a pinned commit in CI.
- Consume the negative vectors once the generator emits them (move audit F19).
- Tracked in FU-0128.

**Resolved (FU-0128):** `.github/workflows/rust-ci.yml:41-48` (step *Quote vectors match chain-payments-sui*) fetches
`tests/vectors.json` at the pinned commit `e1d099d3…` and `cmp`s it with `fixtures/quote-vectors.json`; the other direction is the Move
repo's `move-ci.yml:54-59`. Both compare equal today (`git show e1d099d3:tests/vectors.json | cmp - fixtures/quote-vectors.json`, and
the working copies). The fixture carries ten `negative` vectors (`fixtures/quote-vectors.json:57`) and
`crates/core/src/quote.rs:204-212` `every_shared_negative_vector_is_refused` asserts all ten are refused. The CI step needs the network
and was not run here.

### F31 — No release yet; the overlay deploys a tag

**Severity:** Low   **Disposition:** RESOLVED (FU-0130 done 2026-11-17: 0.0.1 released, digest-pinned and deployed; 0.0.7 current, re-verified 2026-12-06)
**Where:** `config/images.yaml` (`digest: ""`); `overlays/default/kustomization.yaml` (`newTag: 0.0.1`); the deployment README
step 1 (the quay.io repository is the maintainer's).
**Issue:** IMG-M6: the deployment must run the signed index digest, not a tag.
**Impact:** None until something is deployed. A deploy before the digest is recorded would run a mutable tag, though the
policy-controller requires the image's signature.
**Remediation / evidence:**

1. The maintainer creates the quay.io repository and robot.
2. Tag `v0.0.1`; CI signs and attests the image.
3. Run `refresh-digests.sh && sync-manifests.sh` so the overlay pins `@sha256:…`.

Tracked in FU-0130.

**Re-verified 2026-12-06 at 0.0.7:** `config/images.yaml` pins `chain-payments-service` tag `0.0.7` by
`digest: sha256:aded8c5a…5d7d`; the overlay's `kustomization.yaml` `images:` carries the same digest; and
`post-bootstrap/chain-payments/apply.sh:50-53` refuses to apply when any rendered `image:` is not `@sha256:`. Whether the digest is the
one running on the node was not queried.

### Part B documentation pass (2026-11-26)

Scope: every tracked file read against the workspace's `docs/operations/DOCUMENTATION_STANDARD.md` and annotated (Part B Phase 1, the twenty-seventh repository, the second Rust service); the DOCS, RFC, IOP, PRIV and CONF lenses applied for the first time.
Before editing: `cargo test --workspace` (49 passed; the database tests need `TEST_DATABASE_URL` and return early without it, so this run did not exercise them). After: `cargo fmt --check`, `cargo clippy --workspace --all-targets -D warnings` with `missing_docs`
and `clippy::missing_docs_in_private_items` now **denied** in `[workspace.lints]`, and `cargo test --workspace` (52 passed, the same database caveat). The Rust diff is comment-only apart from F32 and F33 (compared with comment lines stripped). The migrations
were not touched: sqlx checksums each applied file, comments included, so a released migration is never edited (they explain themselves in their headers, and the store's module notes give the picture). The image build, the smoke test, `cargo deny`
and the live testnet script were not run here (no container daemon, no database, no wallet).

#### B.RFC-1 Standards inventory

| Standard | Where | Evidence |
| --- | --- | --- |
| Problem details for HTTP APIs, RFC 9457: every error is `application/problem+json` (`type` `about:blank`, `title`, `status`, `detail`) and keeps the members the API sent before as extensions (workspace decision D178, 2026-12-11) | `crates/service/src/api.rs` (`error`) | the conflict assertion in `crates/service/tests/api.rs` |
| HTTP semantics, RFC 9110: methods, status codes, `Authorization: Bearer` (RFC 6750 form, an API key rather than an OAuth token), `OPTIONS` preflight | `api.rs` | `merchant_api_needs_a_key_and_validates` and the other API tests |
| JSON, RFC 8259, and timestamps, RFC 3339 (`crate::rfc3339`) | `api.rs`, `lib.rs` | the API tests |
| EdDSA (ed25519), RFC 8032: quotes and webhooks are signed with it (`ring`) | `core/src/quote.rs`, `webhook.rs` | `round_trip_and_tampering`, the shared quote vectors |
| CORS (the WHATWG Fetch standard) for the configured checkout origins only | `public_guard` | the CORS tests |
| Base64, RFC 4648, for signatures and event fields | `core`, `chain-sui` | the vector tests |
| Prometheus text exposition format 0.0.4 (de facto, not IETF) | `metrics.rs` | `render` is read by the monitoring stack |
| gRPC-web over HTTP to the Sui full nodes and GraphQL over HTTP for event discovery (the Sui nodes' own interfaces) | `chain-sui` | the recorded-transaction tests |

**B.RFC-2 Non-final standards:** none on the payment path other than the Sui node interfaces (SC lens). **B.RFC-3 Deviations:** the webhook signature header (`Chain-Payments-Signature: t=…,ed25519=…`) is this project's own scheme, chosen for its small verifier;
the standards-based alternative is HTTP Message Signatures (RFC 9421), which ADR-0011 lists for Open Payments (built, off). Recorded as a deviation, not a defect.

#### B.IOP Interoperability, portability and exit

- **Portability and exit:** a merchant's data is its sessions, payments and webhooks, all in PostgreSQL in documented tables and returned by the merchant API; the money itself never passes through the service (it goes straight to the merchant's recipient on chain), so leaving
  costs the merchant nothing it holds here.
- **Open API:** the session API and the webhook format are documented in the README and ADR-0011; the webhook public key is published at `/v1/webhook-key`; no special access for our own clients (Link in Bio uses the same merchant API).
- **Dependencies (exit register):** the Sui full nodes and GraphQL endpoint, the price sources (Kraken, Coinbase, CoinGecko), PostgreSQL, the base images, quay.io, Docker Hub, the self-hosted registry, GitHub Actions, Sigstore and Trivy.
- **Incentives:** no telemetry, no ads, no tracking; the platform fee is the published one (it is in the on-chain package).

#### B.PRIV Privacy honoured

- **Browser storage:** none; the public router removes any `Set-Cookie` and sets `Cache-Control: no-store` (D134).
- **Data held about a payer:** the paying address (public on chain) and the digest, kept with the session; no name, email or address of a person. The merchant's own metadata is returned unchanged and is the merchant's responsibility. Where it sits: `cp.payments.payer` and `digest`
  (`crates/store/migrations/0001_init.sql:51`), and the `payer` field of the `session.paid` and `payment.unapplied` webhook payloads kept in `cp.webhooks` (`crates/store/src/lib.rs:771`); the merchant API returns it (`api.rs:338`).
- **Retention position (DB-M10; maintainer's decision of 2026-12-06):** the payer address and the transaction digest are **kept indefinitely**, because the payer address and the digest are public and permanent on the Sui chain: the service holds nothing about a payer that anyone cannot read from the chain, so deleting its copy would protect no one and would remove the merchant's own
  record of what it was paid. There is therefore no deletion path for these two fields, and none is built (the only `DELETE` in the store withdraws an unverified pending claim, `lib.rs:641`). What a person can ask for is a copy and an explanation, which the platform's request process
  gives (`docs/legal/public-drafts/complaints-and-requests.md`, "Chain Payments (P13)"). The merchant's `metadata` and description are the merchant's data and the merchant's to delete (Link in Bio stores its own checkout id only). The platform's processing record, draft 07 P13, still says "6 years as P11" for this data: it must be brought into line with this position (the privacy notice is the maintainer's, outside this audit).
- **Logs:** the session id and the digest on a confirmation, the merchant object on a hold, no client address, no API key, no webhook body; a failed webhook is stored as a class (`timeout`, `connection failed`, `HTTP <status>`) without the address.

#### B.CONF Configuration and values

- **Configuration surface:** `Config::from_env` and `DatabaseSettings::from_env` (one typed value each), documented in the README, `CLAUDE.md` and the deployment README.
- **Values that can carry a credential:** `DATABASE_URL`, `SUI_GRPC_<NETWORK>` and `SUI_GRAPHQL_<NETWORK>` (a URL may carry a key), each merchant's webhook address (a path token), and the key files.
- **Echo sweep (2026-11-26):** every `format!`, `bail!`, `anyhow!`, `tracing` call and `ConfigError` read. `DATABASE_URL` and the node URLs were never echoed by the configuration code. Two real echoes were found: `reqwest` error text names the
  request URL, and it reached the log and the stored payment error (F32); and `merchant add --key-file` printed the stored and given webhook addresses (F33). The rejected `ALLOWED_ORIGINS` entry was repeated in the start-up error (fixed in the same pass).
- **Single source:** the price-source hosts are constants in `prices.rs` (configuration chooses source names, not hosts).
- **Validation:** each value is checked once at start with an error that names the variable.

### F32 — A failed request to a full node or GraphQL endpoint carried the request URL into the log and the stored error
**Severity:** Low   **Disposition:** RESOLVED (2026-11-26, unreleased)
**Where:** `crates/chain-sui/src/lib.rs` (`HttpTransport::post_grpc_web`, `paid_events`).
**Issue:** `reqwest`'s error text includes the URL of the failed request. The full-node and GraphQL URLs are configuration and can carry a key (a node behind an API key), and a failure reached `tracing` (`merchant unreadable`, `reconcile`) and, for a
retryable payment check, the `last_error` column of `cp.payments`.
**Impact:** a credential in a log and in a table; small, because the values are operator-set and the table is the operator's, but both can be shipped or read elsewhere.
**Remediation / evidence:** the errors go through `reqwest::Error::without_url`, which keeps the failure class and drops the URL. `a_failed_request_never_repeats_the_url` sends both kinds of request to an address with a user name, password, path token and query key and
asserts none of them (nor the host) appears in the error text.

### F33 — `merchant add` and `merchant set-webhook` printed webhook addresses whole
**Severity:** Low   **Disposition:** RESOLVED (2026-11-26, unreleased)
**Where:** `crates/cli/src/main.rs` (`webhook_difference`, `set-webhook`).
**Issue:** a merchant's webhook address can carry a token in its path or a key in its query (the table allows any `https://` address). The commands printed the stored and the given addresses in full, to a terminal or a Job log.
**Remediation / evidence:** both name an address by its origin only (`describe_url` in the store crate: scheme, host and port); when only the path or query differs the note says so without showing either. `a_webhook_address_that_differs_only_in_its_secret_part_is_reported_without_showing_it`
and `a_url_is_named_by_its_origin_only` test it.

### F34 — Documentation drift, two unused dependencies and the missing doc lints
**Severity:** Low   **Disposition:** RESOLVED (2026-11-26, unreleased)
**Where:** `chain-payments-core` was a dependency of the store and Sui crates that use nothing from it; every crate lacked doc comments on most items and fields; there was no `CONTRIBUTING.md` and no `Development` section; the audit's deployment status and F31 were
the 2026-11-17 text although 0.0.5 is released; `CHANGELOG.md` had no `Unreleased` section.
**Remediation / evidence:** the dependencies are removed (the build and 52 tests pass); every item is documented and the lints denied; the documents are written; F31 and the deployment status are brought current (0.0.5, digest-pinned in `config/images.yaml`, FU-0130 done).

## Section A — Invariant verification matrix

| # | Invariant | Enforced at | Proven by | Status |
| --- | --- | --- | --- | --- |
| I1 | A claim is confirmed only if the transaction succeeded and emitted `<package>::chain_payments::Paid` (full type) for the quote's merchant, session, nonce, coin, amount, units and reference | `chain-sui::check_response` | `recorded_payment_is_confirmed_and_any_difference_is_not` | HOLDS |
| I2 | A wrong claim of a digest cannot block the right one | PK `(digest, nonce)` (0002); `submit_payment` | `a_wrong_claim_of_a_digest_cannot_block_the_right_one` | HOLDS (F1) |
| I3 | A session is sold once; later payments are recorded, not sold | partial unique index `payments_one_confirmed`; `confirm_payment` | `a_confirmed_payment_pays_the_session_once…`, `a_payment_for_a_cancelled_session_is_recorded_not_sold` | HOLDS (the merchant is told: `payment.unapplied`, F28) |
| I4 | Concurrent settlement reports the true outcome | `Settled::Already` | `a_confirmed_payment_pays_the_session_once…` | HOLDS (F3) |
| I5 | A real payment is never rejected because our node was down | `app::gives_up` | `only_an_unknown_transaction_is_given_up_on` | HOLDS (F2) |
| I6 | Every on-chain payment to a registry merchant is eventually recognised, submitted or not | `worker::reconcile` + `claim_found_payment`; the kit's `sessionStorage` retry | `a_payment_no_checkout_submitted_is_found_from_its_event` | HOLDS (F24) |
| I7 | The quote message equals the Move package's, byte for byte | `quote::QuoteFields::message` | `matches_the_move_package_vectors` (4 messages + signatures) | HOLDS (negatives: F30) |
| I8 | No quote without ≥ 2 agreeing sources within the spread | `price::agree`; `config` (min ≥ 2) | `median_of_agreeing_sources`, `refuses_disagreement_and_too_few`, `a_single_price_source_is_never_enough` | HOLDS |
| I9 | The coin amount is never worth less than the GBP price | `money::pence_to_units` (round up) | `never_short` (proptest), `converts_pounds_to_coin_rounding_up` | HOLDS |
| I10 | A quote is only for an open session, an offered method, within the per-session cap | `App::quote` | `a_checkout_reads_its_session_and_gets_exact_quotes` | HOLDS |
| I11 | Webhooks are signed, timestamped, queued atomically with the change and delivered at least once | `webhook::sign`; `enqueue` in the state transaction; `claim_webhooks` lease | `round_trip_and_tampering`; store webhook tests | HOLDS |
| I12 | Merchant API keys are stored only as hashes; disabled merchants cannot authenticate | `hash_key`, `merchant_by_key` | `keys_are_hashed_and_disabled_merchants_cannot_authenticate` | HOLDS |
| I13 | The merchant API sees only its own sessions | `merchant_session` (`s.merchant_id == m.id`), `cancel_session` (`AND merchant_id`) | `cancel_session` in the cancelled-session test | HOLDS (code-only for the read path) |
| I14 | Public responses never carry merchant metadata | `get_session` builds its response field by field | `a_checkout_reads_its_session…` (`metadata` absent) | HOLDS |
| I15 | Values bound as parameters; no string-built SQL with values | `store` | inspection; every query static | HOLDS (code-only) |
| I16 | Database transport is `verify-full` only (or an explicit local switch) | `DatabaseSettings::parse` | `every_weaker_tls_setting_is_refused` | HOLDS |
| I17 | Least privilege between processes (role and keys) | per-process keys (`config.rs`, Deployments); `read_only_tables=merchants` on the app role; merchant admin as the owner | config tests; provisioner self-check (`provision.sh:399-408`) | HOLDS for keys (F27); PARTIAL for roles: api and worker share one writer role, accepted (F26) |
| I18 | Requests are bounded in size, time and concurrency | `DefaultBodyLimit`; `TimeoutLayer`; `GlobalConcurrencyLimitLayer` | router tests pass through the layers; `limit_tests` proves one limit per process | HOLDS (F6; code-only for the bounds themselves) |
| I19 | No panic on attacker input; no `unsafe` | `forbid(unsafe_code)`; checked arithmetic; `release` `overflow-checks = true`, `panic = "abort"` | clippy; inspection | HOLDS (code-only) |
| I20 | Secrets never in logs or `Debug` | `Signer` Debug prints the public key; `DatabaseSettings` Debug redacts | `the_password_never_appears_in_debug_or_errors` | HOLDS |

## Section B — Supply-chain, publish-authority & capability matrix

### B.1 Dependency & CVE risk

| Dependency | Pinned version | Liveness dependency? | CVE / audit status | Notes |
| --- | --- | --- | --- | --- |
| `access-gate-gateway-core` | `=0.0.33` | verification path (gRPC-web, protobuf, normalisation) | `cargo deny` clean; fuzzed in its repo | the platform's single decoder |
| `ring` | `=0.17.14` | quote and webhook signing; RNG | clean | ed25519 signing; `SystemRandom` |
| `sqlx` | `=0.9.0` (rustls ring webpki) | every request | clean | runtime-checked queries; embedded migrations |
| `axum` / `tower` / `tower-http` | `=0.8.9` / `=0.5.3` / `=0.7.1` | API | clean | timeout and limit layers (F6) |
| `reqwest` / `rustls` | `=0.13.5` / `=0.23.46` | full node, price sources, webhooks | clean | `https_only` on chain and prices; no redirects; no proxy |
| `sha2` | `=0.11.1` | API-key hashing | clean | — |
| Sui full node `fullnode.testnet.sui.io:443` | `SUI_GRPC_TESTNET` | settlement: **retries, never rejects** on error (F2) | public endpoint | Mysten-operated |
| Kraken / Coinbase / CoinGecko public APIs | `PRICE_SOURCES` | quoting: **closed** (no quote) below two answers | — | no key, no user data sent |
| PostgreSQL tier | `services.conf` | everything: readiness fails, liveness stays up | platform | `verify-full` |
| `cargo deny check` at review | — | — | advisories, bans, licences, sources ok | `Cargo.lock` committed |

### B.2 Publish authority, capabilities & secret custody

| Authority / secret | Where held | Custody | Gates | Rotation |
| --- | --- | --- | --- | --- |
| Quote seed | Secret `chain-payments-keys` `quote.key` (SOPS in git) | node + age key | every quote | `new-chain-payments-secrets.sh keys --force`, then `set_quote_key` on each merchant |
| Webhook seed | same Secret, `webhook.key` | same | every webhook | same command; merchants re-read the key (F10) |
| Merchant #1 API key | Secret `chain-payments-merchant-link-in-bio` (both namespaces) | SOPS | Link in Bio's sessions | `merchant rotate-key` |
| DB passwords | `chain-payments-{app,migrate}-db` | SOPS | database | `new-service-db-secret.sh --force` |
| Image publish | quay.io / Docker Hub robot tokens (repository secrets) | GitHub | images | KEY_CUSTODY rows (FU-0013) |
| Cosign signing | keyless (GitHub OIDC) | Sigstore | image signatures | n/a |

#### CI & release integrity

All hold (F23): Actions pinned · least privilege · keyless signing (no registry OIDC for images: robot tokens inventoried in
KEY_CUSTODY) · tag-gated publish (`v*`; `workflow_dispatch` is a dry run) · release gate = CI (`workflow_call`) ·
Dependabot (cargo, docker, actions) · images per the IMG lens · secrets never echoed · no real-funds job (the e2e script is
manual and off CI) · test-only modes: none in the binary (the database tests' insecure switch is an environment variable
that production never sets, and the configuration refuses a plaintext URL without it).

### B.RS-1 Build & release

`cargo fmt --check`, `cargo clippy --all-targets -- -D warnings` and the MSRV job (1.94) run in CI. The image is per the IMG
lens (F22, F23). No crates are published.

### B.SC-1 ID-constant trace

| Location | Network | Value | original-id / published-at | Matches latest |
| --- | --- | --- | --- | --- |
| workspace `methods.json` (both methods) | testnet | package `0x5f67…bc14`, merchant `0x29d6…63f8` | one field for both (F29) | Y (`chain-payments-sui/Published.toml`, version 1; merchant read on-chain 2026-11-17) |
| `crates/chain-sui` tests, `scripts/e2e-testnet.sh` | testnet | `0x5f67…bc14`, TEST merchant `0x30b6…dae8` | both | Y (test-only) |
| `crates/service/tests/api.rs` | testnet | `0x5f67`, `0x30b6` (short, never reaches a chain) | — | n/a |

### B.SC-2 Coupling

| Move item | Service code | Test |
| --- | --- | --- |
| `quote_message` | `QuoteFields::message` | `matches_the_move_package_vectors` |
| `Paid` fields | `check_response` | `recorded_payment_is_confirmed_and_any_difference_is_not` (a real testnet transaction) |
| `pay<T>` arguments (built by the client from this service's quote JSON) | `App::quote` response fields | client audit B.SC-2 |

### B.SC-3 Cross-implementation parity

| Behaviour | Implementation A | Implementation B | Shared vector / test |
| --- | --- | --- | --- |
| Quote message | `chain_payments::quote_message` (Move) | `QuoteFields::message` (Rust) | `tests/vectors.json` = `fixtures/quote-vectors.json` |
| Webhook signature check | `core::webhook::check` | `link-in-bio-service billing::chain_payments::signature_valid` | none shared (each tests its own round trip); suggestion |
| Event-type matching | here (`normalize_move_type`) | the gateways (`consumed_event_type`) | the same core functions |

### B.AUTH-1 Key & credential inventory

| Key / credential | Type | Where held | Who can read it | Rotation · last rotated | Compromise procedure |
| --- | --- | --- | --- | --- | --- |
| `quote.key` | ed25519 seed | Secret, mounted 0440 | the api pod only (F27) | on suspicion · created 2026-11-16 | new key, `set_quote_key` on every merchant, or `set_paused` first |
| `webhook.key` | ed25519 seed | same | the worker pod only (F27) | on suspicion · 2026-11-16 | rotate; restart merchants (F10); merchants refuse old-key signatures at once |
| Merchant API keys | opaque, SHA-256 at rest | merchant backends | the merchant's namespace | on suspicion · 2026-11-16 | `merchant rotate-key`, or set `disabled` |
| DB passwords | password | Secrets | the pods using them (api and worker share `chain-payments-app-db`, accepted: F26) | on suspicion · 2026-11-16 | `new-service-db-secret.sh --force` |

### B.AUTH-2 Client & authorization inventory

| Relation | Type | Scopes granted | Owner | Last reviewed |
| --- | --- | --- | --- | --- |
| API key → merchant | bearer, merchant API (in-cluster) | create, read, cancel the merchant's own sessions | operator (`merchant add`) | 2026-11-17 |
| Session id → session | capability, public API | read, quote, claim for that session | the merchant, who hands it to the buyer | 2026-11-17 |

No OAuth clients and no identity provider. The write path for merchants is the CLI against the database, operator-only.

### B.AUTH-3 Protocol conformance

| Protocol | Spec followed | Deviations | Test pinning the wire shape |
| --- | --- | --- | --- |
| Quote signature | `chain_payments::quote_message` | none | shared vectors |
| Webhook signature | `t=<unix>,ed25519=<b64 sig of "<t>.<body>">` (Stripe-like, asymmetric) | no merchant id in the body (F16) | `round_trip_and_tampering` |

### B.DB-1 Roles and grants

| Role | Process | Database | Schema | Tables | Limits | Evidence |
| --- | --- | --- | --- | --- | --- | --- |
| `chain_payments_migrate` | migrate Job, merchant-add Job | owner | owner of `cp` | DDL + DML | 2 connections, 60 s statements | provisioner (platform); no role test here |
| `chain_payments_app` | api, worker | CONNECT | USAGE `cp` | SELECT/INSERT/UPDATE/DELETE except `merchants` (SELECT only), no TRUNCATE, no DDL | 18 connections (api pool 4 × ≤ 3 replicas + worker 4 = 16), 10 s statements, 30 s idle-in-transaction | `services.conf:72`; provisioner revoke and self-check (`provision.sh:368-376,399-408`); no role test in this repository; one shared writer role accepted (F26) |

### B.DB-2 Schema change process

- A change is a new numbered file in `crates/store/migrations/`, embedded by `sqlx::migrate!` and checksummed. Editing a
  released file is refused at start.
- The `migrate` Job runs as the owner before the workloads roll (`apply.sh`).
- Queries are runtime-checked (`sqlx::query`), so the store tests on the real engine are the compatibility proof.
- 0002 changes a key that only unreleased code used (F1).
- A newer schema than the build is detected by sqlx as an unknown applied version, and `migrate` refuses it.

## Section C — Test-coverage & hermetic/live split

### C.1 Coverage grade — B+ (35/35 on stable against PostgreSQL over TLS)

| Dimension | Assessment |
| --- | --- |
| Happy path | quote (GBP-pegged in the API test, priced via `money`), claim, confirm, webhook queue, expiry, lock |
| Error paths | wrong claim, cancelled session, duplicate payment, settlement race, unknown claim (404), quote cap, disallowed method, bad key (401), validation (422), every TLS downgrade, bad configuration values |
| Boundaries | spread at the limit, too few sources, zero prices, rounding (proptest), oversize identifiers, 4 KiB and 16 KiB bodies (layer only, no test) |
| Security-relevant | the full-type `Paid` match against a recorded real transaction with every single-field difference; shared quote vectors; webhook tampering and age; key hashing; CORS; no cookies |

Not covered by tests:

- the settle path end to end with a mocked chain (only its parts are tested: the store outcomes, `gives_up`, `check_response`);
- timeout and concurrency behaviour;
- webhook delivery against a stub endpoint (backoff, give-up);
- role-forbidden actions (F26).

### C.2 Hermetic vs live

| Path | Hermetic? | Deferred to | Tracking |
| --- | --- | --- | --- |
| Verification of a real transaction | yes (recorded `GetTransaction` response) | live re-check `LIVE_SUI=1 cargo test -p chain-payments-chain-sui live_testnet` | release checklist |
| Full flow with a real payment | no | `scripts/e2e-testnet.sh` (OK 2026-11-16) | before each release |
| Price sources' live formats | recorded 2026-11-16 in `reads_each_sources_live_format` | live quotes on testnet | `ChainPaymentsNoPrice` alert |
| Image, probes, non-root | no | CI `image` job + `smoke.sh` | CI |
| Restore drill of `chain_payments` | no | the platform's restore drills | pre-mainnet (DB-M9) |
| Reconciliation of unsubmitted payments | yes (stand-in GraphQL endpoint) | live: a testnet payment the kit never submitted | FU-0124 (closed) |

## Section D — Deployment-readiness gates

### pre-localnet

- [x] builds; fmt, clippy `-D warnings`, `cargo deny` green; `forbid(unsafe_code)` (F7)
- [x] tests green on the real engine with TLS (35/35); no secrets in source
- [x] no panics on attacker-reachable paths (I19); no string-built SQL with values (I15)
- [x] migrations embedded and checksummed; enumerations check-constrained

### pre-testnet

- [x] timeouts on every outbound call; response bodies bounded; requests bounded (F6)
- [x] full-type event matching; effects status checked; every bound field compared (F12, F4)
- [x] rate limit keyed on the trusted client address (F21); SIGTERM handled (`shutdown_signal`)
- [x] verify-full TLS; credentials only from Secrets; nothing secret in logs (F19)
- [x] readiness fails, liveness stays up, on database loss (F19)
- [x] B.AUTH-1 and B.AUTH-2 inventories complete
- [x] one role per process, least privilege proven by tests (F26, FU-0126) — per-process keys and `merchants` read-only to the app role (provisioner self-check); the shared api/worker writer role is accepted by the maintainer (2026-12-06); live grants not queried
- [x] deployment references the image by digest (F31, FU-0130) — `config/images.yaml` and the overlay pin `sha256:aded8c5a…`, `apply.sh:50-53` refuses a tag; verified 2026-12-06 at 0.0.7
- [x] `SECURITY.md` present and consistent (F8)

### pre-mainnet

- [x] unsubmitted payments reconciled from the chain (F24, FU-0124) — `worker::reconcile`, migration 0004, `api.rs:250` test; verified 2026-12-06 at 0.0.7
- [x] unapplied payments reported to the merchant (F28, OQ1, FU-0127) — migration 0003, `payment.unapplied`; verified 2026-12-06 at 0.0.7
- [x] per-process keys (F27) and roles (F26) — keys per process (F27); roles MITIGATED with the shared writer role accepted (F26); verified 2026-12-06
- [x] package-id split before the first upgrade (F29, FU-0123) — moot: no upgrades, every package fresh and immutable; verified 2026-12-06
- [x] negative shared vectors and a fixture drift check (F30, FU-0128) — `rust-ci.yml:41-48`, ten negatives at `quote.rs:204-212`; verified 2026-12-06
- [ ] mainnet full node chosen (OQ3) and its egress added — BLOCKED: mainnet nodes and their egress are specified, not authored (FU-0058, FU-0103); needs the mainnet publish and an independent provider
- [ ] database in the backup set with an offsite copy; a dated restore drill (DB-M9) — BLOCKED: needs the node; the shared tier is in the backup set, but no dated restore of `chain_payments` is recorded (FU-0027)
- [x] personal-data inventory and deletion path for `payer` and merchant metadata written (DB-M10) — inventory in B.PRIV; retention position stated 2026-12-06: payer address and digest kept indefinitely (public on chain), no deletion path; merchant metadata is the merchant's (B.PRIV)
- [ ] external review — BLOCKED: needs an auditor and funding (FU-0018, ADR-0009)

## Cross-project themes

- **Supply chain & release integrity.** `Cargo.lock` committed; exact crate pins; `cargo deny`; Actions, bases and tools
  pinned; signed, attested images; Dependabot (F23).
- **Wire-format coupling & conformance vectors.** The quote message is shared with the Move package through identical vector
  files, with a drift check in both repositories' CI and ten negative vectors (F30, resolved). The `Paid` event is pinned by a recorded real transaction. The
  webhook format is shared with Link in Bio, with no shared vector (suggestion).
- **On-chain-truth boundary.** A payment counts only after the chain says so. The kit's "confirmed" comes from this service,
  which read the chain. Prices are an off-chain valuation, recorded with each quote.
- **Deployment readiness.** Section D.
- **Chain-access layering & on-chain ID/ABI coupling.** The service reads the chain only by digest, through the platform's
  shared gRPC core. Ids come from `methods.json`, traced to the Move repo (B.SC-1). The split before an upgrade is moot: packages are fresh and immutable (F29).
- **Versioning.** Unreleased; the first tag is 0.0.1 and carries this pass's changes.

## Normative requirements (MUST / MUST NOT)

- MUST confirm a payment only from successful effects and a full-type `Paid` event matching every quote field it carries —
  **holds** (F12, F4).
- MUST NOT let one claim of a digest decide another — **holds** (F1).
- MUST NOT reject a payment because of our own node's unavailability — **holds** (F2).
- MUST eventually recognise every on-chain payment to a registry merchant, submitted or not — **holds** since 2026-11-17 (`worker::reconcile`; F24).
- MUST tell the merchant about every payment it received, including those it cannot sell — **holds** since 2026-11-17 (`payment.unapplied`; F28).
- MUST NOT quote without two agreeing sources — **holds** (F5, F14).
- RS-M1 holds (F7, I19) · RS-M2 n/a (the service verifies no Sui signatures; it signs ed25519 with `ring`) · RS-M3 holds in
  the shared core (fuzzed there) · RS-M4 holds (F6) · RS-M5 holds · RS-M6 holds (single use is SQL row state; the database
  fails closed) · RS-M7 holds (F21) · RS-M8 holds (I20, `shutdown_signal`) · RS-M9 holds for the quote (vectors).
- SC-M1 holds (F29 moot: no upgrades) · SC-M2 holds · SC-M3 holds · SC-M4 holds (u64 parsed from digits;
  normalised addresses) · SC-M5 holds (a full node per network in the method's own network) · SC-M6 n/a · SC-M7 holds
  (digest-first) · SC-M8/M9 n/a · SC-M10 holds.
- AUTH-M1 n/a (opaque keys) · AUTH-M2 holds for the seeds and keys (mounted files), rotation documented · AUTH-M3 n/a ·
  AUTH-M4 n/a (no IdP) · AUTH-M5 holds (I13) · AUTH-M6/M7/M8/M9 n/a · AUTH-M10 holds (uniform `401`; ingress rate
  limit; no credentials logged) · AUTH-M11 n/a for a challenge protocol; the quote is versioned and domain-separated.
- DB-M1 holds · DB-M2 holds (F1 note) · DB-M3 holds with a recorded exception: `merchants` is read-only to the app role, and the api and worker share one writer role, accepted by the maintainer 2026-12-06 (F26) · DB-M4 holds · DB-M5 holds (I14) · DB-M6 holds
  (one sale per session, enumerations) · DB-M7 holds · DB-M8 holds · DB-M9 not yet (pre-mainnet; BLOCKED on the node, FU-0027) · DB-M10 holds as a stated position: payer address and digest kept indefinitely because they are public on chain, no deletion path (B.PRIV, 2026-12-06).
- IMG-M1…M5 hold (F22) · IMG-M6 holds (F31: digest-pinned, `apply.sh` refuses a tag) · IMG-M7/M8 hold in the workflow (unexercised until the first tag).
- OPS-M1 holds for `e2e-testnet.sh` (F9) · OPS-M2 holds (`set -euo pipefail`, shellcheck in CI) · OPS-M7/M8 hold
  (manual, no CI keys).

## Implementation suggestions (SHOULD / MAY)

- SHOULD read each registry merchant on-chain at start and periodically (paused, quote key equal to ours, minimums below our
  quotes, no unexpected pending recipient), and refuse to quote otherwise. This also serves the Move audit's F5.
- SHOULD add a settle test with a mocked transport (`Sui::with_transport`) behind a small trait in `App`, so the whole
  path, races included, is tested.
- SHOULD add `merchantId` to webhook payloads (F16) and publish a shared webhook vector for merchants.
- SHOULD stub a webhook endpoint in tests (backoff, give-up, no redirect).
- MAY record the price sources' sample timestamps, not only the quote time, in the price record.

## Open questions (`OQ#`)

- **OQ1** — DECIDED 2026-11-17 (maintainer): no automatic refunds. The payment is `unapplied` and the merchant gets a
  `payment.unapplied` webhook in the same transaction (migration 0003); the merchant credits it or refunds it by hand.
  Link in Bio credits it. (F28, now RESOLVED in code)
- **OQ2** — DECIDED 2026-11-17: not yet. Merchants are created by the operator only. Self-service merchants are stage 2 of
  the payments-layer plan, and their prerequisites (webhook private-address refusal and verification, a merchant role,
  legal advice) are FU-0133. (F17, F26)
- **OQ3** — DECIDED 2026-11-17: several full nodes per network, which must agree before a payment counts; mainnet requires
  two on different hosts (Mysten's public node and one independent provider). Implemented (`chain_sui::agree`, config
  checks). (F2)

## Risks (residual)

- **A lying full node:** with two nodes (required on mainnet) both must agree, so one lying node cannot credit a payment
  or hide one. Two colluding or both-compromised nodes remain a residual risk; testnet runs on one node.
- **Price sources:** a coordinated 2 % move of every source, or all three down (no quotes).
- **Keys on the node:** custody of the quote and webhook seeds is the platform's (SOPS, age).
- **Link in Bio's trust-on-first-use webhook key:** fetched in-cluster over plain HTTP from the Service (NetworkPolicies
  restrict the path; pinning `webhook_key` in its config is available).

## Re-verification log

- 2026-11-17 — First pass at `678192f` plus this pass's changes:
  - read every crate, the migrations, the CI, the Dockerfile, the deployment (network policy, ingress, Deployments, HPA,
    merchant-add), the database roles, the alerts and Link in Bio's adapter;
  - 35/35 tests on PostgreSQL over TLS; clippy, fmt and `cargo deny` clean;
  - fixed F1–F11 inline (migration 0002, settlement outcomes, verification fields, give-up rule, configuration bound,
    request layers, lint level, SECURITY.md, e2e preflight, runbook, ADR amendment);
  - deferred F24–F31 to FU-0123–FU-0128 and FU-0130;
  - opened OQ1–OQ3.

- 2026-11-26 — Part B documentation pass and first application of the DOCS, RFC, IOP, PRIV and CONF lenses (above, "Part B documentation pass"). Baseline before editing: `cargo test --workspace` (49 passed). Every tracked file annotated to the documentation standard
  (the migrations excluded, with the reason); the doc lints denied; `CONTRIBUTING.md` added; F31 and the deployment status brought current. Found and fixed **F32** (request URLs in full-node errors), **F33** (webhook addresses printed whole) and **F34**
  (drift, unused dependencies). Re-run after editing: fmt, clippy `-D warnings`, `cargo test --workspace` (52 passed). Counts: F1 to F34.

## Pre-save consistency checklist (this pass)

- [x] Section A ↔ findings (I6 GAP → F24; I17 GAP → F26/F27)
- [x] Finding header ↔ body
- [x] Template line
- [x] Closing structure in order
- [x] Open questions stay open
- [x] Section D ↔ dispositions
- [x] Executive summary matches the current dispositions
- [x] Counts re-measured (35 tests; `cargo deny` clean)
- [x] Re-verification log entry
- [x] 2026-11-26 (Part B pass): F32 to F34 added with the DOCS, RFC, IOP, PRIV and CONF lenses in the Template line; F31 current; counts F1 to F34.

- 2026-12-06 — Re-verification against chain-payments-service 0.0.7 (`6fd823e`, CHANGELOG 0.0.7; `config/images.yaml` digest `sha256:aded8c5a…5d7d`). Code, tests, migrations, manifests and workflows were read; the database tests need `TEST_DATABASE_URL` and were not run here, and nothing on the node, the cluster, GitHub or Cloudflare was queried:
  - F24 RESOLVED (FU-0124): `worker.rs:203-250,276-279`, `store/src/lib.rs:536`, migration 0004, `tests/api.rs:250`; kit side `chain-payments-kit/src/ChainCheckout.vue:220-247`;
  - F25 RESOLVED (FU-0125): `api.rs:117,138-148`, `tests/api.rs:180`; the "refuse unknown claims for paid or cancelled sessions" sub-point was not built (stated in F25);
  - F26 re-dispositioned DEFERRED to MITIGATED: `services.conf:72` (`read_only_tables=merchants`), `provision.sh:368-376,399-408`, `merchant-add-cronjob.yaml:66-68` (owner role); the shared api/worker writer role is ACCEPTED (maintainer, 2026-12-06); live grants not queried;
  - F27 RESOLVED (FU-0126): `config.rs:27-34,110-135`, `api-deployment.yaml:79-83,138-143`, `worker-deployment.yaml:73-77,125-130`;
  - F28 re-verified RESOLVED (migration 0003, `lib.rs:689-760,1058-1147`); F29 RESOLVED as moot (`sui.ts:20-23,101,179`, FU-0123/0121/0131); F30 RESOLVED (`rust-ci.yml:41-48`, the pinned commit's vectors `cmp` equal, ten negatives at `quote.rs:204-212`; the CI step itself not run); F31 re-verified (`images.yaml`, overlay digest, `apply.sh:50-53`);
  - DB-M10: B.PRIV now states the retention position (payer address and digest kept indefinitely because public on chain; no deletion path) with where the data sits; the processing record's P13 line "6 years as P11" disagrees and is outside this audit;
  - Section A (I3, I6, I17), B.DB-1, B.AUTH-1, C.2, Section D (eight gates ticked), the MUST rows, the summary and the dispositions line (34 findings: RESOLVED 21 · MITIGATED 2 · ADJUDICATED 1 · Positive 10) updated to match;
  - left open: DB-M9 dated restore drill (BLOCKED, needs the node, FU-0027), mainnet full nodes (OQ3, FU-0058, FU-0103), external review (FU-0018, ADR-0009). The test counts (35, 52) are the earlier figures and were not re-measured.
