# hardcoded-credential

- **ID**: PF-2026-0010
- **Platform**: pump-fun
- **Severity**: low
- **Status**: pending
- **Reported**: 2026-11-20

## Summary

The public trade.padre.gg SPA bundle hardcodes a Helius mainnet RPC API key (58ce4663-b41e-48d4-86a5-7a7c93578645) that the app appends to wss://mainnet.helius-rpc.com/?api-key=..., giving any visitor the platform's RPC credential.

## Impact

- **Business:** The credential authenticates the Padre frontend to Helius' paid mainnet RPC/WebSocket service. A third party who reuses it consumes Padre's quota, inflates its provider bill, and can attribute their own abusive traffic to Padre's account. If the key is exhausted or revoked by the provider, the platform's real-time signature stream (used for order/settlement notifications) degrades for all users.
- **What is *not* demonstrated:** the key is not an account, signing or wallet key, and no request was sent to Helius during this assessment, so the credential's validity, rate limits, permitted RPC methods and any provider-side domain allow-listing remain **unverified**. No unauthorized account access, signing capability, or fund movement follows from this finding.
- **Severity: low.** The secret is a client-side, provider-issued infrastructure key that the browser is architecturally expected to use; real risk is contained if (and only if) the Helius account enforces an origin allow-list and rate limits. If that restriction is absent, the impact shifts to quota theft / cost abuse (medium); this could not be tested without sending traffic to a third-party provider, which was out of scope.

## Note

This finding is under private review. Details are withheld until resolved.
