# hcct-patent-activations — HCCT Patent Licensing activation registry

This repository is the online activation registry for HCCT Patent Licensing. It is
published by HCCT's seller-side tooling and read by the product's
built-in verifier. **Do not edit files here by hand** — every file is
ECDSA P-256 signed, and hand edits fail signature verification and
are ignored by clients (they degrade to "pending online check").

## What is in here (hash-only, by design)

- `manifest.json` — signed registry manifest: product
  (`patent`), monotonic `version`, `generated_at`, 14-day
  `issued_at`/`expires_at` validity, shard `prefix_len`, entry count.
- `shards/<prefix>.json` — signed shards. A client downloads the
  manifest plus exactly one shard, selected by the first hex
  characters of the SHA-256 hash of its licence code.

Entries contain **only** the SHA-256 hash of a licence code, its
status (active/revoked), tier/edition, expiry date, seat count, a
machine-binding hash and a transfer counter. There are no licence
codes, no customer names or references, and no personal data in this
repository. A hash cannot be reversed into a licence code (codes
carry 120 bits of randomness).

## Signing key

- Key ID: `hcct-patent-registry-2026-12`
- Public-key fingerprint (SHA-256 of uncompressed P-256 point):
  `376B:4F0F:418D:8C42:B809:E6F2:9F9F:94C5:F955:EDE2:F708:8BA5:2254:0D81:3B61:EBA2`

The matching public key is embedded in the product. The private key
is held offline by HCCT under dual control and never appears here.

## Freshness

The manifest expires 14 days after publication and is republished at
least weekly. Clients refuse expired, rolled-back or wrong-product
manifests. Revocation takes effect at the next republish and reaches
clients within their cache TTL (1 hour) / recheck cycle.

## Reporting a problem

If your licence code is reported revoked, expired or not in the
registry and you believe that is wrong, contact your supplier via
hcctbusiness.com. Your records remain fully accessible in every
state; this registry never locks your data.
