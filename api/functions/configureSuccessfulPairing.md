# configureSuccessfulPairing

> Function configureSuccessfulPairing in the Baileys API.

> **configureSuccessfulPairing**(`stanza`, `__namedParameters`): `object`

Defined in: [baileys/src/Utils/validate-connection.ts:159](https://github.com/WhiskeySockets/Baileys/blob/master/packages/baileys/src/Utils/validate-connection.ts#L159)

## Parameters

### stanza

[`BinaryNode`](https://baileys.wiki/api-reference/type-aliases/BinaryNode)

### \_\_namedParameters

`Pick`\<[`AuthenticationCreds`](https://baileys.wiki/api-reference/type-aliases/AuthenticationCreds), `"signedIdentityKey"` | `"advSecretKey"` | `"signalIdentities"`>

## Returns

`object`

### creds

> **creds**: `Partial`\<[`AuthenticationCreds`](https://baileys.wiki/api-reference/type-aliases/AuthenticationCreds)> = `authUpdate`

### reply

> **reply**: [`BinaryNode`](https://baileys.wiki/api-reference/type-aliases/BinaryNode)
