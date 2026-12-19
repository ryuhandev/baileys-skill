# encryptMediaRetryRequest

> Generate a binary node that will request the phone to re-upload the media & return the newly uploaded URL

> **encryptMediaRetryRequest**(`key`, `mediaKey`, `meId`): [`BinaryNode`](https://baileys.wiki/api-reference/type-aliases/BinaryNode)

Defined in: [baileys/src/Utils/messages-media.ts:1049](https://github.com/WhiskeySockets/Baileys/blob/master/packages/baileys/src/Utils/messages-media.ts#L1049)

Generate a binary node that will request the phone to re-upload the media & return the newly uploaded URL

## Parameters

### key

[`WAMessageKey`](https://baileys.wiki/api-reference/type-aliases/WAMessageKey)

### mediaKey

`Uint8Array`\<`ArrayBufferLike`> | `Buffer`\<`ArrayBufferLike`>

### meId

`string`

## Returns

[`BinaryNode`](https://baileys.wiki/api-reference/type-aliases/BinaryNode)
