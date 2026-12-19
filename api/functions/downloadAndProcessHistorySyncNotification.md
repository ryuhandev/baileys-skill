# downloadAndProcessHistorySyncNotification

> Function downloadAndProcessHistorySyncNotification in the Baileys API.

> **downloadAndProcessHistorySyncNotification**(`msg`, `options`, `logger`?, `host`?): `Promise`\<\{ `chats`: [`Chat`](https://baileys.wiki/api-reference/type-aliases/Chat)\[]; `contacts`: [`Contact`](https://baileys.wiki/api-reference/interfaces/Contact)\[]; `lidPnMappings`: [`LIDMapping`](https://baileys.wiki/api-reference/type-aliases/LIDMapping)\[]; `messages`: [`WAMessage`](https://baileys.wiki/api-reference/type-aliases/WAMessage)\[]; `pastParticipants`: `undefined` | `null` | `IPastParticipants`\[]; `progress`: `undefined` | `null` | `number`; `syncType`: `undefined` | `null` | `HistorySyncType`; }>

Defined in: [baileys/src/Utils/history.ts:146](https://github.com/WhiskeySockets/Baileys/blob/master/packages/baileys/src/Utils/history.ts#L146)

## Parameters

### msg

`IHistorySyncNotification`

### options

`RequestInit`

### logger?

`ILogger`

### host?

`string`

## Returns

`Promise`\<\{ `chats`: [`Chat`](https://baileys.wiki/api-reference/type-aliases/Chat)\[]; `contacts`: [`Contact`](https://baileys.wiki/api-reference/interfaces/Contact)\[]; `lidPnMappings`: [`LIDMapping`](https://baileys.wiki/api-reference/type-aliases/LIDMapping)\[]; `messages`: [`WAMessage`](https://baileys.wiki/api-reference/type-aliases/WAMessage)\[]; `pastParticipants`: `undefined` | `null` | `IPastParticipants`\[]; `progress`: `undefined` | `null` | `number`; `syncType`: `undefined` | `null` | `HistorySyncType`; }>
