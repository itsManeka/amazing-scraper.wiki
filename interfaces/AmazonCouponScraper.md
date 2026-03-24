[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / AmazonCouponScraper

# Interface: AmazonCouponScraper

Defined in: [src/index.ts:50](https://github.com/itsManeka/amazing-scraper/blob/81cef573957959b6b20ca17b805c3dc78d2d8cef/src/index.ts#L50)

Public scraper interface returned by `createScraper`.

## Methods

### extractCouponProducts()

> **extractCouponProducts**(`couponInfo`): `Promise`\<[`CouponResult`](CouponResult.md)\>

Defined in: [src/index.ts:60](https://github.com/itsManeka/amazing-scraper/blob/81cef573957959b6b20ca17b805c3dc78d2d8cef/src/index.ts#L60)

Extracts all products participating in a coupon promotion.
Requires `CouponInfo` previously obtained from `fetchProduct`.

#### Parameters

##### couponInfo

[`CouponInfo`](CouponInfo.md)

#### Returns

`Promise`\<[`CouponResult`](CouponResult.md)\>

***

### fetchPreSales()

> **fetchPreSales**(`options?`): `Promise`\<[`FetchPreSalesResult`](FetchPreSalesResult.md)\>

Defined in: [src/index.ts:65](https://github.com/itsManeka/amazing-scraper/blob/81cef573957959b6b20ca17b805c3dc78d2d8cef/src/index.ts#L65)

Fetches pre-sale ASINs from the Amazon HQ & Manga search page.
Paginates and stops based on page limit or stop-ASIN sentinel.

#### Parameters

##### options?

[`FetchPreSalesOptions`](FetchPreSalesOptions.md)

#### Returns

`Promise`\<[`FetchPreSalesResult`](FetchPreSalesResult.md)\>

***

### fetchProduct()

> **fetchProduct**(`asin`): `Promise`\<[`ProductPage`](ProductPage.md)\>

Defined in: [src/index.ts:55](https://github.com/itsManeka/amazing-scraper/blob/81cef573957959b6b20ca17b805c3dc78d2d8cef/src/index.ts#L55)

Fetches a single product page and returns its structured data.
Does not follow coupon links or paginate.

#### Parameters

##### asin

`string`

#### Returns

`Promise`\<[`ProductPage`](ProductPage.md)\>
