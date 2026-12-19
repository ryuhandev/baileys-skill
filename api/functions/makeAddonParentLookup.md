# makeAddonParentLookup

> Adapt the socket's getMessage config hook to MessageAddonDeps.getParent

> **makeAddonParentLookup**(`getMessage`): (`key`) => `Promise`\<`undefined` | [`MessageAddonParent`](https://baileys.wiki/api-reference/interfaces/MessageAddonParent)>

Defined in: [baileys/src/Utils/message-addon.ts:179](https://github.com/WhiskeySockets/Baileys/blob/master/packages/baileys/src/Utils/message-addon.ts#L179)

Adapt the socket's `getMessage` config hook to `MessageAddonDeps.getParent`

## Parameters

### getMessage

(`key`) => `Promise`\<`undefined` | `IMessage`>

## Returns

`Function`

### Parameters

#### key

[`WAMessageKey`](https://baileys.wiki/api-reference/type-aliases/WAMessageKey)

### Returns

`Promise`\<`undefined` | [`MessageAddonParent`](https://baileys.wiki/api-reference/interfaces/MessageAddonParent)>
