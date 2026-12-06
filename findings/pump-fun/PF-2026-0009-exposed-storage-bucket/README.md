# exposed-storage-bucket

- **ID**: PF-2026-0009
- **Platform**: pump-fun
- **Severity**: low
- **Status**: pending
- **Reported**: 2026-11-20

## Summary

Unauthenticated Google Cloud Storage bucket listing on cards.padre.gg (bucket padre-pnl-flex, all user PnL card images) and thumbnails.padre.gg (bucket token-thumbnails), exposing every object key; anonymous writes are denied.

## Impact

- **Confidentiality of a user-content store:** every user PnL card image filename (UUID) is enumerable, one page of 1,000 keys per request, with `NextMarker` pagination allowing full enumeration. The objects themselves are readable without authentication.
- **Business consequence:** the card images are marketing/social artifacts assembled from a user's position data (PnL, Position, Total Bought, Total Sold, token symbol as rendered). Exposing the index enables bulk harvesting of the whole card corpus and correlation of which UUID cards exist and when they were generated (`LastModified` per key). It does not, per the sampled image, expose usernames or wallet addresses, so account takeover or wallet compromise is not demonstrated from this finding.
- **Token-thumbnails** exposes the mint-address space as object keys (`<chain>-0x<40 hex>`), which is largely derivable from public chain data anyway.
- **Severity: low.** Rationale: unauthenticated bulk listing of two production buckets is a real confidentiality/architectural defect worth fixing, but the evidence shows the listed content is user-card imagery and public token art, no credential or directly identifying data was found, anonymous writes/deletes fail, and the listing is bucket-specific rather than account-wide.

## Note

This finding is under private review. Details are withheld until resolved.
