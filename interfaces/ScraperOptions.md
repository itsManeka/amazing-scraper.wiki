[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / ScraperOptions

# Interface: ScraperOptions

Defined in: [src/index.ts:29](https://github.com/itsManeka/amazing-scraper/blob/d0f1223ce130254d8ff5e69c0f102d185aefaa3a/src/index.ts#L29)

Configuration options for the scraper factory.

## Properties

### delayMs?

> `optional` **delayMs**: [`DelayConfig`](DelayConfig.md)

Defined in: [src/index.ts:31](https://github.com/itsManeka/amazing-scraper/blob/d0f1223ce130254d8ff5e69c0f102d185aefaa3a/src/index.ts#L31)

Random delay range between requests (default: { min: 1000, max: 2000 })

***

### httpClient?

> `optional` **httpClient**: [`HttpClient`](HttpClient.md)

Defined in: [src/index.ts:43](https://github.com/itsManeka/amazing-scraper/blob/d0f1223ce130254d8ff5e69c0f102d185aefaa3a/src/index.ts#L43)

Custom HTTP client (default: AxiosHttpClient with cookie jar)

***

### logger?

> `optional` **logger**: [`Logger`](Logger.md)

Defined in: [src/index.ts:33](https://github.com/itsManeka/amazing-scraper/blob/d0f1223ce130254d8ff5e69c0f102d185aefaa3a/src/index.ts#L33)

Custom logger implementation (default: ConsoleLogger with JSON output)

***

### onBlocked()?

> `optional` **onBlocked**: (`error`) => `Promise`\<`void`\>

Defined in: [src/index.ts:41](https://github.com/itsManeka/amazing-scraper/blob/d0f1223ce130254d8ff5e69c0f102d185aefaa3a/src/index.ts#L41)

Callback invoked before throwing on block/CAPTCHA/session errors.

#### Parameters

##### error

[`ScraperError`](../classes/ScraperError.md)

#### Returns

`Promise`\<`void`\>

***

### paginationLimits?

> `optional` **paginationLimits**: [`PaginationLimits`](PaginationLimits.md)

Defined in: [src/index.ts:35](https://github.com/itsManeka/amazing-scraper/blob/d0f1223ce130254d8ff5e69c0f102d185aefaa3a/src/index.ts#L35)

Pagination safety limits to prevent runaway extraction

***

### retryPolicy?

> `optional` **retryPolicy**: [`RetryPolicy`](RetryPolicy.md)

Defined in: [src/index.ts:39](https://github.com/itsManeka/amazing-scraper/blob/d0f1223ce130254d8ff5e69c0f102d185aefaa3a/src/index.ts#L39)

Custom retry policy (default: ExponentialBackoffRetry with 3 retries)

***

### userAgentProvider?

> `optional` **userAgentProvider**: [`UserAgentProvider`](UserAgentProvider.md)

Defined in: [src/index.ts:37](https://github.com/itsManeka/amazing-scraper/blob/d0f1223ce130254d8ff5e69c0f102d185aefaa3a/src/index.ts#L37)

Custom User-Agent provider (default: RotatingUserAgentProvider)
