# pump.fun Moderator Management API — internal OpenAPI route map exposed unauthenticated via Swagger UI

- **ID**: PF-2026-0011
- **Platform**: pump-fun
- **Severity**: low
- **Status**: pending
- **Reported**: 2026-11-20

## Summary

The internal pump.fun "Moderator Management API" at https://aws-moderation-prod-api.pump.fun exposes its complete OpenAPI 3.0 route map anonymously via the Swagger UI at /api (spec inlined at /api/swagger-ui-init.js). The spec discloses internal route names, controller/operation names, DTO schemas, and the exact mechanics of the internal-API-key guard on the /internal/* mirror. Cloudflare WAF rule 0.17 blocks the default spec URLs (/api-docs, /api-json) but not /api or /api/swagger-ui-init.js, so the documentation leaks despite the WAF's apparent intent to hide it. The documented endpoints themselves remain authorization-gated (401 "Unauthorized" / 403 "Invalid or missing internal API key"), so this is a documentation/info-disclosure exposure rather than a direct access compromise. Impact (crypto-specific): it anonymously maps pump.fun's moderation/admin control plane (moderator CRUD, role assignment, session/labeling and coin-inference endpoints) and the internal-API-key guard mechanics, materially lowering the reconnaissance cost for targeting the admin plane that governs moderation and reward payouts; no fund movement or account takeover results from this exposure alone.

## Impact

Worst-case business impact: **reconnaissance cost reduction against pump.fun's moderation/admin control plane**. The leaked spec anonymously discloses the full surface that governs moderators and moderation/reward workflows — moderator CRUD (`createModerator`, `updateModerator`, `removeModerator`, `unretireModerator`), role assignment (`addRole` / `removeRole`), labeling-session lifecycle and work allocation, and coin-inference endpoints. It also reveals the exact mechanics of the internal-API-key guard on the `/internal/*` mirror (the `403 "Invalid or missing internal API key"` error and the presence of the `/internal/*` duplicate of the whole moderator-management controller).

This is specifically useful for a crypto platform because the mapped plane is the one that moderates content and can influence reward/payout-relevant decisions. An attacker targeting that plane now knows precisely which routes, parameters, and DTO fields to aim at (e.g. `RefreshSessionDto` discloses `bypassMaintenance`, `isUserManagement`, and `editingModerator` flags, and `createModerator`/`addRole` reveal the shape of the privilege-escalation primitives) instead of having to discover them by enumeration. It does **not** disclose credentials, sessions, or user data, and it does **not** bypass any authorization control.

**Severity: Low** — rationale: this is an information-disclosure of API documentation (not secrets or user data), no endpoint is exposed to anonymous invocation, and no direct harm (data breach / takeover / fund movement) results from the exposure alone. It is reportable because it anonymously discloses internal control-plane architecture that the platform's own WAF appears intended to hide (see below), and it materially aids a subsequent attack against the moderation/reward plane.

## Note

This finding is under private review. Details are withheld until resolved.
