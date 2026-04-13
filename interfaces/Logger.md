[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / Logger

# Interface: Logger

Defined in: [src/application/ports/Logger.ts:4](https://github.com/itsManeka/amazing-scraper/blob/4ddb99566ff23315cb46ea8bf4e8768820562fe3/src/application/ports/Logger.ts#L4)

Port for structured logging.

## Methods

### error()

> **error**(`message`, `context?`): `void`

Defined in: [src/application/ports/Logger.ts:7](https://github.com/itsManeka/amazing-scraper/blob/4ddb99566ff23315cb46ea8bf4e8768820562fe3/src/application/ports/Logger.ts#L7)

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

Defined in: [src/application/ports/Logger.ts:5](https://github.com/itsManeka/amazing-scraper/blob/4ddb99566ff23315cb46ea8bf4e8768820562fe3/src/application/ports/Logger.ts#L5)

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

Defined in: [src/application/ports/Logger.ts:6](https://github.com/itsManeka/amazing-scraper/blob/4ddb99566ff23315cb46ea8bf4e8768820562fe3/src/application/ports/Logger.ts#L6)

#### Parameters

##### message

`string`

##### context?

`Record`\<`string`, `unknown`\>

#### Returns

`void`
