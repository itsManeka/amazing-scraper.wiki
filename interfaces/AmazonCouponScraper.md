[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / AmazonCouponScraper

# Interface: AmazonCouponScraper

Defined in: [src/index.ts:52](https://github.com/itsManeka/amazing-scraper/blob/65eefdf41476c60853e90a033c204579c3cee7a4/src/index.ts#L52)

Public scraper interface returned by `createScraper`.

## Methods

### extractCouponProducts()

> **extractCouponProducts**(`couponInfo`): `Promise`\<[`CouponResult`](CouponResult.md)\>

Defined in: [src/index.ts:62](https://github.com/itsManeka/amazing-scraper/blob/65eefdf41476c60853e90a033c204579c3cee7a4/src/index.ts#L62)

Extracts all products participating in a coupon promotion.
Requires `CouponInfo` previously obtained from `fetchProduct`.

#### Parameters

##### couponInfo

[`CouponInfo`](CouponInfo.md)

#### Returns

`Promise`\<[`CouponResult`](CouponResult.md)\>

***

### fetchIndividualCouponTerms()

> **fetchIndividualCouponTerms**(`termsUrl`): `Promise`\<`string` \| `null`\>

Defined in: [src/index.ts:78](https://github.com/itsManeka/amazing-scraper/blob/65eefdf41476c60853e90a033c204579c3cee7a4/src/index.ts#L78)

Fetches the terms text of an "individual" coupon from the Amazon
popover endpoint (`/promotion/details/popup/{PROMOTION_ID}`).

Accepts the relative or absolute URL exposed by
`IndividualCouponInfo.termsUrl`. The resolved hostname is pinned to
`www.amazon.com.br` to mitigate SSRF. Returns `null` on network
failure, non-200 response, foreign-host URL, or when the terms
selector is absent.

#### Parameters

##### termsUrl

`string`

#### Returns

`Promise`\<`string` \| `null`\>

***

### fetchPreSales()

> **fetchPreSales**(`options?`): `Promise`\<[`FetchPreSalesResult`](FetchPreSalesResult.md)\>

Defined in: [src/index.ts:67](https://github.com/itsManeka/amazing-scraper/blob/65eefdf41476c60853e90a033c204579c3cee7a4/src/index.ts#L67)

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

Defined in: [src/index.ts:57](https://github.com/itsManeka/amazing-scraper/blob/65eefdf41476c60853e90a033c204579c3cee7a4/src/index.ts#L57)

Fetches a single product page and returns its structured data.
Does not follow coupon links or paginate.

#### Parameters

##### asin

`string`

#### Returns

`Promise`\<[`ProductPage`](ProductPage.md)\>
