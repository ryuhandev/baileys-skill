# Migration & deprecation map (v6 → v7 → v8)

## Contents

- [v7 breaking changes (CURRENT major version)](#v7-breaking-changes-current-major-version)
- [v7.1.0 - v7.2.4 additions and behaviour changes](#v710---v724-additions-and-behaviour-changes)
- [v8 (removed from live wiki index)](#v8-removed-from-live-wiki-index)
- [Legacy-code smell checklist (agent: flag & fix these)](#legacy-code-smell-checklist-agent-flag--fix-these)

SOURCES:
- https://baileys.wiki/migration/v7.md
- https://baileys.wiki/migration/v8.md
- https://baileys.wiki/faq.md, guide warnings across pages

## v7 breaking changes (CURRENT major version)

### 1. LIDs are default
- New Signal sessions created in LID form; existing sessions auto-migrated.
- Auth state MUST support new `SignalDataTypeMap` keys: `lid-mapping`, `device-list`,
  `tctoken` — update custom auth stores BEFORE upgrading.
- `onWhatsApp()` no longer returns LIDs → use
  `sock.signalRepository.lidMapping.getLIDForPN / getLIDsForPNs / getPNForLID`
  (+ `storeLIDPNMapping(s)`). LID→PN only works for cached pairs.
- `MessageKey` gained `remoteJidAlt` (DMs) and `participantAlt` (groups/broadcasts/channels).
- `GroupMetadata`: paired PN fields (`owner`/`ownerPn`, `descOwner`/`descOwnerPn`, …).
- `Contact`: single `id` + `phoneNumber` (when id is LID) + `lid` (when id is PN);
  separate jid/lid fields removed.
- New event `lid-mapping.update` (not always emitted yet).
- New enum `WAMessageAddressingMode` (`'pn' | 'lid'`).
- Phone sharing flags: `{ requestPhoneNumber: true }`, `{ sharePhoneNumber: true }`.

### 2. Removed / renamed APIs
| Old | Status | Replacement |
| --- | --- | --- |
| `isJidUser` | REMOVED | `isPnUser` or `isLidUser` |
| `makeInMemoryStore` | REMOVED (v7) | build your own store (data-store.md) |
| `printQRInTerminal` | DEPRECATED (marked removed in socket-config guide) | render `qr` from `connection.update` |
| proto `.fromObject()` | REMOVED | `.create()` |
| most proto helpers | REMOVED (bundle slimming) | only `.create()`, `.encode()`, `.decode()` remain; prefer new `decodeAndHydrate()` over plain `decode()` for the pbjs quirk |
| delivery ACKs | NO LONGER SENT | (WhatsApp was banning accounts sending them; off is the safe default) |
| `mobile` socket option | DEPRECATED | Mobile API not supported |

### 3. ESM only
- v7 is ESM-only. Either set `"type": "module"` and use `import`, or from CJS:
```js
async function main() {
  const { default: makeWASocket } = await import('baileys')
}

main()
```
- Readers who installed `@whiskeysockets/baileys` should import that name instead.
- Repo itself uses Yarn 4 via corepack (contributors only).

### 4. Serialization
- Use `BufferJSON.replacer` / `BufferJSON.reviver` when JSON-serializing protos/creds —
  plain JSON corrupts Buffer fields.

### 5. Meta Coexistence
- v7 can pair/send/receive with WhatsApp Business accounts connected to the Meta API
  (Coexistence). Marked experimental.

## v7.1.0 - v7.2.4 additions and behaviour changes

- **v7.1.0** (https://baileys.wiki/migration/v7-1-0.md):
  - `useMultiFileAuthState` deprecated; replaced by `useSqliteAuthState` and
    `migrateAuthState` (pass `from: source.state` and `to: destination.state`, then
    await `destination.saveCreds()` on the destination adapter after migration).
  - `SignalKeyStore` adds `clear()`, `list()`, and `listIds()`.
  - `keys.transaction(work, key)` deprecated in favour of
    `keys.transactWith({ records }, work)`.
  - `autoConnect: false` lifecycle (`connect()`, `disconnect()`, `destroy()`,
    `reconnect`).
  - `sock.query()` timeouts throw `Boom` 408; duplicate waiting ID throws 409.
  - `WHATSAPP_RUST_BRIDGE_*` env vars renamed to `BAILEYS_CORE_*`.
- **v7.2.0** (https://baileys.wiki/migration/v7-2-0.md):
  - `SignalDataTypeMap` adds `message-secret`.
  - `recentMessageCache` default changed to 256 messages, no TTL.
  - In direct chats, delivery/read/played receipts no longer overwrite
    `messageTimestamp` in `messages.update`; read receipt times from
    `message-receipt.update` (group and status receipts already use per-member
    receipt events without updating message status —
    https://baileys.wiki/migration/v7-2-0.md,
    https://baileys.wiki/messaging/receipts.md).
  - `requestPairingCode` now waits for server acceptance and throws on refusal.
  - `uploadPreKeys()` default raised from 5 to 812.
  - Node.js media uploads time out per host after 60 s without progress
    (`mediaUploadTimeoutMs`, `0` disables).
- **v7.2.3** (https://baileys.wiki/release-notes/v7-2-3.md):
  - Status reactions no longer need `statusJidList`; require `key.participant` for
    contacts' statuses.
  - Keep-alive closes dead connections with `DisconnectReason.connectionLost` (408)
    after `keepAliveIntervalMs + 5 s`.
  - `fetchAgent` now applies to media downloads, history sync, and app state downloads.
- **v7.2.4** (https://baileys.wiki/release-notes/v7-2-4.md):
  - `useSqliteAuthState` supports `driver: 'better-sqlite3' | 'node:sqlite'` (works on
    Node 22.13+/23.4+ and Termux).
  - `buttonsMessage` sending is retired (`sendMessage` throws 400); use `replyButtons`
    or `interactive` with `<native_flow name="mixed">`.
  - Scheduled messages (`scheduledTimestamp`, `unscheduleMessage`), native
    `stickerPack` sending/ZIP download, and username methods added.

## v8 (removed from live wiki index)

`migration/v8.md` is no longer listed in https://baileys.wiki/llms.txt (the existing
mirror file is retained as an archive). Earlier notes:
- Class-based architecture replaces the factory pattern.
- Foundation for whatsmeow code adoption.
- **New auth state format**: run the provided migration helper as a one-time separate
  script per client BEFORE deploying v8 runtime; unmigrated clients won't connect.
- Watch GitHub releases / whiskey.so/migrate-latest for final API.

## Legacy-code smell checklist (agent: flag & fix these)

1. `printQRInTerminal: true` → deprecated; render qr yourself.
2. `makeInMemoryStore(...)` → removed.
3. `isJidUser(...)` → removed.
4. `require('@whiskeysockets/baileys')` → ESM-only.
5. `proto.X.fromObject(...)` → `.create()`.
6. Assuming participants/senders are always `@s.whatsapp.net` → LID-aware code needed.
7. Custom SignalKeyStore without `lid-mapping`/`device-list`/`tctoken` → will break.
8. Fetching latest WA Web version every boot → discouraged; default version recommended.
9. Old `@adiwajshing/baileys` import scope → current scope is `@whiskeysockets/baileys`.
   (Scope change is implied by current install docs; the old scope itself is not
   discussed in the current documentation.)

CURRENT DOCUMENTATION WINS: when an internet tutorial conflicts with the above, prefer
this snapshot and the verbatim files in api/ and references/guides/.
