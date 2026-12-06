# Session revocation not enforced on intents.pump.fun: signed-out JWT still returns private cross-chain bridge intent and payout records

- **ID**: PF-2026-0015
- **Platform**: pump-fun
- **Severity**: medium
- **Status**: pending
- **Reported**: 2026-11-23

## Summary

pump.fun's frontend-api-v3 revokes a session on POST /auth/logout (401 code=session_revoked), but the same 30-day pump.fun JWT is still accepted by intents.pump.fun, the Solana↔EVM bridge/trade-intent backend: with a token whose session had just been logged out, GET /v1/intents returns the user's private intent list and GET /v1/intents/{id} returns the full intent record (direction, amounts, fee, payout fields) with HTTP 200, while an anonymous request gets 401 and a different account gets 404. Logout therefore does not terminate access to a user's cross-chain bridge/payout records for the remaining token lifetime.

## Impact

A party holding a pump.fun JWT — a stolen/looted device session, a token captured from client storage, or a token obtained through the authentication-replay issue (finding #3) — retains access to that user's cross-chain bridge intent and payout records **after the victim has signed out**. The victim's "logout" gives a false sense of safety: the token is dead on the primary API but live on the intents backend.

Business consequences:

- **Exposure of private financial/transaction data**: per-wallet bridge intent history, trade direction, input/output token, amounts, protocol fee, minimum-out, and payout asset/amount/transaction references — useful for targeting a wallet, tracking a whale, or correlating a user's EVM positions with their Solana identity.
- **Persistence beyond logout**: for the token's full 30-day lifetime (`iat 1795417534` → `exp 1798009534` = 2,592,000 s).
- **No direct fund movement demonstrated**: the exposed `intents` endpoints are read-only in this test; object-level authorization is intact (a different account gets `404`, see verification), so this is single-account data exposure for whoever holds the token, not cross-tenant IDOR.

**Severity: medium** — real and persistent exposure of private per-user financial records after an explicit security action (logout), but gated on already possessing the token and not yielding fund movement.

## Note

This finding is under private review. Details are withheld until resolved.
