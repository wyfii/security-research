# Hardcoded funding-gateway API key (mapigApiKey) grants unauthenticated MoonPay URL-signing oracle and Robinhood connect-ID generation on funding-mainnet.pump.fun

- **ID**: PF-2026-0012
- **Platform**: pump-fun
- **Severity**: medium
- **Status**: dropped
- **Reported**: 2026-11-21

## Summary

The Android app hardcodes the funding gateway's x-api-key (mapigApiKey=[redacted-key]), which is the sole credential for funding-mainnet.pump.fun/api. With it and nothing else (no wallet JWT, no Privy token, no account), two endpoints that drive real third-party onramp integrations are reachable: POST /v3/moonpay/sign signs arbitrary MoonPay checkout URLs with pump.fun's MoonPay secret (HMAC-SHA256), and POST /v3/robinhood/generate-connect-id returns a real Robinhood Connect session ID for an arbitrary withdrawal_address. The other order-creation/eligibility routes (coinbase/create-order, stripe/onramp/session, crossmint/create-order, onramp/eligibility) correctly require a bearer token, so this is an unauthenticated signing/connect-ID oracle enabling chargeback/carding fraud and merchant-account abuse on pump.fun's paid onramp providers rather than direct fund theft.

## Impact

**Worst case (business terms):** anyone who extracts the public APK can, without any pump.fun account, wallet, or Privy token:

1. **Mint validly-signed MoonPay checkout URLs** attributed to pump.fun's MoonPay merchant account, for *any* destination wallet, amount, and currency. The signature is the integrity control that binds a MoonPay checkout to a wallet/order; producing it server-side with a key-only oracle defeats that binding and lets an attacker use stolen card data (carding) or dispute legitimate charges (chargeback fraud), with the merchant-side losses and MoonPay chargeback liability falling on pump.fun.
2. **Generate Robinhood Connect session IDs** for arbitrary `withdrawal_address` values, abusing pump.fun's Robinhood Connect integration without authorization.

**Severity: Medium.** It is not direct fund theft — a MoonPay checkout still requires the caller to actually pay fiat (or supply stolen card details), and there is no key-only withdraw backend route (withdraw is client-side wallet-signed). The impact is enablement of carding/chargeback fraud and unauthorized use of the platform's paid onramp providers, consistent with the hardcoded-credential class (findings #1213 / #92) but with a stronger consequence because the key unlocks *signing* of third-party checkout payloads rather than only read-only RPC.

## Note

Reproduction and raw evidence are kept in the private record.
