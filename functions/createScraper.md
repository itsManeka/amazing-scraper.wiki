[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / createScraper

# Function: createScraper()

> **createScraper**(`options?`): [`AmazonCouponScraper`](../interfaces/AmazonCouponScraper.md)

Defined in: [src/index.ts:88](https://github.com/itsManeka/amazing-scraper/blob/d0f1223ce130254d8ff5e69c0f102d185aefaa3a/src/index.ts#L88)

Factory function to create an Amazon coupon scraper instance.

## Parameters

### options?

[`ScraperOptions`](../interfaces/ScraperOptions.md)

## Returns

[`AmazonCouponScraper`](../interfaces/AmazonCouponScraper.md)

## Example

```typescript
import { createScraper } from 'amazing-scraper';

const scraper = createScraper({ delayMs: { min: 1500, max: 3000 } });

// Step 1: Fetch the product page
const page = await scraper.fetchProduct('B0EXAMPLE1');
console.log(page.title, page.price, page.hasCoupon);

// Step 2: Extract coupon products (only if coupon exists)
if (page.hasCoupon && page.couponInfo) {
  const result = await scraper.extractCouponProducts(page.couponInfo);
  console.log(result.metadata?.title, result.metadata?.expiresAt);
  console.log(result.products);
}
```
