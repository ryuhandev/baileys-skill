# Authentication: QR, pairing code, session management, credentials

SOURCES:
- https://baileys.wiki/authentication/qr-code.md
- https://baileys.wiki/authentication/pairing-code.md
- https://baileys.wiki/authentication/session-management.md
- https://baileys.wiki/api-reference/functions/useMultiFileAuthState.md
- https://baileys.wiki/api-reference/type-aliases/AuthenticationCreds.md
- https://baileys.wiki/api-reference/type-aliases/SignalDataTypeMap.md

## The auth state model

```typescript
type AuthenticationState = {
  creds: AuthenticationCreds   // account identity + registration info
  keys: SignalKeyStore         // Signal Protocol session keys
}
```
**Both parts must be saved and restored together. Losing either one breaks the session.**

`AuthenticationCreds` fields (from api/type-aliases/AuthenticationCreds.md; it also
extends SignalCreds):
`account?`, `accountSettings`, `accountSyncCounter`, `additionalData?`, `advSecretKey`,
`firstUnuploadedPreKeyId`, `lastAccountSyncTimestamp?`, `lastPropHash`, `me?`,
`myAppStateKeyId?`, `nextPreKeyId`, `noiseKey`, `pairingCode`,
`pairingEphemeralKeyPair`, `platform?`, `processedHistoryMessages`, `registered`,
`routingInfo`, `signalIdentities?` (+ SignalCreds: registrationId, signedIdentityKey,
signedPreKey — see api/type-aliases/SignalCreds.md).

`SignalKeyStore` contract:
```typescript
type SignalKeyStore = {
  get<T extends keyof SignalDataTypeMap>(type: T, ids: string[]):
    Promise<{ [id: string]: SignalDataTypeMap[T] }>
  set(data: SignalDataSet): Promise<void>
  clear?(): Promise<void>
}
```
`get` returns a map of requested IDs; `set` must **durably persist each entry (or
delete when value is null) before resolving**. `SignalKeyStoreWithTransaction.transaction()`
is deprecated (scheduled for removal in v8); use `SignalKeyStoreWithRecordTransaction.transactWith`
(https://baileys.wiki/api-reference/type-aliases/SignalKeyStoreWithTransaction.md).

`SignalDataTypeMap` key types (v7 — custom stores MUST support all of these):
`app-state-sync-key`, `app-state-sync-version`, `device-list`, `identity-key`,
`lid-mapping`, `message-secret` (added in v7.2.0), `pre-key`, `sender-key`,
`sender-key-memory`, `session`, `tctoken`.
(`lid-mapping`, `device-list`, `tctoken` are the v7 additions; `message-secret` was
added in v7.2.0 — see https://baileys.wiki/migration/v7-2-0.md. Custom stores should
also implement `clear()`, `list(type)`, and `listIds(type)` — added in v7.1.0,
https://baileys.wiki/migration/v7-1-0.md.)

## useSqliteAuthState (v7.1.0+, node:sqlite in v7.2.4+)

```typescript
const { state, saveCreds, close } = await useSqliteAuthState({ dbPath: './auth.db' })
```
- Cross-process safe SQLite auth store with atomic per-call transactions
  (`BEGIN IMMEDIATE; ...; COMMIT`) and `list`/`listIds` enumeration.
  Sources: https://baileys.wiki/api-reference/functions/useSqliteAuthState.md,
  `lib/Utils/use-sqlite-auth-state.d.ts:76` (`baileys@7.2.4`).
- In v7.2.4+, `driver` accepts `'better-sqlite3'` or `'node:sqlite'` (default:
  `better-sqlite3` when loadable, otherwise `node:sqlite`). `database` also accepts
  an open `DatabaseSync`. Works without a flag on Node 22.13+ and 23.4+, including
  Termux. Source: https://baileys.wiki/release-notes/v7-2-4.md.
- Call `close()` to close the underlying SQLite handle; reopening the same `dbPath`
  resumes the session.

## migrateAuthState (v7.1.0+)

```typescript
const source = await useMultiFileAuthState('auth_info_baileys')
const destination = await useSqliteAuthState({ dbPath: './auth.db' })
const result = await migrateAuthState({
  from: source.state,
  to: destination.state,
})
await destination.saveCreds()
```
- Copies Signal records from `from` (must implement `list(type)`) to `to`, and
  copies credentials **in memory only**. Pass `source.state` and `destination.state`
  as `AuthenticationState` values, then await `destination.saveCreds()` on the
  destination adapter before reopening the store, or you may need to pair again.
  Sources: https://baileys.wiki/api-reference/functions/migrateAuthState.md,
  https://baileys.wiki/api-reference/functions/useSqliteAuthState.md,
  `lib/Utils/migrate-auth-state.d.ts:18,60` (`baileys@7.2.4`).
- Defaults `skipExisting: true`. Destination `listIds(type)` is optional
  (`lib/Types/Auth.d.ts:148`, `lib/Utils/migrate-auth-state.d.ts:24`), but skipping
  existing destination records depends on successful ID enumeration per type — if
  unavailable or failing for a type, a retry can overwrite existing records of that
  type. Source is never mutated.

## useMultiFileAuthState (deprecated in v7.1.0)

```typescript
const { state, saveCreds } = await useMultiFileAuthState('auth_info_baileys')
// state: AuthenticationState, saveCreds: () => Promise<void>
```
- **Deprecated in v7.1.0** in favour of `useSqliteAuthState`. Updated to perform
  atomic writes with a `.bak` copy and throw `AuthFileCorruptError` on corrupt files
  (source: https://baileys.wiki/migration/v7-1-0.md,
  `lib/Utils/use-multi-file-auth-state.d.ts:8` in `baileys@7.2.4`).
- Stores creds + Signal keys as JSON files in the folder (created if missing).
- Official docs: **NOT recommended for production** (heavy disk I/O, "will cause auth
  errors" at scale). Use its implementation
  (src/Utils/use-multi-file-auth-state.ts) as the reference for a DB-backed store.
- Wire `sock.ev.on('creds.update', saveCreds)` — Baileys calls it after the initial QR
  scan and whenever Signal keys rotate. Skipping it = re-scan on every restart.

## initAuthCreds

`initAuthCreds(): AuthenticationCreds` — generates fresh credentials for a brand-new
session (used when building custom auth stores).

## makeCacheableSignalKeyStore

```typescript
makeCacheableSignalKeyStore(store: SignalKeyStore, logger?: ILogger, _cache?: CacheStore): SignalKeyStore
```
Adds an in-memory cache layer (default: NodeCache-backed, **5-minute TTL**) to cut disk
I/O — every message triggers Signal key lookups. Production pattern:

```typescript
const sock = makeWASocket({
  auth: {
    creds: state.creds,
    keys: makeCacheableSignalKeyStore(state.keys, logger),
  },
})
```

## BufferJSON

Auth data contains `Buffer`/`Uint8Array` values. Plain JSON round-trips corrupt them.
```typescript
import { BufferJSON } from 'baileys'
const s = JSON.stringify(creds, BufferJSON.replacer)
const restored = JSON.parse(s, BufferJSON.reviver)
```

## QR code flow

1. `makeWASocket({ auth: state })` with no registered creds.
2. `connection.update` fires with a `qr` string → render it yourself
   (`qrcode-terminal`, `qrcode`, or send to frontend). **`printQRInTerminal` is
   deprecated/removed** — never set it.
3. User scans (Settings → Linked Devices → Link a Device).
4. WhatsApp **forcibly disconnects** so Baileys can reconnect with full credentials —
   expected; reconnect on `DisconnectReason.restartRequired` (515).
5. Browser identity (`browser` config) affects Linked-Devices label AND how much
   history is delivered (desktop identities get more).

## Pairing code flow

1. Create socket normally; ignore the `qr` string.
2. Guard on `sock.authState.creds.registered === false`.
3. `const code = await sock.requestPairingCode(number)` → 8-digit string.
   - Signature: `requestPairingCode(phoneNumber: string, customPairingCode?: string): Promise<string>`
   - Number: country code + digits only. No `+`, `-`, `()`, spaces.
     `'15551234567'` ✓, `'+1 (555) 123-4567'` ✗.
4. User enters it: Linked Devices → Link with phone number instead.
5. Official timing pattern: **trigger the request from the `qr` field of
   `connection.update`** (the qr event fires even in pairing mode) — not immediately
   after socket creation, because the socket may not be ready.
6. Limits (per WhatsApp): one device per phone number via this method. It is NOT the
   Mobile API.

```typescript
sock.ev.on('connection.update', async ({ connection, qr }) => {
  if (qr && !sock.authState.creds.registered) {
    const code = await sock.requestPairingCode('15551234567')
    console.log(`Pairing code: ${code}`)
  }
})
```

## Session lifecycle interaction

- `creds.update` → persist immediately. Signal sessions may re-key on ANY
  send/receive; unsaved key updates ⇒ later decryption failures.
- `connection.update` close with `DisconnectReason.loggedOut` (401) → session revoked
  (e.g. device unlinked in the app). Delete auth folder, re-authenticate. Reconnecting
  with the same creds will not help.
- Any other close code → safe to reconnect with the same auth state.
- `sock.logout(msg?)` → Promise<void>: logs out of WhatsApp (invalidates the session
  server-side).

## Security notes (official)

- Auth folder contents ≈ SSH private key. Keep out of VCS; never mix auth state into
  the same table as messages.

Related: socket.md (auth option), events.md (creds.update, connection.update),
errors.md (DisconnectReason), migration.md (v7 SignalDataTypeMap keys; v8 new auth format),
patterns/authentication.md.
