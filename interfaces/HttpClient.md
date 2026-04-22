[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / HttpClient

# Interface: HttpClient

Defined in: [src/application/ports/HttpClient.ts:23](https://github.com/itsManeka/amazing-scraper/blob/76e4c7df2f8caddb53e60313a506e7361ee27592/src/application/ports/HttpClient.ts#L23)

Port for HTTP operations.
Implementations must preserve cookies across requests within the same session.

## Methods

### get()

> **get**(`url`, `headers?`, `options?`): `Promise`\<[`HttpResponse`](HttpResponse.md)\>

Defined in: [src/application/ports/HttpClient.ts:30](https://github.com/itsManeka/amazing-scraper/blob/76e4c7df2f8caddb53e60313a506e7361ee27592/src/application/ports/HttpClient.ts#L30)

Performs a GET request.

#### Parameters

##### url

`string`

Target URL

##### headers?

`Record`\<`string`, `string`\>

Optional request headers

##### options?

[`HttpGetOptions`](HttpGetOptions.md)

Optional per-request guards (see [HttpGetOptions](HttpGetOptions.md))

#### Returns

`Promise`\<[`HttpResponse`](HttpResponse.md)\>

***

### post()

> **post**(`url`, `data`, `options`, `headers?`): `Promise`\<[`HttpResponse`](HttpResponse.md)\>

Defined in: [src/application/ports/HttpClient.ts:43](https://github.com/itsManeka/amazing-scraper/blob/76e4c7df2f8caddb53e60313a506e7361ee27592/src/application/ports/HttpClient.ts#L43)

Performs a POST request.

#### Parameters

##### url

`string`

Target URL

##### data

`Record`\<`string`, `unknown`\>

Key-value payload

##### options

`formEncoded: true` serializes as application/x-www-form-urlencoded

###### formEncoded

`boolean`

##### headers?

`Record`\<`string`, `string`\>

Optional request headers

#### Returns

`Promise`\<[`HttpResponse`](HttpResponse.md)\>
