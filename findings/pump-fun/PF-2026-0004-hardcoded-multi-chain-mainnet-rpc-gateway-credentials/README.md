# Hardcoded multi-chain mainnet RPC gateway credentials in the pump.fun app bundle (28 live gateways fronting paid Helius/Alchemy/FastNear)

- **ID**: PF-2026-0004
- **Platform**: pump-fun
- **Severity**: low
- **Status**: pending
- **Reported**: 2026-11-21

## Summary

The mainnet pump.fun mobile app bundle hardcodes ~28 multi-chain RPC gateway bearer credentials of the form <chain>-mainnet.pump.fun/<uuid> (solana-mainnet with 4 UUIDs plus 23 EVM + NEAR + Monad). Each is a live Cloudflare Worker (x-worker-version 518d9427…) fronting pump.fun's PAID upstream RPC providers — x-upstream-provider: helius (Solana), alchemy (Ethereum), fastnear (NEAR) — and grants full mainnet read RPC with the UUID as the only credential: a wrong or absent UUID returns HTTP 403 "Unauthorized path", while a valid UUID returns mainnet data (getEpochInfo absoluteSlot 472038156, getAccountInfo full account bytes, getClusterNodes validator IPs, getSignaturesForAddress history, eth_chainId 0x1 on Ethereum). Because access-control-allow-origin is "*", any website (or anyone who extracts the bundle) can route arbitrary RPC traffic through pump.fun's metered paid subscriptions for free — cost abuse / a free multi-chain RPC proxy. No privileged/admin method is exposed (getSlotsPerSegment / getFeeCalculatorForBlockhash → -32601 "Method not found"), so the data returned is public-equivalent chain data rather than access beyond public RPC; the impact is unauthorized use of the platform's paid RPC infrastructure, mirroring finding #92 (hardcoded Helius key) but spanning 28 chains.

## Impact

**Severity: Low** (matches registration).

- **Cost abuse / free multi-chain RPC proxy.** Anyone who extracts the bundle — or any web page, given `Access-Control-Allow-Origin: *` — can issue arbitrary RPC calls against Solana mainnet, 23 EVM chains, NEAR, and Monad using pump.fun's paid Helius/Alchemy/FastNear subscriptions. This lets third parties consume pump.fun's metered/billed RPC quota at no cost to themselves, and launders their traffic behind pump.fun's provider keys/IP reputation.
- **No confidentiality or integrity impact demonstrated.** The gateways expose only public-equivalent chain read data (`getEpochInfo`, `getAccountInfo`, `getClusterNodes`, `getSignaturesForAddress`, `eth_chainId`). No privileged/admin method is exposed: `getSlotsPerSegment` and `getFeeCalculatorForBlockhash` return `-32601 Method not found`. There is no account takeover, no fund movement, and no access to data beyond what a public RPC node already returns.

Rationale for Low rather than Medium/High: the credential grants *public chain data* and infrastructure abuse, not privileged platform state or user funds.

## Note

This finding is under private review. Details are withheld until resolved.
