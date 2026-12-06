# Unauthenticated creator attribution spoofing on fun-block.pump.fun /agents/create-coin

- **ID**: PF-2026-0007
- **Platform**: pump-fun
- **Severity**: low
- **Status**: dropped
- **Reported**: 2026-11-21

## Summary

fun-block.pump.fun /agents/create-coin (unauthenticated) accepts an attacker-controlled 'creator' wallet that is passed verbatim as the create_v2 'creator' pubkey argument in the platform-built, server-signed coin-creation transaction — decoupled from the 'user' payer/signer — so the created coin's on-chain creator attribution (bonding_curve.creator) and its 5bps creator-fee recipient are set to an arbitrary wallet without that wallet's consent (1/1 spoofed requests produced a signed transaction with creator=victim while user=attacker).

## Impact

Worst-case business consequences (crypto-platform specific):

- **Reputational impersonation / fraud enablement.** An attacker can launch a coin whose on-chain creator is an innocent or trusted address (a project treasury, a celebrity/known wallet, a competitor). Scam/"rug" coins can then be presented to buyers as "created by" that trusted address, lending false legitimacy to the token and amplifying social-engineering scams.
- **Misdirected fee income.** Because `BondingCurve.creator` is the creator-fee recipient and pump global config has `creator_fee_basis_points = 5`, all future trading fees (5 bps) on the coin route to the spoofed address rather than the actual launcher.

Boundary: this does **not** move funds *out* of the victim's wallet. The attacker pays for and signs the creation (the `user` signer is the attacker), and creator fees flow *to* the spoofed address. There is no direct theft or account takeover.

**Severity: low.** Rationale: the demonstrated harm is limited to attribution/identity spoofing and fee-routing misdirection; no unauthorized fund movement, account access, or transaction-control primitive is involved, and the on-chain attribution write was inferred from the program IDL rather than observed on-chain.

## Note

Reproduction and raw evidence are kept in the private record.
