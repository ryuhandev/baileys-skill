# USyncContactProtocol

> Class USyncContactProtocol in the Baileys API.

Defined in: [baileys/src/WAUSync/Protocols/USyncContactProtocol.ts:5](https://github.com/WhiskeySockets/Baileys/blob/master/packages/baileys/src/WAUSync/Protocols/USyncContactProtocol.ts#L5)

## Implements

* `USyncQueryProtocol`

## Constructors

### new USyncContactProtocol()

> **new USyncContactProtocol**(): [`USyncContactProtocol`](https://baileys.wiki/api-reference/classes/USyncContactProtocol)

#### Returns

[`USyncContactProtocol`](https://baileys.wiki/api-reference/classes/USyncContactProtocol)

## Properties

### name

> **name**: `string` = `'contact'`

Defined in: [baileys/src/WAUSync/Protocols/USyncContactProtocol.ts:6](https://github.com/WhiskeySockets/Baileys/blob/master/packages/baileys/src/WAUSync/Protocols/USyncContactProtocol.ts#L6)

The name of the protocol

#### Implementation of

`USyncQueryProtocol.name`

## Methods

### getQueryElement()

> **getQueryElement**(): [`BinaryNode`](https://baileys.wiki/api-reference/type-aliases/BinaryNode)

Defined in: [baileys/src/WAUSync/Protocols/USyncContactProtocol.ts:8](https://github.com/WhiskeySockets/Baileys/blob/master/packages/baileys/src/WAUSync/Protocols/USyncContactProtocol.ts#L8)

Defines what goes inside the query part of a USyncQuery

#### Returns

[`BinaryNode`](https://baileys.wiki/api-reference/type-aliases/BinaryNode)

#### Implementation of

`USyncQueryProtocol.getQueryElement`

***

### getUserElement()

> **getUserElement**(`user`): [`BinaryNode`](https://baileys.wiki/api-reference/type-aliases/BinaryNode)

Defined in: [baileys/src/WAUSync/Protocols/USyncContactProtocol.ts:15](https://github.com/WhiskeySockets/Baileys/blob/master/packages/baileys/src/WAUSync/Protocols/USyncContactProtocol.ts#L15)

Defines what goes inside the user part of a USyncQuery

#### Parameters

##### user

[`USyncUser`](https://baileys.wiki/api-reference/classes/USyncUser)

#### Returns

[`BinaryNode`](https://baileys.wiki/api-reference/type-aliases/BinaryNode)

#### Implementation of

`USyncQueryProtocol.getUserElement`

***

### parser()

> **parser**(`node`): `boolean`

Defined in: [baileys/src/WAUSync/Protocols/USyncContactProtocol.ts:50](https://github.com/WhiskeySockets/Baileys/blob/master/packages/baileys/src/WAUSync/Protocols/USyncContactProtocol.ts#L50)

Parse the result of the query

#### Parameters

##### node

[`BinaryNode`](https://baileys.wiki/api-reference/type-aliases/BinaryNode)

#### Returns

`boolean`

Whatever the protocol is supposed to return

#### Implementation of

`USyncQueryProtocol.parser`
