# Pump AMM boost_buy_and_burn double-counts boost-vault SOL (phantom virtualQuoteReserves) — sellers overpaid 20.69% out of real pool liquidity

- **ID**: PF-2026-0022
- **Platform**: pump-fun
- **Severity**: critical
- **Status**: duplicate
- **Reported**: 2026-11-23
- **Reference**: #1083

## Summary

In the deployed devnet Pump AMM program (pAMMBay6oceH9fJKBRHGP5D4bD4sWpmSwMn52FMfXEA), boost_buy_and_burn takes the Pool account READ-ONLY, moves the boost-vault SOL into the real pool quote vault and burns base, but never decrements pool.virtualQuoteReserves. On pool E7W4dAZP… (boost vault funded with 172,772,586 lamports = 20.69% of migrated SOL) a chained replay of the program's own instruction plus a normal sell shows the seller paid exactly (Q_real+V)/Q_real = +20.690% over the real-reserve entitlement: 989,457 lamports excess on a 1e12-base sale, 62,856,847 on 1e14, and 140,289,034 on a 79.3%-of-supply sale that leaves the real quote vault with only 6,519,175 lamports. The excess is value taken from the pool's locked liquidity by an unprivileged holder once the protocol executes the boost; no permissionless path (init_boost, vault donation, deposit/withdraw) can create or resync the divergence. Trigger precondition: the protocol's authority-gated boost spend — the extraction itself needs no privilege.

## Impact

Once the protocol executes the earmarked boost spend on a funded pool, the pool permanently quotes its quote reserve at `Q_real + V` while only `Q_real` SOL actually backs it. An unprivileged seller then removes ~20.69% more SOL than the pool's real reserves can honour; the difference comes directly from LP/protocol liquidity, not from the seller's own value.

Concretely, on the observed pool the boost is 172,772,586 lamports = 20.69% of the migrated real quote reserve (835,053,590). Every sell pays `V/(Q_real+V)` = 20.690% of the payout as phantom value. A single 79.3%-supply sale extracted 140,289,034 lamports of excess and left the real quote vault at **6,519,175 lamports** while 964,530,939,240,093 base units (~96.45% of the 1e15 supply) remained in the pool — i.e. remaining holders are left holding tokens against an effectively drained SOL side.

**Severity: high.** Rationale: direct, repeatable loss of pool funds to any unprivileged holder, quantified at 20.69% of every payout and capable of insolvency of the quote side; no special access is needed for extraction. It is not "critical" in the RCE/account-takeover sense, it requires the protocol to execute the boost first, and the affected binary is a devnet deployment whose mainnet equivalence is unverified.

## Note

Reproduction and raw evidence are kept in the private record.
