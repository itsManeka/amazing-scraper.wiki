[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / AmazonCouponScraper

# Interface: AmazonCouponScraper

Defined in: [src/index.ts:51](https://github.com/itsManeka/amazing-scraper/blob/a0db7f787546ae9abc85e45e904c5a1099521ab0/src/index.ts#L51)

Public scraper interface returned by `createScraper`.

## Methods

### extractCouponProducts()

> **extractCouponProducts**(`couponInfo`): `Promise`\<[`CouponResult`](CouponResult.md)\>

Defined in: [src/index.ts:61](https://github.com/itsManeka/amazing-scraper/blob/a0db7f787546ae9abc85e45e904c5a1099521ab0/src/index.ts#L61)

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

Defined in: [src/index.ts:66](https://github.com/itsManeka/amazing-scraper/blob/a0db7f787546ae9abc85e45e904c5a1099521ab0/src/index.ts#L66)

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

Defined in: [src/index.ts:56](https://github.com/itsManeka/amazing-scraper/blob/a0db7f787546ae9abc85e45e904c5a1099521ab0/src/index.ts#L56)

Fetches a single product page and returns its structured data.
Does not follow coupon links or paginate.

#### Parameters

##### asin

`string`

#### Returns

`Promise`\<[`ProductPage`](ProductPage.md)\>
