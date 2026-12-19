# Patterns — authentication & session lifecycle

All patterns use current v7 APIs. Sources: official quickstart, auth guides, session-management guide.

## 1. Persistent QR login with built-in reconnect (canonical)

Use `autoConnect: false` so Baileys keeps one socket per account and runs `defaultReconnectPolicy` automatically after disconnects you did not ask for. Sources: [Connection lifecycle](https://baileys.wiki/concepts/connection.md) and [defaultReconnectPolicy](https://baileys.wiki/api-reference/functions/defaultReconnectPolicy.md).

```typescript
import makeWASocket, {
  DisconnectReason, useMultiFileAuthState, makeCacheableSignalKeyStore,
} from 'baileys'
import type { Boom } from '@hapi/boom'
import P from 'pino'
import qrcode from 'qrcode-terminal'

const logger = P({ level: 'silent' })

async function connectToWhatsApp() {
  const { state, saveCreds } = await useMultiFileAuthState('auth_info_baileys')

  const sock = makeWASocket({
    auth: {
      creds: state.creds,
      keys: makeCacheableSignalKeyStore(state.keys, logger),
    },
    autoConnect: false, // enables built-in defaultReconnectPolicy
  })

  sock.ev.on('creds.update', saveCreds)           // NEVER omit

  sock.ev.on('connection.update', ({ connection, lastDisconnect, qr }) => {
    if (qr) qrcode.generate(qr, { small: true })
    if (connection === 'open') {
      console.log('Connected to WhatsApp')
    } else if (connection === 'close') {
      const statusCode = (lastDisconnect?.error as Boom)?.output?.statusCode
      console.log('closed with', statusCode, lastDisconnect?.initiatedBy)
      if (statusCode === DisconnectReason.loggedOut) {
        // Delete auth state before pairing again
        console.log('Logged out (401). Delete auth state and re-pair.')
      }
    }
  })

  await sock.connect() // resolves when logged in
  return sock
}
connectToWhatsApp()
```

`defaultReconnectPolicy` reconnects at once on `restartRequired` (515, sent after pairing), stops on `loggedOut` (401), `forbidden` (403), `multideviceMismatch` (411), `connectionReplaced` (440), a close from `disconnect()` or `logout()`, or when the account is not paired yet, and otherwise waits 1 s, 2 s, 4 s and so on up to 30 s plus up to 250 ms of jitter. To shut down without unlinking, call `await sock.disconnect()`. To unlink permanently, call `await sock.logout()` and delete the auth state before pairing again.

## 2. Pairing-code login

```typescript
import makeWASocket, { useMultiFileAuthState } from 'baileys'
import readline from 'readline'

const rl = readline.createInterface({ input: process.stdin, output: process.stdout })
const question = (t: string) => new Promise<string>((r) => rl.question(t, r))

async function connect() {
  const { state, saveCreds } = await useMultiFileAuthState('auth_info_baileys')
  const sock = makeWASocket({ auth: state })

  sock.ev.on('connection.update', async ({ connection, qr }) => {
    // qr fires even in pairing mode — use it as the readiness trigger
    if (qr && !sock.authState.creds.registered) {
      const number = await question('Phone number (digits only, with country code):\n')
      try {
        // Rejects on server refusal since v7.2.0 (https://baileys.wiki/authentication/pairing-code.md)
        const code = await sock.requestPairingCode(number)
        console.log(`Pairing code: ${code}`)
      } catch (err) {
        console.error('Pairing code rejected:', err)
      }
    }
    if (connection === 'open') { console.log('Connected'); rl.close() }
  })

  sock.ev.on('creds.update', saveCreds)
}
connect()
```

## 3. Database-backed auth store (skeleton honoring the SignalKeyStore contract)

```typescript
import {
  initAuthCreds, BufferJSON, makeCacheableSignalKeyStore,
  AuthenticationCreds, AuthenticationState, SignalDataTypeMap, SignalDataSet,
} from 'baileys'

// db.get/set/del: your persistence; MUST be durable before resolving.
async function useDBAuthState(db: KV): Promise<{ state: AuthenticationState; saveCreds: () => Promise<void> }> {
  const raw = await db.get('creds')
  const creds: AuthenticationCreds = raw
    ? JSON.parse(raw, BufferJSON.reviver)
    : initAuthCreds()

  const state: AuthenticationState = {
    creds,
    keys: {
      async get(type, ids) {
        const out: { [id: string]: SignalDataTypeMap[typeof type] } = {}
        for (const id of ids) {
          const v = await db.get(`key:${type}:${id}`)
          if (v) out[id] = JSON.parse(v, BufferJSON.reviver)
        }
        return out
      },
      async set(data: SignalDataSet) {
        for (const type in data) {
          for (const id in data[type as keyof SignalDataTypeMap]) {
            const value = data[type as keyof SignalDataTypeMap]![id]
            const k = `key:${type}:${id}`
            if (value) await db.set(k, JSON.stringify(value, BufferJSON.replacer))
            else await db.del(k)   // null ⇒ delete, per the documented contract
          }
        }
      },
    },
  }
  return {
    state,
    saveCreds: async () => db.set('creds', JSON.stringify(state.creds, BufferJSON.replacer)),
  }
}
// v7.2.0 note: your store must handle types: 'app-state-sync-key', 'app-state-sync-version',
// 'device-list', 'identity-key', 'lid-mapping', 'message-secret', 'pre-key', 'sender-key',
// 'sender-key-memory', 'session', 'tctoken' (https://baileys.wiki/migration/v7-2-0.md).
```

## 4. Graceful shutdown

```typescript
process.on('SIGINT', async () => {
  // sock.end(err?) closes the socket without logging out (session stays valid)
  sock.end(undefined)
  process.exit(0)
})
// To permanently unlink the device instead: await sock.logout()
```
