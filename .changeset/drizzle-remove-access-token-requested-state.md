---
'@credo-ts/drizzle-storage': minor
---

Remove `AccessTokenRequested` from the `OpenId4VcIssuanceSessionState` enum in PostgreSQL, as `@credo-ts/openid4vc` no longer has this issuance session state. The new `0014_remove_access_token_requested_issuance_session_state` migration of the `openid4vc` bundle moves sessions in this state to `Error`. Run the migrations once all instances are upgraded: a previous version of Credo still writes the removed state, which PostgreSQL rejects after the migration. SQLite has no migration, sessions in this state are loaded as `Error`.
