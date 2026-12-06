# Unauthenticated broken object-level authorization on pump.fun GET /perps/orders/{userId} — any trader's resting HyperCore orders readable anonymously

- **ID**: PF-2026-0018
- **Platform**: pump-fun
- **Severity**: medium
- **Status**: rejected
- **Reported**: 2026-11-23
- **Reference**: #1106

## Summary

frontend-api-v3.pump.fun GET /perps/orders/{userId|walletAddress} requires no authentication and returns any trader's live resting HyperCore orders (limit/TP/SL orders with exact trigger and limit prices, sizes and timestamps) to an anonymous caller, while the sibling GET /perps/twaps/{userId} for the same user enforces owner-only (401 anonymous, 403 "userId is not the session wallet"). Two of two third-party traders selected from the public perps leaderboard returned their real order books anonymously (8 orders, e.g. BTC TP at 63500), and the response is byte-identical when our own JWT is supplied, proving no viewer-object binding. Impact is cross-user trading-strategy disclosure (entry/exit ladder, stop/TP levels) tied to a pump.fun identity; no writes or fund movement exist on the route.

## Impact

**Severity: Medium.**

What an attacker gets, in business terms: a free, unauthenticated, per-identity trading-strategy feed. Iterating over pump.fun perps-leaderboard IDs produces each trader's current exit ladder and entry ladder — the precise prices at which they will buy, take profit and stop out — permanently tied to a pump.fun account and wallet. Crypto-specific consequences:

- **Stop/trigger hunting and front-running.** Published SL/TP trigger prices are the exact liquidity levels a counterparty can push the market into; a perps trader whose stop is at a known price can be deliberately wicked out of the position.
- **Copy-trading / strategy theft at scale.** A scrape of the leaderboard yields a full copyable order book per top trader, including sizes, with no rate-cost beyond ordinary API limits (`X-Ratelimit-Limit: 600`).
- **De-anonymisation.** The route binds a pseudonymous pump.fun userId/wallet to a concrete, time-stamped strategy; combined with the leaderboard it links identity → wallet → positions → exit plan.

Boundaries of the impact: the route is read-only — there is no place-order, cancel or transfer action on it, so **no fund movement, order manipulation or account takeover follows from this finding alone**. Incremental secrecy of the raw fields is also limited because Hyperliquid exposes open orders for any Hyperliquid address via its own public API; what is not public by design is the *mapping* from a pump.fun identity to that trader's live ladder in one unauthenticated call, plus the platform's own deliberate privacy work elsewhere (`GET /perps/price-levels/{coin}` aggregates other users' positions/orders only above a ≥2-wallet minimum and excludes the viewer — a design that would be pointless if per-user orders were intended to be public). The UI panel that consumes `/perps/orders` is labelled "Your resting take-profit, stop-loss and limit orders" and is gated `requiresAuth:true`.

## Note

Reproduction and raw evidence are kept in the private record.
