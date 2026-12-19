# SignalKeyStoreWithRecordTransaction

> Variant of SignalKeyStoreWithTransaction that requires

> **SignalKeyStoreWithRecordTransaction**: [`SignalKeyStoreWithTransaction`](https://baileys.wiki/api-reference/type-aliases/SignalKeyStoreWithTransaction) & `object`

Defined in: [baileys/src/Types/Auth.ts:170](https://github.com/WhiskeySockets/Baileys/blob/master/packages/baileys/src/Types/Auth.ts#L170)

Variant of [SignalKeyStoreWithTransaction](https://baileys.wiki/api-reference/type-aliases/SignalKeyStoreWithTransaction.md) that requires
`transactWith`. Baileys' own `addTransactionCapability` returns this
concrete shape, so internal call sites (`libsignal`, `messages-send`,
etc.) get the precise method signature without needing to null-check the
optional `transactWith` field on every call.

Third-party stores can opt in by implementing this interface explicitly
when they're ready for the record-scoped API. Stores that only implement
the legacy `transaction()` continue to satisfy
[SignalKeyStoreWithTransaction](https://baileys.wiki/api-reference/type-aliases/SignalKeyStoreWithTransaction.md) and stay compatible.

## Type declaration

### transactWith()

#### Type Parameters

• **T**

#### Parameters

##### scope

[`TransactionScope`](https://baileys.wiki/api-reference/type-aliases/TransactionScope)

##### work

() => `Promise`\<`T`>

#### Returns

`Promise`\<`T`>
