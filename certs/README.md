# certs/

## `sslcom-tls-issuing-rsa-ca-r1.pem` — dated workaround, added 2026-12-24

**What it is.** The intermediate certificate `SSL.com TLS Issuing RSA CA R1`
(issuer `SSL.com TLS RSA Root CA 2022`, serial `26B9FFE4596FA61E1AF21C63D672748A`,
valid 2022-10-21 to 2032-10-18).

**Why it is here.** `www.nosbih.ba` serves only its leaf certificate
(`CN=*.nosbih.ba`, issued by `SSL.com TLS Issuing RSA CA R1`, notBefore
2026-12-14 15:23 UTC) and does not send the intermediate, so every TLS client
fails with "unable to verify the first certificate". That is what froze the NOS
BiH feeds in `nos_hourly.csv` and `nos_imbalance_15min.csv` from 13-14 Dec 2026
onward: every NOS request failed with `CertificateVerifyError`.

**Where it came from.** Taken on 2026-12-24 from the `CA Issuers` URI in the
leaf's own Authority Information Access extension,
`http://cert.ssl.com/SSL.com-TLS-I-RSA-R1.cer` — the exact pointer the site's
leaf carries — and converted from DER to PEM. Nothing was taken from a download
page or a third-party bundle.

**Provenance checks made before committing it:**

- `openssl verify -partial_chain -CAfile <this file> leaf.pem` returns OK, so
  this certificate's public key verifies the signature on the leaf that
  nosbih.ba actually served.
- Its subject is exactly the issuer named in that leaf:
  `C = US, O = SSL Corporation, CN = SSL.com TLS Issuing RSA CA R1`.
- Its issuer, `SSL.com TLS RSA Root CA 2022`, is already in the runner's system
  trust store, so only the intermediate was missing.
- SHA-256 fingerprint (DER):
  `bfbc39e9fa2b84c9a92337e2344ee2381d8d3d3ae8ea75ef4e48e5807ed80c69`.
  The workflow checks this before every run and fails if it ever changes.
- With `/etc/ssl/certs/ca-certificates.crt` plus this file as the CA bundle,
  `curl https://www.nosbih.ba/` returns 200 with verification on; with system
  roots alone it fails with verify result 20.

**Scope.** Used only as `REQUESTS_CA_BUNDLE` / `CURL_CA_BUNDLE` in the master
job, and only ever alongside the full system root store. Certificate
verification is never disabled, and nothing here trusts an unverified peer.

**When to retire it.** When `curl -sS https://www.nosbih.ba/` verifies with the
system roots alone (exit 0, no `--cacert`), NOS has repaired its chain: delete
this file, delete the two workflow steps that use it, and delete this note. The
master job prints a warning on any run where that check already passes.
