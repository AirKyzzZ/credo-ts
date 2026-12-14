---
'@credo-ts/openid4vc': minor
---

Breaking: the `AccessTokenRequested` issuance session state is removed. The token endpoint now moves the session straight to `AccessTokenCreated` in one write, under the record lock that already stops two token requests from using the same code. The `OpenId4VcIssuanceSessionStateChangedEvent` for `AccessTokenRequested` is no longer emitted, and the `previousState` of the event for `AccessTokenCreated` is now `OfferCreated`, `OfferUriRetrieved` or `AuthorizationGranted`. Apps that wait for `AccessTokenRequested` should wait for `AccessTokenCreated` instead.

When creating the token response fails, the session now stays in its previous state, so the wallet can retry the token request. Before, the session stayed in `AccessTokenRequested` and the code could not be used again. Stored sessions in the `AccessTokenRequested` state are loaded as `Error`.
