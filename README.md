# fimozikroot public license catalog

`keys.json` lists SHA-256 digests of random license tokens, their durations and prices. It does **not** contain the usable tokens. `keys.sig` is an Ed25519 signature over the **exact bytes** of `keys.json` (including its final newline); `public-key.b64` contains the 32-byte public verification key.

Durations start only after first activation and are enforced by a separate server-side activation ledger. This GitHub repository is read-only to the client and cannot record first activation by itself. A public catalog is **not** a payment service or a guarantee against patching a client binary.

Current allocation: 101 distinct tokens: 1 free trial for 1 day, 2 keys for 7 days at 30 RUB, 1 key for 30 days at 100 RUB, and 97 keys for 30 days at 300 RUB. The trial's `label` is public metadata, **not** the token itself.

Never commit `issued-keys.csv` or `catalog-signing-private.pem`. Keep backup copies of both private files outside this repository; losing the signing key prevents authorized catalog updates, and losing the CSV prevents distributing the issued tokens.
