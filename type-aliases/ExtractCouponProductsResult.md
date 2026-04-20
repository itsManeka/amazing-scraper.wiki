[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / ExtractCouponProductsResult

# Type Alias: ExtractCouponProductsResult

> **ExtractCouponProductsResult** = \{ `found`: `false`; \} \| \{ `found`: `true`; `result`: [`CouponResult`](../interfaces/CouponResult.md); \}

Defined in: [src/domain/entities/CouponResult.ts:20](https://github.com/itsManeka/amazing-scraper/blob/36265a8db36291e6e5e7a64ba1106cad6b297d58/src/domain/entities/CouponResult.ts#L20)

Discriminated union returned by the use case.
- `found: false` — the promotion has no active coupon.
- `found: true`  — coupon found; `result` contains all products.
