# Session-revocation bypass on livechat.pump.fun: a logged-out 30-day JWT still posts Socket.IO chat messages as the account

- **ID**: PF-2026-0006
- **Platform**: pump-fun
- **Severity**: low
- **Status**: pending
- **Reported**: 2026-11-23

## Summary

pump.fun's frontend-api-v3 revokes a 30-day JWT on logout (401 code=session_revoked), but livechat.pump.fun validates only the JWT signature and ignores the revocation flag: the same signed-out token joins a room as authenticated:true and successfully sends a chat message attributed to the victim account. Extends the known fleet-wide revocation-bypass family (findings 2590 livestream-api, 2588 intents, 2285 relay) to a chat-plane WRITE action.

## Impact

Logout does not terminate the user's access to the chat plane. For the remaining lifetime of the 30-day JWT (the token in the PoC was issued with `exp` = iat + 2,592,000 s), a stolen, phished or otherwise captured token — even one the owner has already signed out — can:

- post chat messages that are attributed to the victim's account (display name, `userAddress`, `userId` all server-derived from the token), enabling impersonation, scam-link / "send me SOL" social engineering, and reputational damage to the victim;
- read the room configuration and the public chat history of any room it joins;
- act as an authenticated participant in rooms (e.g. hand-raise/stage-related events are recognised as the account).

It does **not** grant moderation: `inviteToStage`, `removeFromStage` and `respondToRaiseHand` returned `USER_RESTRICTED` for a non-moderator, and `POST …/config/chat` returned `400 "Only the room streamer can update config"`. No wallet/fund movement and no account takeover beyond the chat plane were demonstrated.

**Severity: low.** The defect is a genuine authentication/session-lifecycle bypass (the exact class the primary API defends against), but the demonstrated post-logout capability is limited to authenticated chat read/write under the victim's identity, with the authorization boundary on moderation and room configuration intact. It extends the already-reported fleet-wide revocation-bypass family (finding #17/2590 `livestream-api`, #16/2588 `intents`, #15/2285 `relay`) to a **chat-plane write** action on a distinct asset, so it is reported separately rather than merged.

## Note

This finding is under private review. Details are withheld until resolved.
