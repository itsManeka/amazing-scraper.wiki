[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / ExtractCouponProductsResult

# Type Alias: ExtractCouponProductsResult

> **ExtractCouponProductsResult** = \{ `found`: `false`; `sourceAsin`: `string`; \} \| \{ `found`: `true`; `result`: [`CouponResult`](../interfaces/CouponResult.md); \}

Defined in: [src/domain/entities/CouponResult.ts:21](https://github.com/itsManeka/amazing-scraper/blob/823e951cd42ea0db820763476ac6fa1d7aa90cff/src/domain/entities/CouponResult.ts#L21)

Discriminated union returned by the use case.
- `found: false` — the source ASIN has no active coupon.
- `found: true`  — coupon found; `result` contains all products.
