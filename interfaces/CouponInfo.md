[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / CouponInfo

# Interface: CouponInfo

Defined in: [src/domain/entities/CouponInfo.ts:6](https://github.com/itsManeka/amazing-scraper/blob/c7c50f86ce8961f3a50957fcbf4b899416ce6a3b/src/domain/entities/CouponInfo.ts#L6)

Information extracted from a product page's coupon link.
`promotionMerchantId` is kept as a separate field from `redirectMerchantId`
because the POST payload uses both, and they may diverge across different coupons.

## Properties

### couponCode

> **couponCode**: `string` \| `null`

Defined in: [src/domain/entities/CouponInfo.ts:16](https://github.com/itsManeka/amazing-scraper/blob/c7c50f86ce8961f3a50957fcbf4b899416ce6a3b/src/domain/entities/CouponInfo.ts#L16)

Alphanumeric coupon code extracted from the product page text
(e.g. "FJOVKLWWIZXM" from "com o cupom FJOVKLWWIZXM").
`null` when no code is found in the surrounding text.

***

### promotionId

> **promotionId**: `string`

Defined in: [src/domain/entities/CouponInfo.ts:7](https://github.com/itsManeka/amazing-scraper/blob/c7c50f86ce8961f3a50957fcbf4b899416ce6a3b/src/domain/entities/CouponInfo.ts#L7)

***

### promotionMerchantId

> **promotionMerchantId**: `string`

Defined in: [src/domain/entities/CouponInfo.ts:10](https://github.com/itsManeka/amazing-scraper/blob/c7c50f86ce8961f3a50957fcbf4b899416ce6a3b/src/domain/entities/CouponInfo.ts#L10)

***

### redirectAsin

> **redirectAsin**: `string`

Defined in: [src/domain/entities/CouponInfo.ts:8](https://github.com/itsManeka/amazing-scraper/blob/c7c50f86ce8961f3a50957fcbf4b899416ce6a3b/src/domain/entities/CouponInfo.ts#L8)

***

### redirectMerchantId

> **redirectMerchantId**: `string`

Defined in: [src/domain/entities/CouponInfo.ts:9](https://github.com/itsManeka/amazing-scraper/blob/c7c50f86ce8961f3a50957fcbf4b899416ce6a3b/src/domain/entities/CouponInfo.ts#L9)
