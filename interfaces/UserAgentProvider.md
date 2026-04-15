[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / UserAgentProvider

# Interface: UserAgentProvider

Defined in: [src/application/ports/UserAgentProvider.ts:5](https://github.com/itsManeka/amazing-scraper/blob/a1d565052fedf8891847417c3f3cd47bf6969cf5/src/application/ports/UserAgentProvider.ts#L5)

Port for providing User-Agent strings.
Implementations may rotate, randomize, or return a fixed UA.

## Methods

### get()

> **get**(): `string`

Defined in: [src/application/ports/UserAgentProvider.ts:7](https://github.com/itsManeka/amazing-scraper/blob/a1d565052fedf8891847417c3f3cd47bf6969cf5/src/application/ports/UserAgentProvider.ts#L7)

Returns a User-Agent string.

#### Returns

`string`
