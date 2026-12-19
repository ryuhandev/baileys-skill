# Patterns — error handling, reconnection, logging

## Contents

- [1. Built-in reconnect lifecycle (single source of truth for socket lifecycle)](#1-built-in-reconnect-lifecycle-single-source-of-truth-for-socket-lifecycle)
- [2. Wrapping sends](#2-wrapping-sends)
- [3. Logging setup (pino)](#3-logging-setup-pino)
- [4. Media expiry handling](#4-media-expiry-handling)
- [5. chatModify safety rule](#5-chatmodify-safety-rule)

## 1. Built-in reconnect lifecycle (single source of truth for socket lifecycle)

Use `autoConnect: false` with the built-in `defaultReconnectPolicy` (or a custom `reconnect` function that delegates to it). Sources: [Connection lifecycle](https://baileys.wiki/concepts/connection.md) and [defaultReconnectPolicy](https://baileys.wiki/api-reference/functions/defaultReconnectPolicy.md).

Integration example (requires a paired session or a QR/pairing handler, and your own `store` implementation for `getMessage`):

```typescript
import makeWASocket, {
  defaultReconnectPolicy, DisconnectReason, useMultiFileAuthState,
  makeCacheableSignalKeyStore, CacheStore,
} from 'baileys'
import type { Boom } from '@hapi/boom'
import NodeCache from '@cacheable/node-cache'
import P from 'pino'

const logger = P({ level: 'silent' })
// Keep caches outside startSock so they persist for the life of the socket/process
const msgRetryCounterCache = new NodeCache() as CacheStore

async function startSock() {
  const { state, saveCreds } = await useMultiFileAuthState('auth')
  const sock = makeWASocket({
    logger,
    auth: { creds: state.creds, keys: makeCacheableSignalKeyStore(state.keys, logger) },
    autoConnect: false,
    reconnect: ctx => {
      // ctx.error, ctx.statusCode, ctx.initiatedBy ('local' | 'server' | 'transport'),
      // ctx.attempt (1 for the first retry), ctx.isLoggedIn
      if (ctx.statusCode === DisconnectReason.unavailableService) return 60_000
      return defaultReconnectPolicy(ctx)
    },
    msgRetryCounterCache,
    getMessage: async (key) => store.get(key),      // your store
  })

  sock.ev.on('creds.update', saveCreds)

  sock.ev.on('connection.update', ({ connection, lastDisconnect }) => {
    if (connection !== 'close') return
    const statusCode = (lastDisconnect?.error as Boom)?.output?.statusCode
    logger.info({ statusCode, initiatedBy: lastDisconnect?.initiatedBy }, 'connection closed')
    if (statusCode === DisconnectReason.loggedOut) {
      logger.error('Logged out (401). Delete auth state before pairing again.')
    }
  })

  await sock.connect()
  return sock
}
startSock()
```
Notes:
- `defaultReconnectPolicy` handles disconnects you did not ask for: it reconnects at once on `restartRequired` (515, expected after QR scan/pairing), stops on `loggedOut` (401), `forbidden` (403), `multideviceMismatch` (411), `connectionReplaced` (440), a close from `disconnect()` or `logout()`, or when the account is not paired yet, and otherwise waits 1 s, 2 s, 4 s and so on up to 30 s plus up to 250 ms of jitter.
- Delete auth state only on `loggedOut` (401). Sources: https://baileys.wiki/authentication/session-management.md#stream-error-status-codes and https://baileys.wiki/concepts/connection.md#reconnect-policy.
- For shutdown (including during reconnect backoff), call `await sock.disconnect()`, which closes the connection, stops reconnecting, and keeps the socket reusable with `connect()`. `await sock.logout()` unlinks this device and requires an open connection; if unlinking fails, fall back to `await sock.disconnect()`. Source: https://baileys.wiki/concepts/connection.md#close-a-connection.

## 2. Wrapping sends

```typescript
async function safeSend(jid: string, content: AnyMessageContent) {
  try {
    return await sock.sendMessage(jid, content)
  } catch (err) {
    logger.error({ err, jid }, 'send failed')
    // Boom errors carry output.statusCode; inspect before deciding to retry
    return undefined
  }
}
```

## 3. Logging setup (pino)

```typescript
import P from 'pino'
const logger = P({ level: process.env.BAILEYS_LOG ?? 'silent' })
// debug level prints every binary frame — the official first step of protocol debugging
const sock = makeWASocket({ logger: logger.child({ class: 'baileys' }) })
```

## 4. Media expiry handling

```typescript
const stream = await downloadMediaMessage(m, 'stream', {}, {
  logger,
  reuploadRequest: sock.updateMediaMessage,  // handles 404/410 automatically
})
```

## 5. chatModify safety rule

```typescript
// NEVER call chatModify with empty/guessed lastMessages — can log out ALL devices.
const last = await getLastMessageInChat(jid)
if (last) await sock.chatModify({ archive: true, lastMessages: [last] }, jid)
// if you don't have the data, skip the operation
```
