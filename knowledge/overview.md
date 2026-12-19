# Baileys overview, installation, quickstart

SOURCES:
- https://baileys.wiki/introduction.md
- https://baileys.wiki/installation.md
- https://baileys.wiki/quickstart.md
- https://baileys.wiki/faq.md

## What Baileys is

WebSocket-based TypeScript library that speaks the WhatsApp Web binary Noise/protobuf
protocol directly — no browser, no Selenium, no Chromium. It connects via the WhatsApp
**Linked Devices** feature. It is **not** the WhatsApp Business API and **not** the
Mobile API (pairing-code auth is still Linked Devices, not Mobile API).

Not affiliated with WhatsApp/Meta. Docs explicitly forbid spam/stalkerware use.

## Capabilities (per official intro)

- Send/receive: text, images, video, audio, documents, stickers, polls, reactions,
  locations, contacts
- Streaming media upload/download (no full in-memory buffering)
- Groups: create, participants, metadata, join requests, ephemeral config
- Privacy controls, presence, typed real-time events, session persistence
- TypeScript-first: all public types exported, ships `.d.ts`

## Requirements

- **Node.js >= 20.0.0** (enforced by `engines` + a preinstall check; install fails otherwise)
- v7.x is **ESM-only** (see migration.md)

## Installation

```bash
npm install baileys
```
Every release is also published as `@whiskeysockets/baileys` with the same code and version. Install only one of the two, and match your import specifier to the package you installed (`baileys` is used in the examples below).

Do not install from a GitHub URL (since 7.1.0 the repository is a pnpm monorepo). To test unreleased changes, build locally from source:
```bash
git clone https://github.com/WhiskeySockets/Baileys
cd Baileys
corepack enable
pnpm install
pnpm build
```
Then run your script against `packages/baileys` in that checkout.
Source: https://baileys.wiki/installation.md.

Imports:
```typescript
import makeWASocket, { useMultiFileAuthState, DisconnectReason } from 'baileys'
```

### Optional peer dependencies

| Package | Purpose | Required |
| --- | --- | --- |
| `jimp` | image/sticker thumbnails (pure JS) | No |
| `sharp` | faster alternative to jimp | No |
| `link-preview-js` | rich URL previews in text messages | No |
| `ffmpeg` (system) | video thumbnails | No |
| `audio-decode` | audio processing support | No |

Without thumbnail deps, messages still send — thumbnails are just omitted.
`@hapi/boom` is a direct dependency of Baileys, used to inspect disconnect status codes.

## Canonical quickstart (current API — from official docs)

Use `autoConnect: false` so Baileys keeps one socket per account and runs `defaultReconnectPolicy` automatically after disconnects you did not ask for. Install `qrcode-terminal` separately to run the QR example. Sources: [Connection lifecycle](https://baileys.wiki/concepts/connection.md) and [defaultReconnectPolicy](https://baileys.wiki/api-reference/functions/defaultReconnectPolicy.md).

```typescript
import makeWASocket, { DisconnectReason, useMultiFileAuthState } from 'baileys'
import type { Boom } from '@hapi/boom'
import qrcode from 'qrcode-terminal'

async function connectToWhatsApp() {
    const { state, saveCreds } = await useMultiFileAuthState('auth_info_baileys')

    const sock = makeWASocket({
        auth: state,
        autoConnect: false, // enables built-in defaultReconnectPolicy
    })

    sock.ev.on('connection.update', (update) => {
        const { connection, lastDisconnect, qr } = update
        if (qr) {
            qrcode.generate(qr, { small: true }) // printQRInTerminal is deprecated
        }
        if (connection === 'close') {
            const statusCode = (lastDisconnect?.error as Boom)?.output?.statusCode
            console.log('closed with', statusCode, lastDisconnect?.initiatedBy)
            if (statusCode === DisconnectReason.loggedOut) {
                console.log('Logged out (401). Delete auth state before pairing again.')
            }
        } else if (connection === 'open') {
            console.log('opened connection')
        }
    })

    sock.ev.on('messages.upsert', async (event) => {
        if (event.type !== 'notify') return
        for (const m of event.messages) {
            if (m.key.fromMe) continue
            await sock.sendMessage(m.key.remoteJid!, { text: 'Hello from Baileys!' })
        }
    })

    sock.ev.on('creds.update', saveCreds) // mandatory — session is lost otherwise

    await sock.connect() // resolves when logged in
    return sock
}

connectToWhatsApp()
```

`defaultReconnectPolicy` reconnects at once on `restartRequired` (515), stops on `loggedOut` (401), `forbidden` (403), `multideviceMismatch` (411), `connectionReplaced` (440), a close from `disconnect()` or `logout()`, or when the account is not paired yet, and otherwise waits 1 s, 2 s, 4 s and so on up to 30 s plus up to 250 ms of jitter. For shutdown (including during reconnect backoff), call `await sock.disconnect()`. `await sock.logout()` unlinks this device and requires an open connection; if unlinking fails, fall back to `await sock.disconnect()`. Source: https://baileys.wiki/concepts/connection.md#close-a-connection.

Notes baked into the official quickstart:
- Filter `event.type === 'notify'` (real-time) and `!m.key.fromMe`.
- `m.key.remoteJid` is the chat JID (user or group).
- After first QR scan WhatsApp **forcibly disconnects**; reconnect (see errors.md,
  `DisconnectReason.restartRequired`).
- Auth folder contains long-lived Signal keys — gitignore it.

## FAQ knowledge (official answers)

- **Socket disconnects right after QR scan** → expected; reconnect on `restartRequired`.
- **QR not printing** → `printQRInTerminal` deprecated; render `qr` from `connection.update`.
- **"this message can take a while"** → implement `getMessage` in socket config.
- **`useMultiFileAuthState` in production?** → No; heavy disk I/O. Build a DB-backed
  store using its implementation as reference.
- **Full history** → `syncFullHistory: true` + `browser: Browsers.macOS('Desktop')`.
- **LIDs instead of phone numbers** → expected as of 7.x; see jids.md.
- **Rate-limited/banned sending to groups** → provide `cachedGroupMetadata`.
- **Always update WA Web version?** → No. Avoid `fetchLatestWaWebVersion` on every
  connect; the default shipped version is the recommended one; stay a version or two behind.
- **Phone notifications disappear** → `markOnlineOnConnect: false`, or send
  `sock.sendPresenceUpdate('unavailable')`.

Related: knowledge/authentication.md, knowledge/socket.md, knowledge/events.md
