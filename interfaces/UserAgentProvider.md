[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / UserAgentProvider

# Interface: UserAgentProvider

Defined in: [src/application/ports/UserAgentProvider.ts:5](https://github.com/itsManeka/amazing-scraper/blob/d2317a141baa85e1f953873a01696e48b6c033d3/src/application/ports/UserAgentProvider.ts#L5)

Port for providing User-Agent strings.
Implementations may rotate, randomize, or return a fixed UA.

## Methods

### get()

> **get**(): `string`

Defined in: [src/application/ports/UserAgentProvider.ts:7](https://github.com/itsManeka/amazing-scraper/blob/d2317a141baa85e1f953873a01696e48b6c033d3/src/application/ports/UserAgentProvider.ts#L7)

Returns a User-Agent string.

#### Returns

`string`
