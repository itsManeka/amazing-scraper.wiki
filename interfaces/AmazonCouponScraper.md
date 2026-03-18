[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / AmazonCouponScraper

# Interface: AmazonCouponScraper

Defined in: [src/index.ts:49](https://github.com/itsManeka/amazing-scraper/blob/ac39c295a0734f292958e4e4674082676e13c601/src/index.ts#L49)

Public scraper interface returned by `createScraper`.

## Methods

### extractCouponProducts()

> **extractCouponProducts**(`couponInfo`): `Promise`\<[`CouponResult`](CouponResult.md)\>

Defined in: [src/index.ts:59](https://github.com/itsManeka/amazing-scraper/blob/ac39c295a0734f292958e4e4674082676e13c601/src/index.ts#L59)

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

Defined in: [src/index.ts:64](https://github.com/itsManeka/amazing-scraper/blob/ac39c295a0734f292958e4e4674082676e13c601/src/index.ts#L64)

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

Defined in: [src/index.ts:54](https://github.com/itsManeka/amazing-scraper/blob/ac39c295a0734f292958e4e4674082676e13c601/src/index.ts#L54)

Fetches a single product page and returns its structured data.
Does not follow coupon links or paginate.

#### Parameters

##### asin

`string`

#### Returns

`Promise`\<[`ProductPage`](ProductPage.md)\>
