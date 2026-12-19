# Sources & traceability

## Contents

- [Source-of-truth priority (as used to build this skill)](#source-of-truth-priority-as-used-to-build-this-skill)
- [URL mapping](#url-mapping)
- [Inventory counts (current live index and archive)](#inventory-counts-current-live-index-and-archive)
- [Recorded documentation conflicts](#recorded-documentation-conflicts)
- [Unverified / not-documented markers](#unverified--not-documented-markers)
- [Refresh notes and conflict resolution (baileys@7.2.4)](#refresh-notes-and-conflict-resolution-baileys724)
- [Removed pages archive](#removed-pages-archive)

Original snapshot date: **2026-09-13** (1,040 URLs). Refreshed against https://baileys.wiki/llms.txt and https://baileys.wiki/_llms/en/api-reference.txt (**525 live URLs** in `references/llms-inventory-urls.txt`, plus **594 archived pages** retained on disk).

## Source-of-truth priority (as used to build this skill)

1. Current official guides (baileys.wiki docs pages) — mirrored verbatim in
   `references/guides/` (llms.txt boilerplate header stripped, content unmodified).
2. Current official API reference (TypeDoc from master) — mirrored verbatim in
   `api/{functions,type-aliases,interfaces,enumerations,classes,variables}/`.
3. Official migration docs — `references/guides/migration_v7.md`, `migration_v8.md`.
4. Official protobuf reference — mirrored in `api/proto/`.
5. Baileys source on GitHub — each API page's "Defined in" line links the exact
   file/line; use only to clarify undocumented behavior.

## URL mapping

| Skill path | Original URL pattern |
| --- | --- |
| `references/guides/<section>_<page>.md` | `https://baileys.wiki/<section>/<page>.md` |
| `api/functions/<Name>.md` | `https://baileys.wiki/api-reference/functions/<Name>.md` |
| `api/type-aliases/<Name>.md` | `https://baileys.wiki/api-reference/type-aliases/<Name>.md` |
| `api/interfaces/<Name>.md` | `https://baileys.wiki/api-reference/interfaces/<Name>.md` |
| `api/enumerations/<Name>.md` | `https://baileys.wiki/api-reference/enumerations/<Name>.md` |
| `api/classes/<Name>.md` | `https://baileys.wiki/api-reference/classes/<Name>.md` |
| `api/variables/<Name>.md` | `https://baileys.wiki/api-reference/variables/<Name>.md` |
| `api/proto/<path>.md` | `https://baileys.wiki/proto-reference/<path>.md` |

## Inventory counts (current live index and archive)

| Category | Count | Status |
| --- | ---: | :--- |
| Guide/docs pages (intro, auth, concepts, messaging, features, advanced, calls, release notes, migration, community) | 55 | live, mirrored verbatim |
| api-reference (overview 1 + functions 196 + type-aliases 166 + interfaces 20 + enumerations 12 + classes 11 + variables 64) | 470 | live, mirrored verbatim |
| **Live total (`references/llms-inventory-urls.txt`)** | **525** | **mirrored verbatim** |
| proto-reference (`api/proto/**`) | 593 | archived (removed from live index) |
| migration v8 guide (`references/guides/migration_v8.md`) | 1 | archived (removed from live index) |

Community pages (contributing, translations, sponsor) were read but intentionally not
turned into knowledge files — they contain no API knowledge. They remain accessible at
https://baileys.wiki/community/*.

## Recorded documentation conflicts

1. `getBroadcastListInfo` — used in the Broadcasts & Stories guide example, but not
   present among socket members in the generated `makeWASocket` reference. Preference:
   generated reference for existence; flagged in knowledge/broadcasts-stories.md.
2. `chatModify` clear operation — guide shows `{ clear: { messages: [...] } }`;
   ChatModification type shows `{ clear: boolean }` plus a separate `deleteForMe`
   member. Both recorded in knowledge/chats.md; check the type page + source line if
   exactness matters.
3. `syncFullHistory` default — socket-config guide states default `true`; older
   ecosystem lore says `false`. Guide wins (recorded in knowledge/socket.md).
4. `timedOut` and `connectionLost` share numeric code 408 in `DisconnectReason` —
   not a conflict, but code-based switch statements must handle the alias.

## Unverified / not-documented markers

Knowledge files use the exact phrases "Not documented..." / "Unverified from current
Baileys documentation" wherever the official reference lacks detail (e.g. defaults not
stated in guides, `newsletterFetchMessages` return typed `any`). Preserve these
markers when answering.

## Refresh notes and conflict resolution (baileys@7.2.4)

Refreshed against `https://baileys.wiki/llms.txt` and `https://baileys.wiki/_llms/en/api-reference.txt` (525 live Markdown pages: 446 kept, 79 added, 594 removed from the live list and retained as an archive), and the `baileys@7.2.4` TypeScript declarations:

5. `useSqliteAuthState` — `release-notes/v7-2-4.md` and `api-reference/functions/useSqliteAuthState.md` match `lib/Utils/use-sqlite-auth-state.d.ts:76`. No conflict.
6. `autoConnect: false` / `defaultReconnectPolicy` — `concepts/connection.md` and `api-reference/functions/defaultReconnectPolicy.md` match `lib/Types/Socket.d.ts:79-91,247` and `lib/Utils/reconnect.d.ts:10`. The older `knowledge/errors.md` statement "Baileys does NOT auto-reconnect" applies only to the default `autoConnect: true` mode; updated in `knowledge/errors.md` and `knowledge/socket.md`.
7. `migrateAuthState` — `api-reference/functions/migrateAuthState.md` matches `lib/Utils/migrate-auth-state.d.ts:18,60` and `lib/Types/Auth.d.ts:148,221`. The source store must implement `list(type)`; destination `listIds(type)` is optional, but `skipExisting` depends on successful ID enumeration per type (without it, a retry can overwrite existing entries of that type). Pass `from: source.state` and `to: destination.state` (`AuthenticationState` values). Credentials are copied in memory only, so callers must await `destination.saveCreds()` on the destination adapter (`lib/Utils/use-sqlite-auth-state.d.ts:76`). No conflict.
8. Monorepo `Defined in:` paths — live wiki API pages use `packages/baileys/src/...` (pnpm monorepo layout), whereas the 2026-09-13 snapshot used `src/...`. Formatting shift, not a behaviour conflict.
9. `makeWASocket.md` collapsed return type — the live wiki page (https://baileys.wiki/api-reference/functions/makeWASocket.md) now emits `object & object` instead of the expanded inline socket method intersection from the earlier snapshot. Refer to individual guides or `.d.ts` files for socket methods.
10. Package name and monorepo layout (https://baileys.wiki/installation.md, https://baileys.wiki/community/contributing.md) — primary npm package is `baileys` (`@whiskeysockets/baileys` mirrors the same code and version; install only one). Since 7.1.0, `WhiskeySockets/Baileys` is a pnpm monorepo; GitHub URL installs no longer work, and docs live in `docs/` inside `WhiskeySockets/Baileys`.
11. `useMultiFileAuthState` deprecated in favour of `useSqliteAuthState` (https://baileys.wiki/api-reference/functions/useMultiFileAuthState.md, https://baileys.wiki/installation.md) — writes via `*.tmp` + `rename`, throws `AuthFileCorruptError` on torn JSON, and implements `list`/`listIds` for `migrateAuthState`. Updated in `knowledge/authentication.md` and `mistakes/common-mistakes.md`.
12. `SignalKeyStore` / `SignalKeyStoreWithTransaction` (`api/type-aliases/SignalKeyStore.md`, `api/type-aliases/SignalKeyStoreWithTransaction.md`, https://baileys.wiki/authentication/session-management.md) — adds optional `list?`/`listIds?`; `transaction()` is deprecated (removal in v8) in favour of `transactWith`; `SignalDataTypeMap` adds `message-secret` in 7.2.0. Updated in `knowledge/authentication.md`, `patterns/authentication.md`, and `mistakes/common-mistakes.md`.
13. Stream error status codes changed in 7.2.0+ (https://baileys.wiki/authentication/session-management.md#stream-error-status-codes) — stop on `401`, `403`, `411`, and `440`; reconnect immediately only on `515` (`restartRequired`); back off on other retryable closes (`500` `badSession` is now server-side). Stream errors without `code` and without `<conflict>` report `408` (previously `500`); non-`replaced` `<conflict>` and `code="516"` report `401`. Updated in `knowledge/errors.md`, `patterns/authentication.md`, and `mistakes/common-mistakes.md`.
14. `SocketConfig` new options (`api/type-aliases/SocketConfig.md`, https://baileys.wiki/concepts/socket-config.md) — adds `autoConnect?: boolean`, `reconnect?: boolean | ReconnectPolicy`, `noiseCertificateRoot?: NoiseCertificateRoot` (mock/test servers only), and separates `agent` (WebSocket) from `fetchAgent` (media downloads, history sync, app state downloads). Documented in `knowledge/socket.md`.
15. `getMessage` and message-addon decryption (https://baileys.wiki/concepts/socket-config.md#getmessage, https://baileys.wiki/concepts/events.md, https://baileys.wiki/messaging/message-addons.md, https://baileys.wiki/messaging/receipts.md) — `getMessage` serves retry resends and acts as fallback whenever the stored `messageSecret` is missing (not only pre-7.2.0 messages — e.g. missing recent messages or deleted/unreadable records); keys must include `fromMe` (`${remoteJid}:${id}:${fromMe ? 'me' : 'them'}`) and must not drop `fromMe: false`. Since v7.2.0, Baileys decrypts edits, poll votes, and event responses before emitting `messages.update`; reactions arrive on `messages.reaction`; decrypted comments arrive on `messages.upsert`; buffered updates can also be folded into the parent. `messages.update` status codes are `2=server ack, 3=delivered, 4=read, 5=played` (`proto.WebMessageInfo.Status`). Updated in `knowledge/events.md`, `knowledge/messaging.md`, and `mistakes/common-mistakes.md`.
16. `requestPairingCode` rejection (https://baileys.wiki/authentication/pairing-code.md) — waits for server acceptance and rejects on refusal (e.g. `bad-request`, `rate-overlimit`); wrap calls in `try/catch`. Updated in `patterns/authentication.md`.
17. `updateStatusPrivacy` correction (https://baileys.wiki/features/privacy.md) — controls **About text**, not Status/Stories; `'contact_blacklist'` means "Your contacts except people you exclude". Updated in `knowledge/privacy.md`.
18. New features in re-mirrored guides —
   - Groups (https://baileys.wiki/features/groups.md): `groupJoinApprovalMode`/`group.join-request`, `updateMemberLabel`/`group.member-tag.update`, `memberShareGroupHistoryMode`.
   - Broadcasts and stories (https://baileys.wiki/features/broadcasts-stories.md): `statusMentions`, `getStatusMention`, group statuses.
   - Media messages (https://baileys.wiki/messaging/media-messages.md): MP4/MOV auto duration/dimensions, `association`, non-PNG sticker-pack cover needs `sharp` or `jimp`.
   - Sending messages (https://baileys.wiki/messaging/sending-messages.md): image polls, events, scheduled messages.
   - Chat management (https://baileys.wiki/messaging/chat-management.md): `fetchDisappearingDuration`, `addOrEditContact`, `removeContact`.
   - Installation and thumbnails (https://baileys.wiki/installation.md): `jimp` or `sharp` for automatic image/sticker thumbnails, `updateProfilePicture`, and `newsletterUpdatePicture`; `sharp` specifically is required for WebP input because default `jimp` does not decode WebP.
   - Events (https://baileys.wiki/concepts/events.md): `requestId`, `conditionalRevealMessage`, `decryptConditionalRevealMessage`, other events table.
19. Proto-reference pages removed — live `api-reference/` pages replaced `/proto-reference/...` links with inline `` `proto.*` `` names.

## Removed pages archive

594 mirrored pages are no longer listed in `https://baileys.wiki/llms.txt`: 593 `api/proto/**` pages (`proto-reference/*`) and 1 `references/guides/migration_v8.md` page. They are **kept in this mirror as an archive**.

5 of 5 sampled URLs returned **HTTP 404** when fetched directly:

| URL | Result |
| --- | --- |
| `https://baileys.wiki/migration/v8.md` | HTTP 404 |
| `https://baileys.wiki/proto-reference/AIHomeState/AIHomeOption/enumerations/AIHomeActionType.md` | HTTP 404 |
| `https://baileys.wiki/proto-reference/ClientPayload/UserAgent/classes/AppVersion.md` | HTTP 404 |
| `https://baileys.wiki/proto-reference/classes/HistorySync.md` | HTTP 404 |
| `https://baileys.wiki/proto-reference/interfaces/IBotMessageSharingInfo.md` | HTTP 404 |

The remaining 589 removed URLs were not fetched individually.
