# AuthenticationCreds

> Type Alias AuthenticationCreds in the Baileys API.

> **AuthenticationCreds**: [`SignalCreds`](https://baileys.wiki/api-reference/type-aliases/SignalCreds) & `object`

Defined in: [baileys/src/Types/Auth.ts:48](https://github.com/WhiskeySockets/Baileys/blob/master/packages/baileys/src/Types/Auth.ts#L48)

## Type declaration

### account?

> `optional` **account**: `proto.IADVSignedDeviceIdentity`

### accountSettings

> **accountSettings**: [`AccountSettings`](https://baileys.wiki/api-reference/type-aliases/AccountSettings)

### accountSyncCounter

> **accountSyncCounter**: `number`

number of times history & app state has been synced

### additionalData?

> `optional` **additionalData**: `any`

### advSecretKey

> **advSecretKey**: `string`

### firstUnuploadedPreKeyId

> **firstUnuploadedPreKeyId**: `number`

### lastAccountSyncTimestamp?

> `optional` **lastAccountSyncTimestamp**: `number`

### lastPropHash

> **lastPropHash**: `string` | `undefined`

### me?

> `optional` **me**: [`Contact`](https://baileys.wiki/api-reference/interfaces/Contact)

### myAppStateKeyId?

> `optional` **myAppStateKeyId**: `string`

### nextPreKeyId

> **nextPreKeyId**: `number`

### noiseKey

> `readonly` **noiseKey**: [`KeyPair`](https://baileys.wiki/api-reference/type-aliases/KeyPair)

### pairingCode

> **pairingCode**: `string` | `undefined`

### pairingEphemeralKeyPair

> `readonly` **pairingEphemeralKeyPair**: [`KeyPair`](https://baileys.wiki/api-reference/type-aliases/KeyPair)

### platform?

> `optional` **platform**: `string`

### processedHistoryMessages

> **processedHistoryMessages**: [`MinimalMessage`](https://baileys.wiki/api-reference/type-aliases/MinimalMessage)\[]

### registered

> **registered**: `boolean`

### routingInfo

> **routingInfo**: `Buffer` | `undefined`

### signalIdentities?

> `optional` **signalIdentities**: [`SignalIdentity`](https://baileys.wiki/api-reference/type-aliases/SignalIdentity)\[]
