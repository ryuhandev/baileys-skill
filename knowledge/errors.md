# Errors, connection states, disconnect handling

## Contents

- [Connection state machine](#connection-state-machine)
- [DisconnectReason (exact enum values from the API reference)](#disconnectreason-exact-enum-values-from-the-api-reference)
- [Message retry system](#message-retry-system)
- [Media errors](#media-errors)
- [Sync / app-state failures](#sync--app-state-failures)
- [Troubleshooting map (official)](#troubleshooting-map-official)
- [Debug procedure](#debug-procedure)
- [v7.1.0 - v7.2.0 error and stream changes](#v710---v720-error-and-stream-changes)

SOURCES:
- https://baileys.wiki/advanced/troubleshooting.md
- https://baileys.wiki/concepts/events.md
- api/enumerations/{DisconnectReason,RetryReason,SyncState}.md
- api/functions/{getCodeFromWSError,getErrorCodeFromStreamError,isMissingKeyError,getStatusCodeForMediaRetry}.md

## Connection state machine

`WAConnectionState = 'open' | 'connecting' | 'close'` — surfaced via
`connection.update` (`Partial<ConnectionState>`; also `qr`, `isNewLogin`, `isOnline`,
`receivedPendingNotifications`, `lastDisconnect: { error: Boom|Error|undefined, date }`).

Internal sync phases enum `SyncState`: `Connecting=0`, `AwaitingInitialSync=1`,
`Syncing=2`, `Online=3`.

**With default `autoConnect: true`, Baileys does NOT auto-reconnect** (reconnection is your responsibility). With `autoConnect: false`, the socket stays usable after a close and auto-reconnects using `defaultReconnectPolicy` unless `reconnect: false` or a custom `ReconnectPolicy` is set. Source: https://baileys.wiki/concepts/connection.md.

## DisconnectReason (exact enum values from the API reference)

| Member | Code | Guide-documented meaning / action |
| --- | --- | --- |
| `loggedOut` | 401 | Session revoked (device unlinked / logout). Reconnecting will NOT help — delete auth state, re-authenticate. |
| `forbidden` | 403 | Access forbidden. (Guide gives no further semantics — treat as terminal until verified.) |
| `connectionLost` | 408 | Network loss. Safe to reconnect. |
| `timedOut` | 408 | Timeout (same numeric code as connectionLost). Safe to reconnect. |
| `multideviceMismatch` | 411 | Multi-device mismatch. (No further guide semantics.) |
| `connectionClosed` | 428 | Connection closed. Safe to reconnect. |
| `connectionReplaced` | 440 | Another session took over with the same creds. Stop the duplicate before reconnecting. |
| `badSession` | 500 | WhatsApp reported an internal server error. Reconnect with backoff. |
| `unavailableService` | 503 | Service unavailable. |
| `restartRequired` | 515 | Expected after QR scan/pairing — just reopen the socket with the same auth state. |

Canonical reconnect lifecycle integration example (requires an existing `state` from an auth adapter such as `useSqliteAuthState`, a `creds.update` listener to persist credentials, and a paired session or QR/pairing handler; sources: https://baileys.wiki/authentication/session-management.md#stream-error-status-codes, https://baileys.wiki/concepts/connection.md#reconnect-policy, https://baileys.wiki/api-reference/functions/defaultReconnectPolicy.md):
```typescript
import makeWASocket, { defaultReconnectPolicy, DisconnectReason } from 'baileys'
import type { Boom } from '@hapi/boom'

const sock = makeWASocket({
  auth: state,
  autoConnect: false,
  reconnect: ctx => {
    // ctx.error, ctx.statusCode, ctx.initiatedBy ('local' | 'server' | 'transport'),
    // ctx.attempt (1 for the first retry), ctx.isLoggedIn
    if (ctx.statusCode === DisconnectReason.unavailableService) return 60_000
    return defaultReconnectPolicy(ctx)
  },
})

sock.ev.on('connection.update', ({ connection, lastDisconnect }) => {
  if (connection !== 'close') return
  const statusCode = (lastDisconnect?.error as Boom)?.output?.statusCode
  console.log('closed with', statusCode, lastDisconnect?.initiatedBy)
  if (statusCode === DisconnectReason.loggedOut) {
    // Delete auth state before pairing again
  }
})

await sock.connect()
```
`defaultReconnectPolicy` handles disconnects you did not ask for:
- `restartRequired` (515, sent after pairing): reconnect at once.
- `loggedOut` (401), `forbidden` (403), `multideviceMismatch` (411), `connectionReplaced` (440): stop (delete auth state only on `loggedOut` 401).
- A close from `disconnect()` or `logout()`: stop.
- Account not paired yet (for example the QR codes ran out): stop.
- Anything else: wait 1 s, 2 s, 4 s and so on up to 30 s plus up to 250 ms of jitter.

For shutdown (including during reconnect backoff), call `await sock.disconnect()` to close the connection and stop reconnecting while keeping the socket reusable with `connect()`. `await sock.logout()` unlinks the device and requires an open connection; if unlinking fails, fall back to `await sock.disconnect()`. Source: https://baileys.wiki/concepts/connection.md#close-a-connection.

## Message retry system

- Recipient fails to decrypt → sends retry receipt → YOUR side must return the original
  via SocketConfig `getMessage(key)` so Baileys can re-encrypt & resend. Without it:
  recipients see "this message can take a while" and delivery silently fails.
- `msgRetryCounterCache` (CacheStore) prevents infinite retry loops; keep it outside
  the socket-restart scope. `maxMsgRetryCount` default 5; `retryRequestDelayMs` 250.
- `RetryReason` enum (why an inbound message needs retry): `SignalErrorInvalidKey=2`,
  `SignalErrorFutureMessage=6`, `SignalErrorBadMac=7`,
  `BadBroadcastEphemeralSetting=10`, `AdvFailure=12`
  (full list: api/enumerations/RetryReason.md).
- `isMissingKeyError(err)` — detects missing-key decryption errors.
- `MessageRetryManager` class + `RecentMessage`/`RetryCounter`/`RetryStatistics`/
  `SessionRecreateHistory` interfaces back `enableRecentMessageCache` /
  `enableAutoSessionRecreation` config options.

## Media errors

- 404/410 downloading = media expired on WA servers → `sock.updateMediaMessage(msg)` or
  pass `reuploadRequest: sock.updateMediaMessage` to `downloadMediaMessage` (auto-retry).
- Results surface on `messages.media-update` (may carry `error: Boom`).
- `getStatusCodeForMediaRetry` maps retry result codes.

## Sync / app-state failures

- `isAppStateSyncIrrecoverable(err)` → if true, resync won't help.
- `sock.resyncAppState(collections, isInitialSync)` to force a resync.
- Malformed `chatModify` (bad/empty `lastMessages`) can trigger **logout on ALL
  devices** (official warning). Skip the op if you can't supply correct data.

## Troubleshooting map (official)

| Symptom | Cause | Fix |
| --- | --- | --- |
| Keeps dropping/reconnecting | no reconnect logic / loggedOut loop | DisconnectReason branch above |
| QR never appears | valid creds already exist | delete auth folder to force fresh QR |
| QR keeps refreshing | not scanned in time | render from `connection.update.qr`; check `qrTimeout` |
| "message can take a while" | no `getMessage` | wire message store into SocketConfig |
| Rate-limit/ban on groups | no `cachedGroupMetadata` | add group metadata cache |
| Logged out of all devices | malformed `chatModify` | always pass correct lastMessages |
| Session expired (401) | creds invalid / not saved | delete auth, re-scan; ALWAYS persist `creds.update` |
| Media 404 | expired media | `updateMediaMessage` / `reuploadRequest` |
| Decrypt failures after restart | key updates not persisted | ensure `keys.set` persists before resolving |

## Debug procedure

1. `logger: P({ level: 'debug' })` → every frame printed (tag/attrs/content).
2. Look for `failure` / `stream:error` tags; `getErrorCodeFromStreamError(node)`,
   `getCodeFromWSError(err)` map them to codes.
3. Community support: Baileys Discord (link in official troubleshooting page).

## v7.1.0 - v7.2.0 error and stream changes

- **`autoConnect: false` reconnect**: the "Baileys does NOT auto-reconnect" rule above
  applies to the default `autoConnect: true` mode. With `autoConnect: false`, the
  socket uses `defaultReconnectPolicy` unless `reconnect: false` or a custom
  `ReconnectPolicy` is set. Source: https://baileys.wiki/concepts/connection.md.
- **Stream error mapping (v7.2.0+)**: Baileys checks `<conflict>` before `code`.
  `<conflict type="replaced">` maps to `440` (`connectionReplaced`); any other
  conflict type and `code="516"` map to `401` (`loggedOut`); a stream error with no
  `code` and no `<conflict>` maps to `408` (`connectionLost`) instead of `500`
  (`badSession`). Source: https://baileys.wiki/migration/v7-2-0.md.
- **`sock.query()` timeouts (v7.1.0+)**: timeouts now throw a `Boom` with status
  `408` (`DisconnectReason.timedOut`) instead of returning `undefined`; reusing a
  message ID that is still waiting returns `409`. Source:
  https://baileys.wiki/migration/v7-1-0.md.
- **New error classes (v7.1.0+)**:
  - `AuthFileCorruptError` — thrown by `useMultiFileAuthState` on corrupt JSON files.
    Sources: https://baileys.wiki/api-reference/classes/AuthFileCorruptError.md,
    `lib/Utils/use-multi-file-auth-state.d.ts:8` (`baileys@7.2.4`).
  - `LTHashMismatchError` — exported error for app-state LT-Hash mismatches.
    Sources: https://baileys.wiki/api-reference/classes/LTHashMismatchError.md,
    `lib/Utils/chat-utils.d.ts:8` (`baileys@7.2.4`).

Related: authentication.md, events.md, media.md, mistakes/common-mistakes.md.
