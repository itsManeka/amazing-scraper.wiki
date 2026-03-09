[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / ExtractCouponProductsResult

# Type Alias: ExtractCouponProductsResult

> **ExtractCouponProductsResult** = \{ `found`: `false`; `sourceAsin`: `string`; \} \| \{ `found`: `true`; `result`: [`CouponResult`](../interfaces/CouponResult.md); \}

Defined in: [src/domain/entities/CouponResult.ts:21](https://github.com/itsManeka/amazing-scraper/blob/bbe41c2aaf934da3fde8b8c07f862f76da9d1620/src/domain/entities/CouponResult.ts#L21)

Discriminated union returned by the use case.
- `found: false` — the source ASIN has no active coupon.
- `found: true`  — coupon found; `result` contains all products.
