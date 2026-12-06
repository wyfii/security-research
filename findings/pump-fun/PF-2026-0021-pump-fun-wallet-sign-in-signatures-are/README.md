# pump.fun wallet sign-in signatures are replayable indefinitely (no timestamp expiry, no nonce, no domain binding)

- **ID**: PF-2026-0021
- **Platform**: pump-fun
- **Severity**: critical
- **Status**: duplicate
- **Reported**: 2026-11-20
- **Reference**: #1069

## Summary

POST https://frontend-api-v3.pump.fun/auth/login (and /auth/register) accepts an ed25519 wallet signature over the generic message "Sign in to pump.fun: <timestamp>" with ANY timestamp — a signature made 24h in the past and one dated 24h in the future were both accepted — and the server keeps no record of used signatures, so replaying the identical request body returns a fresh access_token every time. A captured or phished sign-in signature therefore yields unlimited new 30-day sessions for the victim's pump.fun account.

## Impact

Anyone who obtains a single valid sign-in signature for a registered pump.fun wallet — via a phishing site impersonating pump.fun, a malicious wallet-drainer prompt, a compromised browser extension, a TLS-intercepting proxy, captured proxy/log traffic, or a leaked request from another system — can mint an **unlimited number of new session tokens** for that wallet's pump.fun account, **indefinitely** (a year-old signature still works, because no timestamp window is enforced). This is persistent account takeover of the pump.fun account: the minted token is a normal user JWT (`roles:["user"]`) and carries the same authenticated capability as a legitimate login session.

What that token authorizes on pump.fun's account APIs (profile data, portfolio/referral/PnL data and other account-scoped operations) is accessible to the replayer. The assessment did **not** enumerate reward/payout configuration endpoints, so whether the token alone can redirect or claim payout rewards is **unverified** and must not be assumed. It is also worth stressing what was *not* shown: pump.fun trade actions are wallet-signed, and the stolen JWT was rejected (HTTP 401) by the separate `backend.padre.gg` API, so direct fund movement from the stolen token was not demonstrated.

**Severity: Medium.** Rationale: the defect yields unlimited, long-lived session forgery from one captured signature (high technical impact for account takeover), but it is not exploitable without the attacker first obtaining a valid signature for a registered victim wallet. The boundary checks that *are* in place (signature/address binding) were confirmed, which limits this to a replay/lifetime defect rather than a signature-forgery or full authentication bypass.

## Note

Reproduction and raw evidence are kept in the private record.
