[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / toAmazonProduct

# Function: toAmazonProduct()

> **toAmazonProduct**(`page`): [`ScrapedAmazonProduct`](../interfaces/ScrapedAmazonProduct.md)

Defined in: [src/domain/mappers/toAmazonProduct.ts:35](https://github.com/itsManeka/amazing-scraper/blob/65eefdf41476c60853e90a033c204579c3cee7a4/src/domain/mappers/toAmazonProduct.ts#L35)

Mapeia um `ProductPage` do amazing-scraper para o formato `ScrapedAmazonProduct`,
compatível com a interface `AmazonProduct` da PA-API.

Use esta função para implementar o fallback de scraping quando a PA-API
estiver indisponível (ex: antes de atingir o requisito de 10 vendas).

## Parameters

### page

[`ProductPage`](../interfaces/ProductPage.md)

## Returns

[`ScrapedAmazonProduct`](../interfaces/ScrapedAmazonProduct.md)

## Example

```ts
const scraper = createScraper();
const page = await scraper.fetchProduct('B0EXAMPLE1');
const product = toAmazonProduct(page);
// product agora tem currentPrice: number, fullPrice: number, etc.
```
