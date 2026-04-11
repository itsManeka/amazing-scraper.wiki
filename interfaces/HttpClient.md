[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / HttpClient

# Interface: HttpClient

Defined in: [src/application/ports/HttpClient.ts:10](https://github.com/itsManeka/amazing-scraper/blob/d0049264be86bcd877de32911bce68343acb12e8/src/application/ports/HttpClient.ts#L10)

Port for HTTP operations.
Implementations must preserve cookies across requests within the same session.

## Methods

### get()

> **get**(`url`, `headers?`): `Promise`\<[`HttpResponse`](HttpResponse.md)\>

Defined in: [src/application/ports/HttpClient.ts:16](https://github.com/itsManeka/amazing-scraper/blob/d0049264be86bcd877de32911bce68343acb12e8/src/application/ports/HttpClient.ts#L16)

Performs a GET request.

#### Parameters

##### url

`string`

Target URL

##### headers?

`Record`\<`string`, `string`\>

Optional request headers

#### Returns

`Promise`\<[`HttpResponse`](HttpResponse.md)\>

***

### post()

> **post**(`url`, `data`, `options`, `headers?`): `Promise`\<[`HttpResponse`](HttpResponse.md)\>

Defined in: [src/application/ports/HttpClient.ts:25](https://github.com/itsManeka/amazing-scraper/blob/d0049264be86bcd877de32911bce68343acb12e8/src/application/ports/HttpClient.ts#L25)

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
