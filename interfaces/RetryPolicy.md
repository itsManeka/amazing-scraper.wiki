[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / RetryPolicy

# Interface: RetryPolicy

Defined in: [src/application/ports/RetryPolicy.ts:19](https://github.com/itsManeka/amazing-scraper/blob/0ea933a5487123cce1b22cde8d4cad031a0a09a5/src/application/ports/RetryPolicy.ts#L19)

Port for retry strategy.
Implementations decide whether a failed request should be retried and how long to wait.

## Methods

### evaluate()

> **evaluate**(`ctx`): [`RetryDecision`](RetryDecision.md)

Defined in: [src/application/ports/RetryPolicy.ts:20](https://github.com/itsManeka/amazing-scraper/blob/0ea933a5487123cce1b22cde8d4cad031a0a09a5/src/application/ports/RetryPolicy.ts#L20)

#### Parameters

##### ctx

[`RetryContext`](RetryContext.md)

#### Returns

[`RetryDecision`](RetryDecision.md)
