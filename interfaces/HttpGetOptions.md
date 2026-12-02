[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / HttpGetOptions

# Interface: HttpGetOptions

Defined in: [src/application/ports/HttpClient.ts:15](https://github.com/itsManeka/amazing-scraper/blob/cde3c7abd74e76be913d9a2f1355afea10bf87d9/src/application/ports/HttpClient.ts#L15)

Optional per-request guards supported by [HttpClient.get](HttpClient.md#get).

- `allowedRedirectHosts`: when defined, the client MUST reject any redirect
  whose target hostname is not listed. This is a defense-in-depth control
  against SSRF via chained cross-host redirects. When the array is empty
  or omitted, no redirect hostname restriction is applied and the client
  follows redirects according to its default policy.

## Properties

### allowedRedirectHosts?

> `optional` **allowedRedirectHosts?**: `string`[]

Defined in: [src/application/ports/HttpClient.ts:16](https://github.com/itsManeka/amazing-scraper/blob/cde3c7abd74e76be913d9a2f1355afea10bf87d9/src/application/ports/HttpClient.ts#L16)
