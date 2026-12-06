# broken access control / missing authorization (permissionless finalize/refund state-transition trigger)

- **ID**: PF-2026-0008
- **Platform**: pump-fun
- **Severity**: low
- **Status**: pending
- **Reported**: 2026-11-21

## Summary

pump.fun's bounty finalization path is permissionless and unauthenticated at both layers: the on-chain pump_bounties `finalize_expired` instruction (goGzNYTYkSEe4hUqz6dPmY5uf3CTt36AQAoujXDrKiV, discriminator 15961cb9fcf16d75) declares no authority/payer gate so an arbitrary signer finalizes an eligible bounty identically to the multisig authority (fact #875), and the in-scope HTTP endpoint livestream-api.pump.fun POST /bounties/tasks/{id}/finalize-expired applies no moderator/JWT guard (facts #692/#700/#1539) — but impact is bounded to unauthenticated triggering of the finalize/refund state transition with no attacker-controlled fund movement or payout denial.

## Impact

**Severity: Low.** Unauthenticated triggering of the `finalize_expired` state transition on the pump.fun bounty/reward system.

Worst-case business consequences in a crypto context:

- **Denial / griefing of the refund workflow only.** `finalize_expired` flips an expired, no-decision, zero-submission bounty to `Finalized`, which is precisely the step that enables depositors' pro-rata refunds and emits `BountyFinalizedEvent`. An unauthenticated caller can drive this state change earlier or more often than intended — but the transition is a legitimate one the multisig authority would eventually trigger anyway, so no decision is hijacked.
- **No attacker-controlled fund movement.** The `payer` is never a refund recipient; funds are not routed to the caller.
- **No payout denial on submitted bounties.** A bounty with ≥1 submission rejects `finalize_expired` with custom error `6065 BountyHasSubmissions` ("auto-refund requires a moderator decision") regardless of caller, so an attacker cannot finalize a submitted bounty nor block a moderator's later payout.

The severity is capped at *low* because the missing gate is a *state-transition trigger* defect, not an authorization bypass that yields fund theft, account takeover, reward redirection, or data exposure.

## Note

This finding is under private review. Details are withheld until resolved.
