# Security research — track record

Findings from authorized security research. Closed issues are documented; open ones are listed by ID only.

| ID | Platform | Severity | Status | Ref | Reported | Title |
| --- | --- | --- | --- | --- | --- | --- |
| PF-2026-0002 | pump-fun | medium | **duplicate** | #1076 | 2026-11-21 | Hardcoded shared NATS 'subscriber' credentials in the pump.fun Android app grant full read access to the entire realtime data bus (cross-user wallet data, notifications, and premium market feeds) |
| PF-2026-0022 | pump-fun | critical | **duplicate** | #1083 | 2026-11-23 | Pump AMM boost_buy_and_burn double-counts boost-vault SOL (phantom virtualQuoteReserves) — sellers overpaid 20.69% out of real pool liquidity |
| PF-2026-0012 | pump-fun | medium | **dropped** | — | 2026-11-21 | Hardcoded funding-gateway API key (mapigApiKey) grants unauthenticated MoonPay URL-signing oracle and Robinhood connect-ID generation on funding-mainnet.pump.fun |
| PF-2026-0014 | pump-fun | medium | **pending** | — | 2026-11-23 | _under private review_ |
| PF-2026-0015 | pump-fun | medium | **pending** | — | 2026-11-23 | _under private review_ |
| PF-2026-0016 | pump-fun | medium | **pending** | — | 2026-11-23 | _under private review_ |
| PF-2026-0017 | pump-fun | medium | **pending** | — | 2026-11-23 | _under private review_ |
| PF-2026-0018 | pump-fun | medium | **rejected** | #1106 | 2026-11-23 | Unauthenticated broken object-level authorization on pump.fun GET /perps/orders/{userId} — any trader's resting HyperCore orders readable anonymously |
| PF-2026-0019 | pump-fun | medium | **submitted** | #1130 | 2026-11-23 | _under private review_ |
| PF-2026-0020 | pump-fun | medium | **pending** | — | 2026-11-23 | _under private review_ |
| PF-2026-0021 | pump-fun | critical | **duplicate** | #1069 | 2026-11-20 | pump.fun wallet sign-in signatures are replayable indefinitely (no timestamp expiry, no nonce, no domain binding) |
| PF-2026-0003 | pump-fun | low | **pending** | — | 2026-11-21 | _under private review_ |
| PF-2026-0004 | pump-fun | low | **pending** | — | 2026-11-21 | _under private review_ |
| PF-2026-0006 | pump-fun | low | **pending** | — | 2026-11-23 | _under private review_ |
| PF-2026-0007 | pump-fun | low | **dropped** | — | 2026-11-21 | Unauthenticated creator attribution spoofing on fun-block.pump.fun /agents/create-coin |
| PF-2026-0008 | pump-fun | low | **pending** | — | 2026-11-21 | _under private review_ |
| PF-2026-0009 | pump-fun | low | **pending** | — | 2026-11-20 | _under private review_ |
| PF-2026-0010 | pump-fun | low | **pending** | — | 2026-11-20 | _under private review_ |
| PF-2026-0011 | pump-fun | low | **pending** | — | 2026-11-20 | _under private review_ |

_19 findings tracked · 6 documented · 13 embargoed._
