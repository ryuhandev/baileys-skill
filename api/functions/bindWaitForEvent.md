# bindWaitForEvent

> Function bindWaitForEvent in the Baileys API.

> **bindWaitForEvent**\<`T`>(`ev`, `event`): (`check`, `timeoutMs`?) => `Promise`\<`void`>

Defined in: [baileys/src/Utils/generics.ts:205](https://github.com/WhiskeySockets/Baileys/blob/master/packages/baileys/src/Utils/generics.ts#L205)

## Type Parameters

• **T** *extends* keyof [`BaileysEventMap`](https://baileys.wiki/api-reference/type-aliases/BaileysEventMap)

## Parameters

### ev

[`BaileysEventEmitter`](https://baileys.wiki/api-reference/interfaces/BaileysEventEmitter)

### event

`T`

## Returns

`Function`

### Parameters

#### check

(`u`) => `Promise`\<`undefined` | `boolean`>

#### timeoutMs?

`number`

### Returns

`Promise`\<`void`>
