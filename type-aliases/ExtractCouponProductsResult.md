[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / ExtractCouponProductsResult

# Type Alias: ExtractCouponProductsResult

> **ExtractCouponProductsResult** = \{ `found`: `false`; \} \| \{ `found`: `true`; `result`: [`CouponResult`](../interfaces/CouponResult.md); \}

Defined in: [src/domain/entities/CouponResult.ts:20](https://github.com/itsManeka/amazing-scraper/blob/483741d5c8ed5a1e21823f2d535075c29852e74e/src/domain/entities/CouponResult.ts#L20)

Discriminated union returned by the use case.
- `found: false` — the promotion has no active coupon.
- `found: true`  — coupon found; `result` contains all products.
