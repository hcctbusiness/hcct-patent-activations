# Security policy

This repository is a public, hash-only activation registry. Every
manifest and shard is ECDSA P-256 signed by HCCT seller-side tooling;
clients verify signatures against a public key embedded in the
product and ignore unsigned, expired, rolled-back or wrong-product
data. There are no licence codes, customer references or personal
data in this repository, and no private keys.

Please do not open pull requests editing registry files by hand:
hand edits fail signature verification by design.

## Reporting a vulnerability

Report suspected security issues via hcctbusiness.com. Please do
not post licence codes in public issues. If your licence is
reported revoked, expired or not in the registry and you believe
that is wrong, contact your supplier via hcctbusiness.com; your
records remain accessible in every state.
