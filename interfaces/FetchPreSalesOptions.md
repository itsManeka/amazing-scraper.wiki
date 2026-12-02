[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / FetchPreSalesOptions

# Interface: FetchPreSalesOptions

Defined in: [src/application/use-cases/FetchPreSales.ts:13](https://github.com/itsManeka/amazing-scraper/blob/d2317a141baa85e1f953873a01696e48b6c033d3/src/application/use-cases/FetchPreSales.ts#L13)

## Properties

### limit?

> `optional` **limit?**: `number`

Defined in: [src/application/use-cases/FetchPreSales.ts:15](https://github.com/itsManeka/amazing-scraper/blob/d2317a141baa85e1f953873a01696e48b6c033d3/src/application/use-cases/FetchPreSales.ts#L15)

Max pages to fetch (default: 5).

***

### stopAtAsin?

> `optional` **stopAtAsin?**: `string`

Defined in: [src/application/use-cases/FetchPreSales.ts:17](https://github.com/itsManeka/amazing-scraper/blob/d2317a141baa85e1f953873a01696e48b6c033d3/src/application/use-cases/FetchPreSales.ts#L17)

Stop before collecting this ASIN — it is excluded from the result.
