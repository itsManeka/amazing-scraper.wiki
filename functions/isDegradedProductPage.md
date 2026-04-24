[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / isDegradedProductPage

# Function: isDegradedProductPage()

> **isDegradedProductPage**(`html`): `boolean`

Defined in: [src/infrastructure/parsers/isDegradedProductPage.ts:18](https://github.com/itsManeka/amazing-scraper/blob/2eb29c52861627eb453c98c3a3ccbf4755bfec7e/src/infrastructure/parsers/isDegradedProductPage.ts#L18)

Detects if an Amazon product page HTML is degraded (missing critical data).

A page is considered degraded when ALL THREE conditions are true (AND logic):
1. Title is missing, empty, or contains only generic "Amazon.com.br" text
2. Product title (#productTitle) is missing or empty
3. ALL price selectors are absent from the page

This heuristic avoids false positives for legitimate out-of-stock pages,
which may have title + productTitle + no prices, but should return false
(only out-of-stock status, not a session degradation).

## Parameters

### html

`string`

The raw HTML string of the product page

## Returns

`boolean`

true if the page shows signs of session degradation, false otherwise
