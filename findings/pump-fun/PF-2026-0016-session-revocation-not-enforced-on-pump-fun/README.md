# Session revocation not enforced on pump.fun cross-chain swap relay (/api/relay): signed-out JWT still authorizes quote and reaches swap execute

- **ID**: PF-2026-0016
- **Platform**: pump-fun
- **Severity**: medium
- **Status**: pending
- **Reported**: 2026-11-23

## Summary

pump.fun's main API enforces session revocation (401 code=session_revoked) but the same signed-out JWT is still accepted by the cross-chain swap relay /api/relay (GET rpc/swap/quote → 422 QUOTE_UNAVAILABLE, POST rpc/swap/execute → 400 business validation instead of 401), while anonymous requests get 401 and forged HS256 tokens get 401 "signature verification failed" — logout does not terminate swap-relay access for the remaining 30-day JWT lifetime.

## Impact

**Severity: Medium.**

A user who signs out — or whose session is revoked server-side after a theft report, password/wallet compromise or device loss — still holds a working credential against the pump.fun swap relay: quoting and the mutating execute handler are both reachable until `exp`. On a crypto platform that means the "kill switch" users and support staff rely on after session theft does not cover a trading/swap surface that initiates signed on-chain execution. The realistic worst case is continued unauthorized swap activity from a stolen-but-revoked session (token theft/fund-movement outcome depends on what the attacker can supply as `rawCalls`/signatures, which was not exercised here), plus a false sense of security during incident response (support tells the user "signed out everywhere" while the relay still honours the token).

It is rated **medium**, not high, because: (a) exploitation requires possession of the victim's JWT (the token itself is the stolen artifact; no forgery is possible — signatures are verified); (b) no cross-user data read or fund movement was demonstrated, and a valid but different-account identity was not substituted; (c) the observed relay responses are business/validation errors reached *after* the auth gate, not an end-to-end executed swap. It is more than low because the defect defeats an explicitly implemented revocation control (`session_revoked`) and reaches a state-changing handler.

## Note

This finding is under private review. Details are withheld until resolved.
