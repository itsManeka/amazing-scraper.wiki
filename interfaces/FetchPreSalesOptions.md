[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / FetchPreSalesOptions

# Interface: FetchPreSalesOptions

Defined in: [src/application/use-cases/FetchPreSales.ts:12](https://github.com/itsManeka/amazing-scraper/blob/fc9b98346be2c4d2da25d5dc7ac22cd59d965bbe/src/application/use-cases/FetchPreSales.ts#L12)

## Properties

### limit?

> `optional` **limit**: `number`

Defined in: [src/application/use-cases/FetchPreSales.ts:14](https://github.com/itsManeka/amazing-scraper/blob/fc9b98346be2c4d2da25d5dc7ac22cd59d965bbe/src/application/use-cases/FetchPreSales.ts#L14)

Max pages to fetch (default: 5).

***

### stopAtAsin?

> `optional` **stopAtAsin**: `string`

Defined in: [src/application/use-cases/FetchPreSales.ts:16](https://github.com/itsManeka/amazing-scraper/blob/fc9b98346be2c4d2da25d5dc7ac22cd59d965bbe/src/application/use-cases/FetchPreSales.ts#L16)

Stop before collecting this ASIN — it is excluded from the result.
