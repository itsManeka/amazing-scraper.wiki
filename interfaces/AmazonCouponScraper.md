[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / AmazonCouponScraper

# Interface: AmazonCouponScraper

Defined in: [src/index.ts:92](https://github.com/itsManeka/amazing-scraper/blob/38067dc0456d9768a5ad6943add47185dab5a913/src/index.ts#L92)

Public scraper interface returned by `createScraper`.

## Methods

### extractApplicableCouponProducts()

> **extractApplicableCouponProducts**(`couponInfo`, `sourceAsin`): `Promise`\<[`ApplicableCouponResult`](ApplicableCouponResult.md)\>

Defined in: [src/index.ts:141](https://github.com/itsManeka/amazing-scraper/blob/38067dc0456d9768a5ad6943add47185dab5a913/src/index.ts#L141)

Extracts products participating in an applicable coupon (pattern: "Aplicar cupom de X%").
Requires `IndividualCouponInfo` with `isApplicable === true` previously obtained from `fetchProduct`.

Two flows:
- **Coupon-03** (no participating products page): returns `{ asins: [sourceAsin], expiresAt }` only.
- **Coupon-04** (with participating products page): fetches the page, paginates through products,
  and returns all participating ASINs or falls back to `[sourceAsin]` if none found.

Always extracts expiration date from coupon terms (via `fetchIndividualCouponTerms`).

#### Parameters

##### couponInfo

[`IndividualCouponInfo`](IndividualCouponInfo.md)

##### sourceAsin

`string`

#### Returns

`Promise`\<[`ApplicableCouponResult`](ApplicableCouponResult.md)\>

#### Example

```typescript
if (page.individualCouponInfo?.isApplicable) {
  const result = await scraper.extractApplicableCouponProducts(
    page.individualCouponInfo,
    page.asin,
  );
  console.log(result.asins, result.expiresAt);
}
```

***

### extractCouponProducts()

> **extractCouponProducts**(`couponInfo`): `Promise`\<[`CouponResult`](CouponResult.md)\>

Defined in: [src/index.ts:102](https://github.com/itsManeka/amazing-scraper/blob/38067dc0456d9768a5ad6943add47185dab5a913/src/index.ts#L102)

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

Defined in: [src/index.ts:118](https://github.com/itsManeka/amazing-scraper/blob/38067dc0456d9768a5ad6943add47185dab5a913/src/index.ts#L118)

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

Defined in: [src/index.ts:107](https://github.com/itsManeka/amazing-scraper/blob/38067dc0456d9768a5ad6943add47185dab5a913/src/index.ts#L107)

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

Defined in: [src/index.ts:97](https://github.com/itsManeka/amazing-scraper/blob/38067dc0456d9768a5ad6943add47185dab5a913/src/index.ts#L97)

Fetches a single product page and returns its structured data.
Does not follow coupon links or paginate.

#### Parameters

##### asin

`string`

#### Returns

`Promise`\<[`ProductPage`](ProductPage.md)\>
