# Hardcoded shared NATS 'subscriber' credentials in the pump.fun Android app grant full read access to the entire realtime data bus (cross-user wallet data, notifications, and premium market feeds)

- **ID**: PF-2026-0002
- **Platform**: pump-fun
- **Severity**: medium
- **Status**: duplicate
- **Reported**: 2026-11-21
- **Reference**: #1076

## Summary

The public pump.fun Android APK (com.batonresearch.pump v36.0.0) hardcodes four NATS 'subscriber' user/password credentials, one per *.nats.realtime.pump.fun cluster (prod-v2=[redacted-credential], prod-advanced=[redacted-credential], unified-prod=[redacted-credential], multichain-prod=[redacted-credential]). Each is live and grants full '>' wildcard READ subscription access to its bus, exposing cross-user realtime data — per-wallet SOL/token balance changes, positions, following feeds, in-app notification content, and pump.fun's premium market-data feeds — while the ordinary per-user JWT (fact 197) is strictly limited to the user's own alertsFeed.user.<uid>.* namespace. Publish is denied on all four (read-only credential, no injection).

## Impact

**Severity: high.** Worst-case consequence is mass, realtime, cross-user data exposure on a crypto platform: the hardcoded `subscriber` credential exposes, in real time, per-wallet SOL/token balance changes, live positions, who-follows-whom graphs, in-app notification content (titles/bodies/deeplinks), and pump.fun's premium market-data feeds (advanced trade, holder analytics, EVM liquidity/trade events) — to anyone who downloads the public APK and reads one embedded string. This is an account-privacy/confidentiality and trading-intelligence breach (an attacker can copy the live wallets/positions of profitable traders, or surveil a victim's activity), but not direct fund theft: no publish is permitted, so the attacker cannot inject trades, notifications, or balance events, and cannot escalate to write access on any cluster tested. Severity is high rather than critical because it is strictly read-only and requires no privileged account — the "authentication" is a shared public secret shipped to every install.

Rationale for the severity split: the same defect class (hardcoded credential) is present in the other findings (#2 Helius key, #7 RPC gateways, #8 funding gateway, #9 kolscan key), but those are cost-abuse/public-equivalent data. This one is materially different: it crosses the per-user access-control boundary and reads **other users' private realtime data**, so it is graded higher than those.

## Note

Reproduction and raw evidence are kept in the private record.
