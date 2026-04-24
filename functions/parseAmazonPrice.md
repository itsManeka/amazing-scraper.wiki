[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / parseAmazonPrice

# Function: parseAmazonPrice()

> **parseAmazonPrice**(`formatted`): `number`

Defined in: [src/domain/mappers/toAmazonProduct.ts:13](https://github.com/itsManeka/amazing-scraper/blob/2eb29c52861627eb453c98c3a3ccbf4755bfec7e/src/domain/mappers/toAmazonProduct.ts#L13)

Converte uma string de preço em Real para número.

## Parameters

### formatted

`string`

## Returns

`number`

## Example

```ts
parseAmazonPrice("R$ 49,90")     // → 49.90
parseAmazonPrice("R$ 1.299,90")  // → 1299.90
parseAmazonPrice("")             // → 0
```
