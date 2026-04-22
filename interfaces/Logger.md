[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / Logger

# Interface: Logger

Defined in: [src/application/ports/Logger.ts:4](https://github.com/itsManeka/amazing-scraper/blob/d5212df5e5398df224d373c4543a55f7387547ff/src/application/ports/Logger.ts#L4)

Port for structured logging.

## Methods

### error()

> **error**(`message`, `context?`): `void`

Defined in: [src/application/ports/Logger.ts:7](https://github.com/itsManeka/amazing-scraper/blob/d5212df5e5398df224d373c4543a55f7387547ff/src/application/ports/Logger.ts#L7)

#### Parameters

##### message

`string`

##### context?

`Record`\<`string`, `unknown`\>

#### Returns

`void`

***

### info()

> **info**(`message`, `context?`): `void`

Defined in: [src/application/ports/Logger.ts:5](https://github.com/itsManeka/amazing-scraper/blob/d5212df5e5398df224d373c4543a55f7387547ff/src/application/ports/Logger.ts#L5)

#### Parameters

##### message

`string`

##### context?

`Record`\<`string`, `unknown`\>

#### Returns

`void`

***

### warn()

> **warn**(`message`, `context?`): `void`

Defined in: [src/application/ports/Logger.ts:6](https://github.com/itsManeka/amazing-scraper/blob/d5212df5e5398df224d373c4543a55f7387547ff/src/application/ports/Logger.ts#L6)

#### Parameters

##### message

`string`

##### context?

`Record`\<`string`, `unknown`\>

#### Returns

`void`
