# ConnectionState

> Type Alias ConnectionState in the Baileys API.

> **ConnectionState**: `object`

Defined in: [baileys/src/Types/State.ts:32](https://github.com/WhiskeySockets/Baileys/blob/master/packages/baileys/src/Types/State.ts#L32)

## Type declaration

### connection

> **connection**: [`WAConnectionState`](https://baileys.wiki/api-reference/type-aliases/WAConnectionState)

connection is now open, connecting or closed

### isNewLogin?

> `optional` **isNewLogin**: `boolean`

is this a new login

### isOnline?

> `optional` **isOnline**: `boolean`

if the client is shown as an active, online client.
If this is false, the primary phone and other devices will receive notifs

### lastDisconnect?

> `optional` **lastDisconnect**: `object`

the error that caused the connection to close

#### lastDisconnect.date

> **date**: `Date`

#### lastDisconnect.error

> **error**: `Boom` | `Error` | `undefined`

#### lastDisconnect.initiatedBy?

> `optional` **initiatedBy**: [`DisconnectInitiator`](https://baileys.wiki/api-reference/type-aliases/DisconnectInitiator)

Who ended the connection. Set by sockets created with `autoConnect: false` and by `disconnect()`.

### legacy?

> `optional` **legacy**: `object`

legacy connection options

#### legacy.phoneConnected

> **phoneConnected**: `boolean`

#### legacy.user?

> `optional` **user**: [`Contact`](https://baileys.wiki/api-reference/interfaces/Contact)

### qr?

> `optional` **qr**: `string`

the current QR code

### reachoutTimeLock?

> `optional` **reachoutTimeLock**: [`ReachoutTimelockState`](https://baileys.wiki/api-reference/type-aliases/ReachoutTimelockState)

When you are in this state, WhatsApp prevents outgoing messages and calls.

### receivedPendingNotifications?

> `optional` **receivedPendingNotifications**: `boolean`

has the device received all pending notifications while it was offline
