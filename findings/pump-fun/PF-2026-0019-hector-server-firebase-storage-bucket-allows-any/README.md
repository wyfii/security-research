# [redacted-project] Firebase Storage bucket allows any anonymous-auth user to list, read, overwrite and host arbitrary objects (app.padre.gg backend)

- **ID**: PF-2026-0019
- **Platform**: pump-fun
- **Severity**: medium
- **Status**: submitted
- **Reported**: 2026-11-23
- **Reference**: #1130

## Summary

The Firebase project named in app.padre.gg's production bundle ([redacted-project]) has Anonymous Auth enabled and Storage rules that grant every authenticated user — and anyone can mint an anonymous account with the public web apiKey — full list/read/write access to the bucket [redacted-bucket]. A fresh anonymous account listed all 37 objects (unauth list = 403), read another principal's object (users/admin-profile/avatar.html), overwrote that object and restored it, created new objects, and obtained downloadTokens that make every object publicly readable; uploaded text/html is served inline as text/html from firebasestorage.googleapis.com. No App Check token was required. The bucket currently holds only prior security-test artifacts (no user/wallet/PnL data), so the demonstrated impact is unauthorized read/modify of production storage plus a content-hosting/phishing primitive on a Google-owned origin, not mass data exposure. RTDB and Firestore rules deny every authenticated read path (explicit negatives).

## Impact

Business consequences for this crypto platform (Padre / `app.padre.gg` trading front-end whose production bundle exposes this project):

- **Unauthorized read of production storage.** Any Internet user can obtain a valid Firebase identity in seconds from the public `apiKey` and then enumerate and download the project's entire Storage bucket, including objects under `users/<uid>/…`. Today the bucket holds only earlier security-test artifacts (see Measured impact), but the rule is the same one that would apply to real user uploads (avatars, exported PnL cards, support attachments) once stored there.
- **Unauthorized modification / destructive overwrite.** The same identity can overwrite *any existing object*, including objects created by other principals. On a production bucket this permits defacement, replacing user-visible media, and planting malicious content in a namespace (`users/admin-profile/…`) that the application may render.
- **Content-hosting / phishing primitive on a Google-owned origin.** The attacker can upload arbitrary HTML/JS/SVG and obtain a public `firebasestorage.googleapis.com` URL served with `Content-Type: text/html`, `Content-Disposition: inline` and **no CSP**. Because the host is `*.googleapis.com`, such links carry high perceived trust and are frequently allow-listed by mail filters and SSO/URL-reputation controls — a credible phishing / malware-staging channel branded against Padre. The bucket already contains a `service-worker.js` and several `*.html` objects. Service-worker registration from this path was **not tested**, so any persistent client-side-control claim would be unverified.
- **Credit/cost abuse.** The bucket belongs to the platform's paid Google Cloud project; unbounded attacker uploads consume Storage/egress quota billed to the owner.

Severity: **Medium**. The access-control defect itself is severe (no privilege required beyond a public credential, full list/read/write), but its measured confidentiality impact is currently bounded: the bucket contains **0 real user records** — all 37 objects are markers left by earlier security testing. No path from Storage into RTDB, Firestore or the trading backend was found (both deny every authenticated read path). The remaining impact is real unauthorized modification of production storage plus a ready-made phishing/hosting primitive on a trusted Google origin, which is why this is not rated Low.

## Note

This finding is under private review. Details are withheld until resolved.
