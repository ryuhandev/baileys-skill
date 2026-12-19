# buildAddonJidCandidates

> JID pairs to try, in WA Web's order (WAWebAddonEncryption.decryptAddOn):

> **buildAddonJidCandidates**(`original`, `addon`): [`AddonJidPair`](https://baileys.wiki/api-reference/type-aliases/AddonJidPair)\[]

Defined in: [baileys/src/Utils/message-addon.ts:249](https://github.com/WhiskeySockets/Baileys/blob/master/packages/baileys/src/Utils/message-addon.ts#L249)

JID pairs to try, in WA Web's order (`WAWebAddonEncryption.decryptAddOn`):
LID/LID, PN/PN, the forms as stored, then the mixed pairs WA logs as
`addon-asymmetric-decryption-*`. Remaining combinations follow so bot and
hosted JIDs still get a chance.

## Parameters

### original

[`AddonJidForms`](https://baileys.wiki/api-reference/type-aliases/AddonJidForms)

### addon

[`AddonJidForms`](https://baileys.wiki/api-reference/type-aliases/AddonJidForms)

## Returns

[`AddonJidPair`](https://baileys.wiki/api-reference/type-aliases/AddonJidPair)\[]
