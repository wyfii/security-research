# Session-revoked JWT still fully accepted by hermes-client-prod.pump.fun notification service (logout revocation bypass)

- **ID**: PF-2026-0014
- **Platform**: pump-fun
- **Severity**: medium
- **Status**: pending
- **Reported**: 2026-11-23

## Summary

A pump.fun 30-day JWT whose session was signed out (frontend-api-v3 returns 401 code=session_revoked) is still accepted by hermes-client-prod.pump.fun, which returns that user's private notification preferences and notification list with HTTP 200. hermes verifies the JWT signature (alg:none/garbage -> 401) and derives identity from the token, but never checks the session-revocation state that frontend-api-v3 enforces — so logout does not terminate access to the notification service for the remaining token lifetime (~30 days). This is a new host in the already-reported fleet-wide revocation-bypass family (relay 2285, intents 2588, livestream 2590, livechat 2813).

## Impact

Business terms: logging out of pump.fun does not terminate access to the notification plane. Anyone holding a copy of a user's JWT (stolen from an Android device/keychain, a proxy log, a leaky third-party, or a phished sign-in signature replayed per finding #108) keeps a working, per-user-authenticated read session against hermes for the token's remaining lifetime — measured at **30 days** (iat `1795405133` → exp `1797997133` = 2,592,000 s). The data reachable is the victim's notification configuration (channel toggles across social/coins/bounties/perps/predictions, quiet-hours settings, follow-trade filters with `minTradeUsd`, topic subscriptions with per-user `shardId`) and their notification list — activity signals that disclose which coins, traders and features the account watches.

**Severity: medium.** Real authentication/revocation bypass with demonstrated access to another user's private account state, but the demonstrated surface is read-only notification metadata; no fund movement, no write action and no account takeover were shown (the notification list for the tested account was empty, see Measured impact). It is the same root cause already reported for other pump.fun hosts, here confirmed on an additional host.

## Note

This finding is under private review. Details are withheld until resolved.
