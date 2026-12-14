---
'@credo-ts/openid4vc': patch
---

Fixed requesting an `ldp_vc` credential with the OpenID4VCI holder. For this format the holder matched `proof_signing_alg_values_supported` against Linked Data signature suite names, but the `jwt` and `attestation` proof types list JWA signature algorithms there for every credential format. No algorithm was left to sign the proof with, both for an issuer that lists JWA algorithms and for a Draft 11 issuer. The holder now matches the JWA algorithms, as it does for the other formats.
