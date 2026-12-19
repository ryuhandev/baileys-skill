# decryptMessageNode

> Function decryptMessageNode in the Baileys API.

> **decryptMessageNode**(`stanza`, `meId`, `meLid`, `repository`, `logger`): `object`

Defined in: [baileys/src/Utils/decode-wa-message.ts:300](https://github.com/WhiskeySockets/Baileys/blob/master/packages/baileys/src/Utils/decode-wa-message.ts#L300)

## Parameters

### stanza

[`BinaryNode`](https://baileys.wiki/api-reference/type-aliases/BinaryNode)

### meId

`string`

### meLid

`string`

### repository

[`SignalRepositoryWithLIDStore`](https://baileys.wiki/api-reference/interfaces/SignalRepositoryWithLIDStore)

### logger

`ILogger`

## Returns

`object`

### author

> **author**: `string`

### category

> **category**: `undefined` | `string` = `stanza.attrs.category`

### fullMessage

> **fullMessage**: [`WAMessage`](https://baileys.wiki/api-reference/type-aliases/WAMessage)

### decrypt()

#### Returns

`Promise`\<`void`>
