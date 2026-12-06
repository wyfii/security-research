# Signed-out pump.fun JWT still opens the funding realtime WebSocket (bcr436ofri) and gets a live authenticated session

- **ID**: PF-2026-0017
- **Platform**: pump-fun
- **Severity**: medium
- **Status**: pending
- **Reported**: 2026-11-23

## Summary

pump.fun's funding realtime WebSocket API (wss://bcr436ofri.execute-api.us-east-1.amazonaws.com/prod, the $connect token authorizer referenced by the official Android bundle) verifies the JWT signature but never checks session revocation: a 30-day JWT whose session had genuinely been signed out (frontend-api-v3 returns 401 code=session_revoked for the same token) completes the $connect handshake with HTTP 101 and answers the application-level {"action":"ping"} with {"action":"pong"}. Six of six revoked-token connections were accepted, in 3/3 query-token handshake variants including cross-account userId/wallet overrides, while all 26 header/cookie/subprotocol/non-?token transports returned 401 — so the bypass is revocation-state only, not signature forgery. Per the client module (transactionSocket) this socket is the receive-only channel for the user's onramp/offramp funding transaction events ({transactionId,status,destination,provider}), so a stolen-then-logged-out 30-day token retains an authenticated realtime channel to the victim's funding telemetry for the rest of the token lifetime. Event delivery itself could not be exercised read-only and is marked UNTESTED.

## Impact

**Severity: Medium.**

- **Business consequence:** signing out does not terminate the victim's authenticated realtime funding channel. A leaked, phished or device-resident 30-day JWT keeps an authorized connection to the user's on/off-ramp ("funding") event stream for the remainder of the token lifetime (token payload shows `exp - iat = 2,592,000 s` ≈ 30 days). Per the client source, that channel is the receive path for the user's MoonPay onramp/offramp funding transaction events (`transactionId`, `status`, `destination` wallet, `provider`) and for any future per-user event the backend routes to that `connectionId`.
- **Why not High:** the defect is revocation-state only — signature verification is real (garbage and `alg:none` tokens are rejected with 401), so no token can be forged. No cross-user data, write action or fund movement was observed: the socket answered only `ping`, 13 other action names produced no response and no close, and a 40-second idle revoked socket received 0 server frames. Event delivery was not exercised (read-only assessment, no funding event was triggered), so the concrete data an attacker would see is inferred from the client code, not measured.
- **Crypto-specific harm:** post-logout session abuse on the money-movement (funding) plane — an attacker holding a stolen session retains visibility into the victim's deposit/withdrawal transaction IDs, statuses, destination addresses and providers, which is reconnaissance for payout redirection and targeted phishing, and defeats the user's "sign out everywhere" remediation.
- **This is one host of an already-reported root-cause family** (all confirmed separately, not duplicates: relay `#15`/node 2285, intents `#16`/node 2588, livestream `#17`/node 2590, livechat `#18`/node 2813, hermes `#19`/node 2835). This report adds the **funding realtime (WebSocket) channel**, which none of the prior reports covers.

## Note

This finding is under private review. Details are withheld until resolved.
