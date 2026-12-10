# Changelog

## Unreleased

- Verifier fork d641690: upstream dependency updates merged in (#102).
- Passport service: `ws` held at 8.23.0 (an `overrides` entry), fixing CVE-2026-140009 in the copies that viem and the ZKPassport SDK pulled in (8.21.0, 8.22.0), found by the image scan.
- Verifier fork e74c3d2: upstream release 0.6.0 merged in (pylongfellow 0.9.0; a proof whose device-signed part carries extra data is now refused).
- Verifier fork f6f8ffa: upstream #97 merged in, so a trust-list download that answers with a redirect is refused (in the fork, for every list it fetches).
- Verifier fork d12dc11: upstream #98 merged in, so every https list the verifier fetches (ETSI list, list of trusted lists, VICAL) has a 30-second timeout and a 16 MiB limit, and a failed fetch stops startup with a clear error.
- Verifier fork ef89d45: upstream #94 merged in (an `etsi_xml` source can require the list's signature from named signers, `etsi_xml_signers`, and a list past its `NextUpdate` is refused). The example config uses PEM certificates, so nothing changes for it.
- Verifier fork aa936c7: its image now installs Debian's security updates when built (6 high advisories, among them libpam CVE-2025-6020, found by the fork's weekly Audit).
- Verifier fork 51243bc: upstream #92 merged in, so a trust anchor outside its own validity period no longer vouches for the certificates it issued (`--check-cert` reports the same).
- The finish steps (`/api/finish`, `/api/passport/finish`, and the `AgeGate` and `PassportGate` `/finish` routes) answer a body that is valid JSON but not an object (a list, a string, a number) like an empty one, instead of failing with a server error. Removes `tmp/age_gate_placeholder.py`, added by mistake.
- `scripts/go-public.ps1` refuses to put the site online while demo mode is on or the
  verifier trusts its own public test CA (`test-anchor.pem`, found by SHA-256 in any file in
  the certs folder): the test credential it signs, with its private key, is public in the
  verifier repository, so anyone could pass the check with `wallet_demo.py`. A new
  `go-public-guard` job tests the refusal and the clean case. The README's fake-wallet steps
  say to move the test CA out again afterwards. The tests workflow no longer runs for the
  deleted `refresh-images` branch.
- A pass now ends: it lasts `PASS_HOURS` (default 12; `pass_hours` on `AgeGate` and
  `PassportGate`), and the cookie records when (`adult_until`, or `<session_key>_until` in the
  package). Before, a copied "passed" cookie let anyone in for ever. Cookies from before this
  change count as no pass, so visitors check once more.
- Payments fail closed: an invoice without an amount from the checkout server is never
  offered, and a paid webhook unlocks nothing unless the recorded amount, the webhook's
  amounts and the checkout server's own amount all agree. Before, an invoice recorded without
  an amount skipped the amount check.
- `scripts/eu-test-issuers.ps1` (with `scripts/eu_test_issuers.py`, run in the verifier's image) takes approved test issuers from the EU's signed Age Verification acceptance list: both EU lists' signatures are checked against pinned signers, a list past its `NextUpdate` is refused, issuers on the production list are never written, and only the EU reference test CA is approved unless `-Also` names another. A weekly `eu-test-issuers` workflow runs it against the live lists and the captured ones.
- Verifier fork 4563c7e (upstream #88 merged in: an `etsi_xml` trust source now loads only age-attestation services). The example config uses PEM certificates, so nothing changes for it.
- Docs brought up to date: the README now says the ZKP-friendly licence and Photo ID work and how
  to accept several kinds; finding a refused certificate uses the verifier's `untrusted_issuer`
  log line and `--check-cert` instead of patching the container; the trust-list and
  "no detail" known problems reflect the fork. `docs/CREDENTIAL-SIZE.md` was remeasured
  (62-field limit unchanged; the nested-field crash is fixed in pylongfellow 0.8.0) and
  roadmap M4 is marked done. `scripts/zkdemo.py` and `scripts/measure_mso_limit.py` load the
  circuit through the verifier's own loader, since pylongfellow 0.8.0 removed
  `mdoc.CircuitSpec` and both scripts had stopped working.
- `scripts/update.ps1` updates in one step: git pull, pull and build every image in every
  profile, and recreate exactly the containers that were running. Plain `docker compose build`
  skipped the passport service (it is in a profile), so it could stay on an old image. The e2e
  workflow runs the script and checks the passport container ends up on the freshly built image.
- Images refreshed after a vulnerability scan: the site on python:3.13-slim 3.13.18 with pip
  removed after install, the passport service on Bun 1.4.5 (was 1.3.8), Caddy 2.11.9 (was
  2.10.2, which had a critical advisory), the current lightwalletd build, the upstream verifier
  0.5.0 build, and the verifier fork 0739618 (no pip or setuptools in the image). A new `images`
  job in the tests workflow scans the site and passport images every week and on every push,
  reports on every pinned third-party image, and checks the Caddyfile with the pinned Caddy.
  Details in docs/VERIFIER-MAINTENANCE.md (2026-11-19).
- A standalone verification service (`agecheck.service`, `docs/SERVICE.md`) for sites in any
  language: the site sends the visitor to it with a one-time code and gets back a signed, 120-second
  "over 18" token bound to its origin and that code. `examples/node-site` checks it in Node with no
  dependencies. Compose profile `service`. The e2e CI workflow now also runs it end to end.
- The rate limiter moved to `agecheck.ratelimit`, shared by the site and the service.
- The verifier is the fork on upstream 0.5.0 (pylongfellow 0.8.0, which fixes the prover crash on
  licence data, pylongfellow#82). The example verifier config logs at debug level, so refused
  certificates are shown.
- The own-node setup runs Zebra 7.1.0. 7.0.0 is out of support and restarted in a loop.
- The passport service uses ZKPassport SDK 0.21.0 (was 0.19.2). 0.19.2 could not check proofs from
  ZKPassport circuits 0.22.0 and later, which current apps make; 0.21.0 also binds a proof set to one
  passport and refuses camera-read credentials unless a site allows them.
- The verifier image is the fork with upstream #78 merged and VICAL issuer lists (fork `fa08b9d`).
- The e2e test phone uses a newer zkpassport-packages, because ZKPassport's test registry now also
  holds Aadhaar certificates that the old one could not count.

## 0.2.0 (2026-10-31)

Still a test-only demo: test certificates, mock passports, Zcash testnet. Highlights:

- **Passports:** an optional ZKPassport route, with proofs tied to one check and refused on replay, also as a drop-in `PassportGate` for any Flask site.
- **Payments you can verify:** ZecCheckout can read the chain through your own Zebra node and lightwalletd; tested with a real shielded testnet payment.
- **Security:** an internal self-review (38 attacks, three low findings fixed), a threat model, every dependency pinned, the verifier fork patched for five known vulnerabilities, and CI that audits packages and runs the passport end-to-end check.
- **Running it for real:** HTTPS with Caddy on a real domain, shared state that survives restarts and several workers, pages that fit phones.
- **Findings shared upstream:** the credential size limit measured and a Longfellow prover crash reported (longfellow-zk#221).

All changes, newest first:

- Optional passport route: `/passport` lets a visitor prove 18+ with the ZKPassport app (QR code or link). The new `passport/` service checks the proofs locally (never through ZKPassport's API), rebuilds the query itself and drops ZKPassport's per-site identifier. Off unless `PASSPORT_URL` is set; dev mode (mock passports only) by default. Only the passport page may open WebSocket connections (to ZKPassport's relay).
- Pages fit phones: every page gets a viewport tag, a title and one stylesheet served from the site (`static/site.css`, light and dark), allowed by `style-src 'self'` with no inline styles.
- `docker-compose.https.yml`, `Caddyfile` and `docs/HTTPS.md`: HTTPS on a real domain with Caddy (automatic certificates, HSTS, secure cookies, no access log, the site reachable only through the proxy).
- CI runs the passport end-to-end check (`.github/workflows/e2e.yml`) on every push to main and weekly, against the site and the reusable `PassportGate`.
- Payments checked against our own node (roadmap M2): Tested 2026-10-30: with `ZC_LIGHTWALLETD` pointing at our node, a 0.001 TAZ shielded payment from Zingo was detected and marked paid, and the site recorded it, with no public chain server in the path.
- `docs/SELF-REVIEW.md`: an internal self-review, 38 attacks against the running stack. Fixes: the CSP nonce goes only into the site's own scripts; the gates refuse control characters and backslashes in redirect targets; the passport service refuses proof sets with repeated or missing pieces.
- `docs/CREDENTIAL-SIZE.md` and `scripts/measure_mso_limit.py`: why larger credentials fail (a 2,533-byte MSO, about 62 fields), and a C++ prover crash on nested fields. Corrects the README, which blamed portraits.
- `docs/VERIFIER-MAINTENANCE.md`: the routine for keeping the verifier fork safe, and its first run. CI now audits the site's and the passport service's packages weekly.
- `agecheck.flask_passport.PassportGate`: the passport check as a drop-in Flask blueprint, sharing its pass with `AgeGate`; `examples/passport_site.py` offers both. The scope record and service client moved to `agecheck.passport`, which the site now uses too.
- The stack now runs our verifier fork by default (upstream has not responded to its fixes); `docker-compose.upstream.yml` runs upstream's image for comparison and replaces `docker-compose.fork.yml`.
- Rate limits are kept in a SQLite file under Compose (`RATE_LIMIT_DB`), shared by every worker and kept across restarts. It holds an HMAC of each address under `SECRET_KEY`, never the address, and overwrites deleted rows.
- Used passport scopes are kept in a SQLite file under Compose (`PASSPORT_SCOPES_DB`), so a restart cannot give a used check a second try.
- `docs/THREAT-MODEL.md` and `docs/ROADMAP.md`: the whole system's threats and gaps, and funded milestones.
- A passport visit's scope is now recorded on the server when tried, so resending an old session cookie cannot reuse it, and it expires after 15 minutes. Found by the new `scripts/e2e.ps1`, which checks the passport route end to end with mock passports.
- Every dependency is pinned to what was tested (image digests, `requirements-site.txt`, `passport/bun.lock`, the ZKPassport commit the test phone uses); CI also builds the passport service and the site image.
- Passport proofs are tied to the visit that asked for them: every `/passport` visit gets its own random scope, usable once, so a captured proof cannot be replayed in another session.
- `scripts/go-public.ps1` puts the stack on a temporary public https address (Cloudflare quick tunnel) for testing, and `-Stop` puts it back. New `TRUST_PROXY=1` setting reads the visitor address from the proxy header for rate limiting. Compose now passes `SITE_ORIGIN`, `SESSION_COOKIE_SECURE`, `TRUST_PROXY`, `RATE_LIMIT_PER_MIN` and `INVOICE_RETENTION_DAYS` through from `.env`.
- Invoices untouched for 30 days are deleted (`INVOICE_RETENTION_DAYS`, 0 keeps them). Older invoice files are upgraded in place.
- The payment page asks visitors to pay from a shielded balance, and the privacy page says the verifier sees which organisation issued the credential.
- Logging out now clears the whole session cookie, including the invoice number. Before, a paid invoice stayed in the cookie, so the next person on a shared browser who passed the age check got in without paying, and their visit was tied to the previous person's.

## 0.1.0

- First release of the age-check client (`AgeVerifier`, `is_verified`, `VerifierError`).
- Flask demo site with a members page gated by a zero-knowledge over-18 check.
- Works end to end with a real Android wallet (Multipaz Test App, Age Verification document) and with a fake wallet in demo mode.
- Known limits: only the `eu.europa.ec.av.1` document type is accepted; the verifier is experimental; demo certificates are for local testing only.