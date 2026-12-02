[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / ScraperOptions

# Interface: ScraperOptions

Defined in: [src/index.ts:36](https://github.com/itsManeka/amazing-scraper/blob/cde3c7abd74e76be913d9a2f1355afea10bf87d9/src/index.ts#L36)

Configuration options for the scraper factory.

## Properties

### delayMs?

> `optional` **delayMs?**: [`DelayConfig`](DelayConfig.md)

Defined in: [src/index.ts:38](https://github.com/itsManeka/amazing-scraper/blob/cde3c7abd74e76be913d9a2f1355afea10bf87d9/src/index.ts#L38)

Random delay range between requests (default: { min: 1000, max: 2000 })

***

### httpClient?

> `optional` **httpClient?**: [`HttpClient`](HttpClient.md)

Defined in: [src/index.ts:50](https://github.com/itsManeka/amazing-scraper/blob/cde3c7abd74e76be913d9a2f1355afea10bf87d9/src/index.ts#L50)

Custom HTTP client (default: AxiosHttpClient with cookie jar)

***

### logger?

> `optional` **logger?**: [`Logger`](Logger.md)

Defined in: [src/index.ts:40](https://github.com/itsManeka/amazing-scraper/blob/cde3c7abd74e76be913d9a2f1355afea10bf87d9/src/index.ts#L40)

Custom logger implementation (default: ConsoleLogger with JSON output)

***

### onBlocked?

> `optional` **onBlocked?**: (`error`) => `Promise`\<`void`\>

Defined in: [src/index.ts:48](https://github.com/itsManeka/amazing-scraper/blob/cde3c7abd74e76be913d9a2f1355afea10bf87d9/src/index.ts#L48)

Callback invoked before throwing on block/CAPTCHA/session errors.

#### Parameters

##### error

[`ScraperError`](../classes/ScraperError.md)

#### Returns

`Promise`\<`void`\>

***

### paginationLimits?

> `optional` **paginationLimits?**: [`PaginationLimits`](PaginationLimits.md)

Defined in: [src/index.ts:42](https://github.com/itsManeka/amazing-scraper/blob/cde3c7abd74e76be913d9a2f1355afea10bf87d9/src/index.ts#L42)

Pagination safety limits to prevent runaway extraction

***

### retryPolicy?

> `optional` **retryPolicy?**: [`RetryPolicy`](RetryPolicy.md)

Defined in: [src/index.ts:46](https://github.com/itsManeka/amazing-scraper/blob/cde3c7abd74e76be913d9a2f1355afea10bf87d9/src/index.ts#L46)

Custom retry policy (default: ExponentialBackoffRetry with 3 retries)

***

### sessionRecycle?

> `optional` **sessionRecycle?**: `object`

Defined in: [src/index.ts:71](https://github.com/itsManeka/amazing-scraper/blob/cde3c7abd74e76be913d9a2f1355afea10bf87d9/src/index.ts#L71)

Session recycling configuration for preventing session degradation over multiple requests.
Default behavior includes preventive recycling (every 5 requests) and reactive degrade detection.

#### afterRequests?

> `optional` **afterRequests?**: `number`

Recycle session (reset cookies, create new jar) after this many successful requests.
Default: 5. Set to 0 to disable preventive recycling.

#### reactive?

> `optional` **reactive?**: `boolean`

Enable reactive degrade detection on FetchProduct.
When enabled, if a product page appears degraded (200 OK but missing critical data),
the session is automatically reset and the request retried once.
Default: true. Set to false to disable.

#### Example

```ts
// Enable with defaults (preventive: every 5 requests, reactive: true)
const scraper = createScraper({ sessionRecycle: {} });

// Custom preventive interval (recycle every 10 requests)
const scraper = createScraper({ sessionRecycle: { afterRequests: 10 } });

// Disable reactive detection, keep preventive recycling
const scraper = createScraper({ sessionRecycle: { reactive: false } });

// Disable all recycling (legacy mode)
const scraper = createScraper({ sessionRecycle: { afterRequests: 0, reactive: false } });

// Or omit sessionRecycle entirely for defaults (recommended)
const scraper = createScraper();
```

***

### userAgentProvider?

> `optional` **userAgentProvider?**: [`UserAgentProvider`](UserAgentProvider.md)

Defined in: [src/index.ts:44](https://github.com/itsManeka/amazing-scraper/blob/cde3c7abd74e76be913d9a2f1355afea10bf87d9/src/index.ts#L44)

Custom User-Agent provider (default: RotatingUserAgentProvider)
