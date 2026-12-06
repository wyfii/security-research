# livestream-api.pump.fun does not enforce session revocation: signed-out JWT still authenticates and reaches the bounty-payout moderator gate

- **ID**: PF-2026-0020
- **Platform**: pump-fun
- **Severity**: medium
- **Status**: pending
- **Reported**: 2026-11-23

## Summary

pump.fun's frontend-api-v3 revokes a session on logout (401 code=session_revoked), but livestream-api.pump.fun — the backend of the staff moderation/bounty console — still authenticates the same signed-out 30-day JWT: GET /bounties/moderation/me returns 200 with the caller's wallet identity, and on GET /bounties/moderation/tasks/awaiting-payout the revoked token clears the authentication guard (86-byte "User is not a bounties moderator") where an anonymous request is stopped at the blanket guard (43-byte "Unauthorized"). A logged-out moderator's token therefore retains access to the bounty payout-moderation plane for the remaining token lifetime; only the database role check stands in the way.

## Impact

A pump.fun JWT is valid for 30 days (`iat 1795417534`, `exp 1798009534`, i.e. 2,592,000 s) and the token payload carries `address`, `userId` and a `roles` claim. Because livestream-api ignores revocation, anyone holding a copy of such a token keeps the service-layer identity of that wallet against the staff console after the legitimate user has logged out — including after a moderator is deprovisioned, if deprovisioning relies on sign-out.

Worst case in crypto-platform terms: a compromised, phished or leaked **moderator/staff** token continues to authenticate to the service that lists bounty tasks awaiting payout (`/bounties/moderation/tasks/awaiting-payout`) and that fronts the payout-moderation actions. Only the database role check (not session revocation) then separates the attacker from the payout queue. The token also carries a `roles` claim, so any code path that trusts that claim instead of re-resolving roles from the database would grant a revoked token the roles it held at mint time.

**Severity: Medium.** Rationale: the defect is unconditional and cleanly reproducible, and it breaks the security expectation of logout on a privileged console backend; but exploitation requires possession of an already-issued token, the privileged outcome could not be executed (no moderator account was available), and the only data actually returned with our ordinary account was the caller's own identity object (the payout queue remained blocked by the DB role check). It is not High because no cross-user data, payout state change or fund movement was demonstrated.

## Note

This finding is under private review. Details are withheld until resolved.
