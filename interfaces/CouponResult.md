[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / CouponResult

# Interface: CouponResult

Defined in: [src/domain/entities/CouponResult.ts:7](https://github.com/itsManeka/amazing-scraper/blob/bbe41c2aaf934da3fde8b8c07f862f76da9d1620/src/domain/entities/CouponResult.ts#L7)

Final structured result of a coupon product extraction.

## Properties

### metadata?

> `optional` **metadata**: [`CouponMetadata`](CouponMetadata.md)

Defined in: [src/domain/entities/CouponResult.ts:13](https://github.com/itsManeka/amazing-scraper/blob/bbe41c2aaf934da3fde8b8c07f862f76da9d1620/src/domain/entities/CouponResult.ts#L13)

Coupon promotion metadata (title, description, expiration).

***

### products

> **products**: [`Product`](Product.md)[]

Defined in: [src/domain/entities/CouponResult.ts:11](https://github.com/itsManeka/amazing-scraper/blob/bbe41c2aaf934da3fde8b8c07f862f76da9d1620/src/domain/entities/CouponResult.ts#L11)

***

### promotionId

> **promotionId**: `string`

Defined in: [src/domain/entities/CouponResult.ts:8](https://github.com/itsManeka/amazing-scraper/blob/bbe41c2aaf934da3fde8b8c07f862f76da9d1620/src/domain/entities/CouponResult.ts#L8)

***

### sourceAsin

> **sourceAsin**: `string`

Defined in: [src/domain/entities/CouponResult.ts:9](https://github.com/itsManeka/amazing-scraper/blob/bbe41c2aaf934da3fde8b8c07f862f76da9d1620/src/domain/entities/CouponResult.ts#L9)

***

### totalProducts

> **totalProducts**: `number`

Defined in: [src/domain/entities/CouponResult.ts:10](https://github.com/itsManeka/amazing-scraper/blob/bbe41c2aaf934da3fde8b8c07f862f76da9d1620/src/domain/entities/CouponResult.ts#L10)
