[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / FetchPreSalesOptions

# Interface: FetchPreSalesOptions

Defined in: [src/application/use-cases/FetchPreSales.ts:12](https://github.com/itsManeka/amazing-scraper/blob/fb89fd816e8ed838cde60d78205b208ddb88b9be/src/application/use-cases/FetchPreSales.ts#L12)

## Properties

### limit?

> `optional` **limit**: `number`

Defined in: [src/application/use-cases/FetchPreSales.ts:14](https://github.com/itsManeka/amazing-scraper/blob/fb89fd816e8ed838cde60d78205b208ddb88b9be/src/application/use-cases/FetchPreSales.ts#L14)

Max pages to fetch (default: 5).

***

### stopAtAsin?

> `optional` **stopAtAsin**: `string`

Defined in: [src/application/use-cases/FetchPreSales.ts:16](https://github.com/itsManeka/amazing-scraper/blob/fb89fd816e8ed838cde60d78205b208ddb88b9be/src/application/use-cases/FetchPreSales.ts#L16)

Stop before collecting this ASIN — it is excluded from the result.
