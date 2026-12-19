# AnyMediaMessageContent

> Type Alias AnyMediaMessageContent in the Baileys API.

> **AnyMediaMessageContent**: `object` & `Mentionable` & `Contextable` & `WithDimensions` | `object` & `Mentionable` & `Contextable` & `WithDimensions` | \{ `audio`: [`WAMediaUpload`](https://baileys.wiki/api-reference/type-aliases/WAMediaUpload); `ptt?`: `boolean`; `seconds?`: `number`; } | `object` & `WithDimensions` | `object` & `Contextable` & `object` & `Editable` & `object`

Defined in: [baileys/src/Types/Message.ts:174](https://github.com/WhiskeySockets/Baileys/blob/master/packages/baileys/src/Types/Message.ts#L174)

## Type declaration

### mimetype?

> `optional` **mimetype**: `string`

## Type declaration

### albumParentKey?

> `optional` **albumParentKey**: [`WAMessageKey`](https://baileys.wiki/api-reference/type-aliases/WAMessageKey)

key of the parent albumMessage to associate this media with
