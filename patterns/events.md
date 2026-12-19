# Patterns — event handling

## Contents

- [1. ev.process — the officially recommended pattern](#1-evprocess--the-officially-recommended-pattern)
- [2. Individual listeners (fine for simple bots)](#2-individual-listeners-fine-for-simple-bots)
- [3. Startup sequencing](#3-startup-sequencing)
- [4. Raw protocol hooks (CB:)](#4-raw-protocol-hooks-cb)

## 1. ev.process — the officially recommended pattern

Use `autoConnect: false` so Baileys manages reconnection automatically with `defaultReconnectPolicy`. Sources: [Connection lifecycle](https://baileys.wiki/concepts/connection.md) and [defaultReconnectPolicy](https://baileys.wiki/api-reference/functions/defaultReconnectPolicy.md).

Integration example (requires a QR renderer for fresh pairing, or a paired auth state, plus your own `getMessage` store for poll vote aggregation):

```typescript
import makeWASocket, {
  DisconnectReason, fetchLatestBaileysVersion, getAggregateVotesInPollMessage,
  makeCacheableSignalKeyStore, useMultiFileAuthState,
} from 'baileys'
import type { Boom } from '@hapi/boom'
import P from 'pino'

const logger = P({ level: 'silent' })

async function startSock() {
  const { state, saveCreds } = await useMultiFileAuthState('baileys_auth_info')
  const { version } = await fetchLatestBaileysVersion()

  const sock = makeWASocket({
    version, logger,
    auth: { creds: state.creds, keys: makeCacheableSignalKeyStore(state.keys, logger) },
    autoConnect: false, // enables built-in defaultReconnectPolicy
  })

  sock.ev.process(async (events) => {
    if (events['connection.update']) {
      const { connection, lastDisconnect, qr } = events['connection.update']
      if (qr) { /* render QR */ }
      if (connection === 'close') {
        const statusCode = (lastDisconnect?.error as Boom)?.output?.statusCode
        console.log('closed with', statusCode, lastDisconnect?.initiatedBy)
        if (statusCode === DisconnectReason.loggedOut) {
          // Delete auth state before pairing again
        }
      }
    }

    if (events['creds.update']) await saveCreds()

    if (events['messaging-history.set']) {
      const { chats, contacts, messages, isLatest } = events['messaging-history.set']
      // batch-persist to DB
    }

    if (events['messages.upsert']) {
      const { messages, type } = events['messages.upsert']
      if (type === 'notify') for (const msg of messages) { /* handle */ }
    }

    if (events['messages.update']) {
      for (const { key, update } of events['messages.update']) {
        if (update.pollUpdates) { /* aggregate votes via getMessage + getAggregateVotesInPollMessage */ }
      }
    }

    if (events['group-participants.update']) { /* ... */ }
    if (events['presence.update']) { /* ... */ }
    if (events['call']) {
      for (const call of events['call'])
        if (call.status === 'offer') await sock.rejectCall(call.id, call.from)
    }
  })

  await sock.connect()
  return sock
}
```

With `autoConnect: false`, `defaultReconnectPolicy` reconnects at once on `restartRequired` (515), stops on `loggedOut` (401), `forbidden` (403), `multideviceMismatch` (411), `connectionReplaced` (440), a close from `disconnect()` or `logout()`, or when the account is not paired yet, and otherwise waits 1 s, 2 s, 4 s and so on up to 30 s plus up to 250 ms of jitter. For shutdown (including during reconnect backoff), call `await sock.disconnect()` to close and stop reconnecting. `await sock.logout()` unlinks the device and requires an open connection; if unlinking fails, fall back to `await sock.disconnect()`. Source: https://baileys.wiki/concepts/connection.md#close-a-connection.

Why `ev.process`: events fired in the same async tick arrive batched (e.g. a history
chunk of 500 messages + 200 chat updates = ONE callback), avoiding partial state.

## 2. Individual listeners (fine for simple bots)

```typescript
const handler = ({ messages }: BaileysEventMap['messages.upsert']) => { /* ... */ }
sock.ev.on('messages.upsert', handler)
sock.ev.off('messages.upsert', handler)   // same reference to unsubscribe
```

## 3. Startup sequencing

Wait for `receivedPendingNotifications: true` on `connection.update` before treating
incoming events as strictly real-time (history/offline delivery completes first).

## 4. Raw protocol hooks (CB:)

```typescript
import type { BinaryNode } from 'baileys'
sock.ws.on('CB:edge_routing', (node: BinaryNode) => { /* runs before high-level events */ })
sock.ws.on('CB:ib,,dirty', (node: BinaryNode) => { /* tag + child-tag filter */ })
```
