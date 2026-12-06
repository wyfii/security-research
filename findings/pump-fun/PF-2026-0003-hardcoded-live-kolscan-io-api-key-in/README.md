# Hardcoded live kolscan.io API key in pump.fun Android app — free use of the platform's paid KOL-analytics subscription (cost abuse)

- **ID**: PF-2026-0003
- **Platform**: pump-fun
- **Severity**: low
- **Status**: pending
- **Reported**: 2026-11-21

## Summary

The mainnet pump.fun Android app bundle (com.batonresearch.pump v36.0.0, Hermes JS) hardcodes kolscan.io's API key [redacted-key], which is the sole credential for POST https://api.kolscan.io/api/v1/leaderboard. With the key the endpoint returns real KOL-trader leaderboard rows (wallet_address, name, twitter/telegram, profit, wins, losses); without it — or with a wrong key — it returns HTTP 401 {"error":"Unauthorized"}. Anyone who extracts the APK can therefore consume pump.fun's metered paid kolscan.io subscription for free and read kolscan's KOL analytics — cost abuse mirroring finding #92 (Helius key) and #1213 (RPC gateways).

## Impact

- **Unauthorized cost abuse**: the leaked key lets any party authenticate as the pump.fun-side subscriber of kolscan.io and drive traffic through its paid/metered analytics plan, at the platform's expense. Since there is no per-user binding (the `x-api-key` is the only credential and is static in the bundle), the platform cannot attribute or stop this consumption.
- **Exposure of paid KOL analytics**: the endpoint returns real KOL-trader leaderboard data (wallet addresses, names, Twitter/Telegram, profit, wins, losses) that the platform otherwise gates behind a paid subscription; the leaked key bypasses that gate.
- **Severity: Low.** The data returned is third-party leaderboard analytics (not user funds, private keys, or admin capability), and the primary harm is monetary/subscription abuse plus disclosure of KOL analytics — not account takeover, fund theft, or code execution. This mirrors the already-confirmed low-severity hardcoded-key findings #92 and #1213.

## Note

This finding is under private review. Details are withheld until resolved.
