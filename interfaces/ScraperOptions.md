[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / ScraperOptions

# Interface: ScraperOptions

Defined in: [src/index.ts:34](https://github.com/itsManeka/amazing-scraper/blob/99d6c7af3f37a778cb9bd103f27484a572f7410f/src/index.ts#L34)

Configuration options for the scraper factory.

## Properties

### delayMs?

> `optional` **delayMs**: [`DelayConfig`](DelayConfig.md)

Defined in: [src/index.ts:36](https://github.com/itsManeka/amazing-scraper/blob/99d6c7af3f37a778cb9bd103f27484a572f7410f/src/index.ts#L36)

Random delay range between requests (default: { min: 1000, max: 2000 })

***

### httpClient?

> `optional` **httpClient**: [`HttpClient`](HttpClient.md)

Defined in: [src/index.ts:48](https://github.com/itsManeka/amazing-scraper/blob/99d6c7af3f37a778cb9bd103f27484a572f7410f/src/index.ts#L48)

Custom HTTP client (default: AxiosHttpClient with cookie jar)

***

### logger?

> `optional` **logger**: [`Logger`](Logger.md)

Defined in: [src/index.ts:38](https://github.com/itsManeka/amazing-scraper/blob/99d6c7af3f37a778cb9bd103f27484a572f7410f/src/index.ts#L38)

Custom logger implementation (default: ConsoleLogger with JSON output)

***

### onBlocked()?

> `optional` **onBlocked**: (`error`) => `Promise`\<`void`\>

Defined in: [src/index.ts:46](https://github.com/itsManeka/amazing-scraper/blob/99d6c7af3f37a778cb9bd103f27484a572f7410f/src/index.ts#L46)

Callback invoked before throwing on block/CAPTCHA/session errors.

#### Parameters

##### error

[`ScraperError`](../classes/ScraperError.md)

#### Returns

`Promise`\<`void`\>

***

### paginationLimits?

> `optional` **paginationLimits**: [`PaginationLimits`](PaginationLimits.md)

Defined in: [src/index.ts:40](https://github.com/itsManeka/amazing-scraper/blob/99d6c7af3f37a778cb9bd103f27484a572f7410f/src/index.ts#L40)

Pagination safety limits to prevent runaway extraction

***

### retryPolicy?

> `optional` **retryPolicy**: [`RetryPolicy`](RetryPolicy.md)

Defined in: [src/index.ts:44](https://github.com/itsManeka/amazing-scraper/blob/99d6c7af3f37a778cb9bd103f27484a572f7410f/src/index.ts#L44)

Custom retry policy (default: ExponentialBackoffRetry with 3 retries)

***

### userAgentProvider?

> `optional` **userAgentProvider**: [`UserAgentProvider`](UserAgentProvider.md)

Defined in: [src/index.ts:42](https://github.com/itsManeka/amazing-scraper/blob/99d6c7af3f37a778cb9bd103f27484a572f7410f/src/index.ts#L42)

Custom User-Agent provider (default: RotatingUserAgentProvider)
