---
"@credo-ts/openid4vc": patch
---

The OpenID4VP verifier now keeps the authorization response payload on the verification session when verifying the presentations fails, or when the `verifiedAuthorizationResponseHandler` throws. Before, a session that ended in the `Error` state for one of those reasons had no `authorizationResponsePayload`.
