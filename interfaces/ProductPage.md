[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / ProductPage

# Interface: ProductPage

Defined in: [src/domain/entities/ProductPage.ts:6](https://github.com/itsManeka/amazing-scraper/blob/d0049264be86bcd877de32911bce68343acb12e8/src/domain/entities/ProductPage.ts#L6)

Represents the data extracted from a single Amazon product detail page.

## Properties

### asin

> **asin**: `string`

Defined in: [src/domain/entities/ProductPage.ts:8](https://github.com/itsManeka/amazing-scraper/blob/d0049264be86bcd877de32911bce68343acb12e8/src/domain/entities/ProductPage.ts#L8)

The product's ASIN identifier.

***

### contributors?

> `optional` **contributors**: `string`[]

Defined in: [src/domain/entities/ProductPage.ts:48](https://github.com/itsManeka/amazing-scraper/blob/d0049264be86bcd877de32911bce68343acb12e8/src/domain/entities/ProductPage.ts#L48)

List of contributors with roles (e.g. ["Author Name (Autor)", "Translator (Tradutor)"]).

***

### couponInfo

> **couponInfo**: [`CouponInfo`](CouponInfo.md) \| `null`

Defined in: [src/domain/entities/ProductPage.ts:32](https://github.com/itsManeka/amazing-scraper/blob/d0049264be86bcd877de32911bce68343acb12e8/src/domain/entities/ProductPage.ts#L32)

Coupon promotion details, or `null` when no coupon is present.

***

### format?

> `optional` **format**: `string`

Defined in: [src/domain/entities/ProductPage.ts:44](https://github.com/itsManeka/amazing-scraper/blob/d0049264be86bcd877de32911bce68343acb12e8/src/domain/entities/ProductPage.ts#L44)

Product format/binding (e.g. "Capa dura", "Capa Comum", "Kindle").

***

### hasCoupon

> **hasCoupon**: `boolean`

Defined in: [src/domain/entities/ProductPage.ts:30](https://github.com/itsManeka/amazing-scraper/blob/d0049264be86bcd877de32911bce68343acb12e8/src/domain/entities/ProductPage.ts#L30)

Whether a coupon promotion was found on this page.

***

### imageUrl?

> `optional` **imageUrl**: `string`

Defined in: [src/domain/entities/ProductPage.ts:40](https://github.com/itsManeka/amazing-scraper/blob/d0049264be86bcd877de32911bce68343acb12e8/src/domain/entities/ProductPage.ts#L40)

High-resolution product image URL from the landing image.

***

### inStock

> **inStock**: `boolean`

Defined in: [src/domain/entities/ProductPage.ts:38](https://github.com/itsManeka/amazing-scraper/blob/d0049264be86bcd877de32911bce68343acb12e8/src/domain/entities/ProductPage.ts#L38)

Whether the product is currently in stock.

***

### isPreOrder

> **isPreOrder**: `boolean`

Defined in: [src/domain/entities/ProductPage.ts:42](https://github.com/itsManeka/amazing-scraper/blob/d0049264be86bcd877de32911bce68343acb12e8/src/domain/entities/ProductPage.ts#L42)

Whether the product is available for pre-order only.

***

### offerId?

> `optional` **offerId**: `string`

Defined in: [src/domain/entities/ProductPage.ts:36](https://github.com/itsManeka/amazing-scraper/blob/d0049264be86bcd877de32911bce68343acb12e8/src/domain/entities/ProductPage.ts#L36)

Merchant ID from the buy-box seller (e.g. "A1ZZFT5FULY4LN" for Amazon BR).

***

### originalPrice

> **originalPrice**: `string` \| `null`

Defined in: [src/domain/entities/ProductPage.ts:22](https://github.com/itsManeka/amazing-scraper/blob/d0049264be86bcd877de32911bce68343acb12e8/src/domain/entities/ProductPage.ts#L22)

Original/list price before discounts (e.g. "R$ 149,90"), or `null` when the selector
did not find a value on the page.

***

### price

> **price**: `string` \| `null`

Defined in: [src/domain/entities/ProductPage.ts:17](https://github.com/itsManeka/amazing-scraper/blob/d0049264be86bcd877de32911bce68343acb12e8/src/domain/entities/ProductPage.ts#L17)

Current selling price as a formatted string (e.g. "R$ 99,90"), or `null` when the
price selector did not find any value on the page.
`null` means the scraper could not determine a price — it does NOT mean the product is
free. A string value of `'R$ 0,00'` represents a legitimately free product (e.g. ebooks).

***

### prime

> **prime**: `boolean`

Defined in: [src/domain/entities/ProductPage.ts:24](https://github.com/itsManeka/amazing-scraper/blob/d0049264be86bcd877de32911bce68343acb12e8/src/domain/entities/ProductPage.ts#L24)

Whether the product is eligible for Amazon Prime shipping.

***

### productGroup?

> `optional` **productGroup**: `string`

Defined in: [src/domain/entities/ProductPage.ts:50](https://github.com/itsManeka/amazing-scraper/blob/d0049264be86bcd877de32911bce68343acb12e8/src/domain/entities/ProductPage.ts#L50)

Product group label following PA API DisplayValue convention (e.g. "Book", "DVD", "Video Games").

***

### publisher?

> `optional` **publisher**: `string`

Defined in: [src/domain/entities/ProductPage.ts:46](https://github.com/itsManeka/amazing-scraper/blob/d0049264be86bcd877de32911bce68343acb12e8/src/domain/entities/ProductPage.ts#L46)

Publisher name (e.g. "Intrínseca", "Panini").

***

### rating

> **rating**: `number`

Defined in: [src/domain/entities/ProductPage.ts:26](https://github.com/itsManeka/amazing-scraper/blob/d0049264be86bcd877de32911bce68343acb12e8/src/domain/entities/ProductPage.ts#L26)

Average customer rating (0–5).

***

### reviewCount

> **reviewCount**: `number`

Defined in: [src/domain/entities/ProductPage.ts:28](https://github.com/itsManeka/amazing-scraper/blob/d0049264be86bcd877de32911bce68343acb12e8/src/domain/entities/ProductPage.ts#L28)

Total number of customer reviews.

***

### title

> **title**: `string`

Defined in: [src/domain/entities/ProductPage.ts:10](https://github.com/itsManeka/amazing-scraper/blob/d0049264be86bcd877de32911bce68343acb12e8/src/domain/entities/ProductPage.ts#L10)

Product title extracted from the page.

***

### url

> **url**: `string`

Defined in: [src/domain/entities/ProductPage.ts:34](https://github.com/itsManeka/amazing-scraper/blob/d0049264be86bcd877de32911bce68343acb12e8/src/domain/entities/ProductPage.ts#L34)

Canonical URL used to fetch this page.
