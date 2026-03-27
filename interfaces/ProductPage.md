[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / ProductPage

# Interface: ProductPage

Defined in: [src/domain/entities/ProductPage.ts:6](https://github.com/itsManeka/amazing-scraper/blob/b7979b163aec813c6aa5092fc7c5b79b5afd9b17/src/domain/entities/ProductPage.ts#L6)

Represents the data extracted from a single Amazon product detail page.

## Properties

### asin

> **asin**: `string`

Defined in: [src/domain/entities/ProductPage.ts:8](https://github.com/itsManeka/amazing-scraper/blob/b7979b163aec813c6aa5092fc7c5b79b5afd9b17/src/domain/entities/ProductPage.ts#L8)

The product's ASIN identifier.

***

### contributors?

> `optional` **contributors**: `string`[]

Defined in: [src/domain/entities/ProductPage.ts:40](https://github.com/itsManeka/amazing-scraper/blob/b7979b163aec813c6aa5092fc7c5b79b5afd9b17/src/domain/entities/ProductPage.ts#L40)

List of contributors with roles (e.g. ["Author Name (Autor)", "Translator (Tradutor)"]).

***

### couponInfo

> **couponInfo**: [`CouponInfo`](CouponInfo.md) \| `null`

Defined in: [src/domain/entities/ProductPage.ts:24](https://github.com/itsManeka/amazing-scraper/blob/b7979b163aec813c6aa5092fc7c5b79b5afd9b17/src/domain/entities/ProductPage.ts#L24)

Coupon promotion details, or `null` when no coupon is present.

***

### format?

> `optional` **format**: `string`

Defined in: [src/domain/entities/ProductPage.ts:36](https://github.com/itsManeka/amazing-scraper/blob/b7979b163aec813c6aa5092fc7c5b79b5afd9b17/src/domain/entities/ProductPage.ts#L36)

Product format/binding (e.g. "Capa dura", "Capa Comum", "Kindle").

***

### hasCoupon

> **hasCoupon**: `boolean`

Defined in: [src/domain/entities/ProductPage.ts:22](https://github.com/itsManeka/amazing-scraper/blob/b7979b163aec813c6aa5092fc7c5b79b5afd9b17/src/domain/entities/ProductPage.ts#L22)

Whether a coupon promotion was found on this page.

***

### imageUrl?

> `optional` **imageUrl**: `string`

Defined in: [src/domain/entities/ProductPage.ts:32](https://github.com/itsManeka/amazing-scraper/blob/b7979b163aec813c6aa5092fc7c5b79b5afd9b17/src/domain/entities/ProductPage.ts#L32)

High-resolution product image URL from the landing image.

***

### inStock

> **inStock**: `boolean`

Defined in: [src/domain/entities/ProductPage.ts:30](https://github.com/itsManeka/amazing-scraper/blob/b7979b163aec813c6aa5092fc7c5b79b5afd9b17/src/domain/entities/ProductPage.ts#L30)

Whether the product is currently in stock.

***

### isPreOrder

> **isPreOrder**: `boolean`

Defined in: [src/domain/entities/ProductPage.ts:34](https://github.com/itsManeka/amazing-scraper/blob/b7979b163aec813c6aa5092fc7c5b79b5afd9b17/src/domain/entities/ProductPage.ts#L34)

Whether the product is available for pre-order only.

***

### offerId?

> `optional` **offerId**: `string`

Defined in: [src/domain/entities/ProductPage.ts:28](https://github.com/itsManeka/amazing-scraper/blob/b7979b163aec813c6aa5092fc7c5b79b5afd9b17/src/domain/entities/ProductPage.ts#L28)

Merchant ID from the buy-box seller (e.g. "A1ZZFT5FULY4LN" for Amazon BR).

***

### originalPrice

> **originalPrice**: `string`

Defined in: [src/domain/entities/ProductPage.ts:14](https://github.com/itsManeka/amazing-scraper/blob/b7979b163aec813c6aa5092fc7c5b79b5afd9b17/src/domain/entities/ProductPage.ts#L14)

Original/list price before discounts (empty string if not available).

***

### price

> **price**: `string`

Defined in: [src/domain/entities/ProductPage.ts:12](https://github.com/itsManeka/amazing-scraper/blob/b7979b163aec813c6aa5092fc7c5b79b5afd9b17/src/domain/entities/ProductPage.ts#L12)

Current selling price as a formatted string (e.g. "R$ 99,90").

***

### prime

> **prime**: `boolean`

Defined in: [src/domain/entities/ProductPage.ts:16](https://github.com/itsManeka/amazing-scraper/blob/b7979b163aec813c6aa5092fc7c5b79b5afd9b17/src/domain/entities/ProductPage.ts#L16)

Whether the product is eligible for Amazon Prime shipping.

***

### productGroup?

> `optional` **productGroup**: `string`

Defined in: [src/domain/entities/ProductPage.ts:42](https://github.com/itsManeka/amazing-scraper/blob/b7979b163aec813c6aa5092fc7c5b79b5afd9b17/src/domain/entities/ProductPage.ts#L42)

Product group label following PA API DisplayValue convention (e.g. "Book", "DVD", "Video Games").

***

### publisher?

> `optional` **publisher**: `string`

Defined in: [src/domain/entities/ProductPage.ts:38](https://github.com/itsManeka/amazing-scraper/blob/b7979b163aec813c6aa5092fc7c5b79b5afd9b17/src/domain/entities/ProductPage.ts#L38)

Publisher name (e.g. "Intrínseca", "Panini").

***

### rating

> **rating**: `number`

Defined in: [src/domain/entities/ProductPage.ts:18](https://github.com/itsManeka/amazing-scraper/blob/b7979b163aec813c6aa5092fc7c5b79b5afd9b17/src/domain/entities/ProductPage.ts#L18)

Average customer rating (0–5).

***

### reviewCount

> **reviewCount**: `number`

Defined in: [src/domain/entities/ProductPage.ts:20](https://github.com/itsManeka/amazing-scraper/blob/b7979b163aec813c6aa5092fc7c5b79b5afd9b17/src/domain/entities/ProductPage.ts#L20)

Total number of customer reviews.

***

### title

> **title**: `string`

Defined in: [src/domain/entities/ProductPage.ts:10](https://github.com/itsManeka/amazing-scraper/blob/b7979b163aec813c6aa5092fc7c5b79b5afd9b17/src/domain/entities/ProductPage.ts#L10)

Product title extracted from the page.

***

### url

> **url**: `string`

Defined in: [src/domain/entities/ProductPage.ts:26](https://github.com/itsManeka/amazing-scraper/blob/b7979b163aec813c6aa5092fc7c5b79b5afd9b17/src/domain/entities/ProductPage.ts#L26)

Canonical URL used to fetch this page.
