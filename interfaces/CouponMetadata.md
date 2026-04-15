[**amazing-scraper**](../API-Reference.md)

***

[amazing-scraper](../API-Reference.md) / CouponMetadata

# Interface: CouponMetadata

Defined in: [src/domain/entities/CouponMetadata.ts:6](https://github.com/itsManeka/amazing-scraper/blob/b28c5e30a36b38f99dec76ab439d486658466349/src/domain/entities/CouponMetadata.ts#L6)

Metadata extracted from an Amazon coupon promotion page.
All fields are nullable because the Amazon page may not always
display description or expiration date.

## Properties

### description

> **description**: `string` \| `null`

Defined in: [src/domain/entities/CouponMetadata.ts:10](https://github.com/itsManeka/amazing-scraper/blob/b28c5e30a36b38f99dec76ab439d486658466349/src/domain/entities/CouponMetadata.ts#L10)

Additional description or badge (e.g. "Exclusivo para membros Prime").

***

### expiresAt

> **expiresAt**: `string` \| `null`

Defined in: [src/domain/entities/CouponMetadata.ts:12](https://github.com/itsManeka/amazing-scraper/blob/b28c5e30a36b38f99dec76ab439d486658466349/src/domain/entities/CouponMetadata.ts#L12)

Expiration date as displayed on the page (e.g. "domingo 15 de março de 2026").

***

### title

> **title**: `string` \| `null`

Defined in: [src/domain/entities/CouponMetadata.ts:8](https://github.com/itsManeka/amazing-scraper/blob/b28c5e30a36b38f99dec76ab439d486658466349/src/domain/entities/CouponMetadata.ts#L8)

Promotion title (e.g. "Só no app: 20% off em itens Brinox").
