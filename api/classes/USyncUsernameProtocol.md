# USyncUsernameProtocol

> Class USyncUsernameProtocol in the Baileys API.

Defined in: [baileys/src/WAUSync/Protocols/USyncUsernameProtocol.ts:5](https://github.com/WhiskeySockets/Baileys/blob/master/packages/baileys/src/WAUSync/Protocols/USyncUsernameProtocol.ts#L5)

## Implements

* `USyncQueryProtocol`

## Constructors

### new USyncUsernameProtocol()

> **new USyncUsernameProtocol**(): [`USyncUsernameProtocol`](https://baileys.wiki/api-reference/classes/USyncUsernameProtocol)

#### Returns

[`USyncUsernameProtocol`](https://baileys.wiki/api-reference/classes/USyncUsernameProtocol)

## Properties

### name

> **name**: `string` = `'username'`

Defined in: [baileys/src/WAUSync/Protocols/USyncUsernameProtocol.ts:6](https://github.com/WhiskeySockets/Baileys/blob/master/packages/baileys/src/WAUSync/Protocols/USyncUsernameProtocol.ts#L6)

The name of the protocol

#### Implementation of

`USyncQueryProtocol.name`

## Methods

### getQueryElement()

> **getQueryElement**(): [`BinaryNode`](https://baileys.wiki/api-reference/type-aliases/BinaryNode)

Defined in: [baileys/src/WAUSync/Protocols/USyncUsernameProtocol.ts:8](https://github.com/WhiskeySockets/Baileys/blob/master/packages/baileys/src/WAUSync/Protocols/USyncUsernameProtocol.ts#L8)

Defines what goes inside the query part of a USyncQuery

#### Returns

[`BinaryNode`](https://baileys.wiki/api-reference/type-aliases/BinaryNode)

#### Implementation of

`USyncQueryProtocol.getQueryElement`

***

### getUserElement()

> **getUserElement**(`user`): `null` | [`BinaryNode`](https://baileys.wiki/api-reference/type-aliases/BinaryNode)

Defined in: [baileys/src/WAUSync/Protocols/USyncUsernameProtocol.ts:15](https://github.com/WhiskeySockets/Baileys/blob/master/packages/baileys/src/WAUSync/Protocols/USyncUsernameProtocol.ts#L15)

Defines what goes inside the user part of a USyncQuery

#### Parameters

##### user

[`USyncUser`](https://baileys.wiki/api-reference/classes/USyncUser)

#### Returns

`null` | [`BinaryNode`](https://baileys.wiki/api-reference/type-aliases/BinaryNode)

#### Implementation of

`USyncQueryProtocol.getUserElement`

***

### parser()

> **parser**(`node`): `null` | `string`

Defined in: [baileys/src/WAUSync/Protocols/USyncUsernameProtocol.ts:20](https://github.com/WhiskeySockets/Baileys/blob/master/packages/baileys/src/WAUSync/Protocols/USyncUsernameProtocol.ts#L20)

Parse the result of the query

#### Parameters

##### node

[`BinaryNode`](https://baileys.wiki/api-reference/type-aliases/BinaryNode)

#### Returns

`null` | `string`

Whatever the protocol is supposed to return

#### Implementation of

`USyncQueryProtocol.parser`
