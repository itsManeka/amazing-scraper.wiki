[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / CouponResult

# Interface: CouponResult

Defined in: [src/domain/entities/CouponResult.ts:7](https://github.com/itsManeka/amazing-scraper/blob/483741d5c8ed5a1e21823f2d535075c29852e74e/src/domain/entities/CouponResult.ts#L7)

Final structured result of a coupon product extraction.

## Properties

### metadata?

> `optional` **metadata?**: [`CouponMetadata`](CouponMetadata.md)

Defined in: [src/domain/entities/CouponResult.ts:12](https://github.com/itsManeka/amazing-scraper/blob/483741d5c8ed5a1e21823f2d535075c29852e74e/src/domain/entities/CouponResult.ts#L12)

Coupon promotion metadata (title, description, expiration).

***

### products

> **products**: [`Product`](Product.md)[]

Defined in: [src/domain/entities/CouponResult.ts:10](https://github.com/itsManeka/amazing-scraper/blob/483741d5c8ed5a1e21823f2d535075c29852e74e/src/domain/entities/CouponResult.ts#L10)

***

### promotionId

> **promotionId**: `string`

Defined in: [src/domain/entities/CouponResult.ts:8](https://github.com/itsManeka/amazing-scraper/blob/483741d5c8ed5a1e21823f2d535075c29852e74e/src/domain/entities/CouponResult.ts#L8)

***

### totalProducts

> **totalProducts**: `number`

Defined in: [src/domain/entities/CouponResult.ts:9](https://github.com/itsManeka/amazing-scraper/blob/483741d5c8ed5a1e21823f2d535075c29852e74e/src/domain/entities/CouponResult.ts#L9)
