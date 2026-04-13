[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / RetryContext

# Interface: RetryContext

Defined in: [src/application/ports/RetryPolicy.ts:3](https://github.com/itsManeka/amazing-scraper/blob/4ddb99566ff23315cb46ea8bf4e8768820562fe3/src/application/ports/RetryPolicy.ts#L3)

## Properties

### attempt

> **attempt**: `number`

Defined in: [src/application/ports/RetryPolicy.ts:4](https://github.com/itsManeka/amazing-scraper/blob/4ddb99566ff23315cb46ea8bf4e8768820562fe3/src/application/ports/RetryPolicy.ts#L4)

***

### errorType

> **errorType**: [`RetryErrorType`](../type-aliases/RetryErrorType.md)

Defined in: [src/application/ports/RetryPolicy.ts:7](https://github.com/itsManeka/amazing-scraper/blob/4ddb99566ff23315cb46ea8bf4e8768820562fe3/src/application/ports/RetryPolicy.ts#L7)

***

### statusCode

> **statusCode**: `number`

Defined in: [src/application/ports/RetryPolicy.ts:6](https://github.com/itsManeka/amazing-scraper/blob/4ddb99566ff23315cb46ea8bf4e8768820562fe3/src/application/ports/RetryPolicy.ts#L6)

HTTP status code, or 0 for network errors (no HTTP response).
