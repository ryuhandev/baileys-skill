# decodeMediaRetryNode

> Function decodeMediaRetryNode in the Baileys API.

> **decodeMediaRetryNode**(`node`): `object`

Defined in: [baileys/src/Utils/messages-media.ts:1091](https://github.com/WhiskeySockets/Baileys/blob/master/packages/baileys/src/Utils/messages-media.ts#L1091)

## Parameters

### node

[`BinaryNode`](https://baileys.wiki/api-reference/type-aliases/BinaryNode)

## Returns

`object`

### error?

> `optional` **error**: `Boom`\<`any`>

### key

> **key**: [`WAMessageKey`](https://baileys.wiki/api-reference/type-aliases/WAMessageKey)

### media?

> `optional` **media**: `object`

#### media.ciphertext

> **ciphertext**: `Uint8Array`

#### media.iv

> **iv**: `Uint8Array`
