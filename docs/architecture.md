# Architecture

How Beacon (the signal4kaios repository) turns a KaiOS phone into a Signal linked device. For building and testing, see [Development](development.md).

- [Overview](#overview)
- [Network](#network)
- [Repository layout](#repository-layout)
- [The app](#the-app)
- [Receiving](#receiving)
- [Sending](#sending)
- [Storage Service writes](#storage-service-writes)
- [Group changes](#group-changes)
- [Linking](#linking)
- [The libsignal wrapper](#the-libsignal-wrapper)
- [Phone number lookup](#phone-number-lookup)
- [Calls](#calls)
- [Engine modules](#engine-modules)
- [Storage](#storage)
- [Security model](#security-model)

## Overview

The app has three layers, and the phone talks only to Signal's servers.

```mermaid
flowchart LR
  subgraph phone [KaiOS phone]
    ui["src/ui: Preact screens, store, ws"]
    engine["src/engine: signalBridge"]
    wasm["libsignal_wasm_bg.wasm"]
    idb[(IndexedDB)]
    ui <--> engine
    engine <--> wasm
    ui <--> idb
    engine <--> idb
  end
  chat["chat.signal.org"]
  storage["storage.signal.org"]
  cdn["cdn*.signal.org"]
  relay["Signal's call relays"]
  ui <-->|"WebSocket over pinned TLS"| chat
  engine -->|"HTTPS over pinned TLS"| chat
  engine -->|"HTTPS over pinned TLS"| storage
  engine -->|"HTTPS over pinned TLS"| cdn
  engine <-->|"TURN over TCP or TLS"| relay
```

| Layer | Where | Role |
| --- | --- | --- |
| **App** | [`src/ui/`](../src/ui) | [Preact](https://preactjs.com) and TypeScript: screens, components, and the data layer (store, WebSocket, IndexedDB). See [The app](#the-app) |
| **Engine** | [`src/engine/`](../src/engine) | TypeScript Signal engine, imported by the app as `signalBridge` and bundled with it into `src/app/build/app.js` |
| **libsignal** | [`src/native/libsignal-wasm/`](../src/native/libsignal-wasm) | A wasm-bindgen wrapper over Signal's official [libsignal](https://github.com/signalapp/libsignal) crates, shipped as `src/app/vendor/libsignal_wasm_bg.wasm` |

Wire formats come from Signal-Desktop's and libsignal's own `.proto` files in [`src/protos/`](../src/protos), compiled to TypeScript with [protobuf-es](https://github.com/bufbuild/protobuf-es).

## Network

Every Signal service (`chat`, `storage`, `cdn`, `cdn2`, `cdn3`) presents a certificate from Signal's own root, `CN=Signal Messenger`, which no browser trusts. Gecko's `WebSocket` and XHR therefore fail on a stock phone with close code 1015. The app does TLS itself instead, the way Signal's own apps do:

```mermaid
flowchart LR
  callers["ui/data/http.ts, ui/data/ws.ts, provisioning.ts"] --> net["signalBridge.net (src/engine/net/transport)"]
  net --> h1["http1.ts / websocket.ts"]
  h1 --> tls["tls-stream.ts"]
  tls --> conn["TlsConn in wasm (rustls, pinned roots)"]
  tls --> tcp["tcp.ts: KaiOS TCPSocket"]
```

| Piece | Role |
| --- | --- |
| [`src/native/libsignal-wasm/src/tls.rs`](../src/native/libsignal-wasm/src/tls.rs) | A sans-I/O [rustls](https://github.com/rustls/rustls) client that trusts only libsignal's pinned roots (`signal.cer`, `signal-ed25519.cer` in `res/`) and refuses any host outside `signal.org` |
| [`transport/tcp.ts`](../src/engine/net/transport/tcp.ts) | The raw socket, from the `tcp-socket` manifest permission (`TCPSocket`, or `navigator.mozTCPSocket` on older builds) |
| [`transport/tls-stream.ts`](../src/engine/net/transport/tls-stream.ts) | Pumps bytes between the socket and `TlsConn`, and resolves once the handshake is done |
| [`transport/http1.ts`](../src/engine/net/transport/http1.ts) | HTTP/1.1 with keep-alive, at most 6 requests per host at once, capped response sizes, and timeouts |
| [`transport/websocket.ts`](../src/engine/net/transport/websocket.ts) | An RFC 6455 client shaped like the browser `WebSocket`, so callers use either one |

Only `*.signal.org` goes through this path, and all of it does, attachment CDNs included, whatever certificates the phone trusts. Other hosts, and environments without `TCPSocket` (desktop browsers, the tests' fallbacks), use mozSystem XHR and the platform `WebSocket`. A redirect off Signal's hosts drops the `Authorization` header and continues over XHR.

### Signal proxy

With a [Signal proxy](https://signal.org/blog/help-iran-reconnect/) set (**Settings → Privacy → Proxy**, stored app-wide in `s4k.config`), each pinned connection has two TLS layers. The outer one is a `TCPSocket` opened with `useSecureTransport: true` to `<proxy>:443`, so Gecko checks the proxy's ordinary public certificate against the phone's CA store. Inside that stream `tls-stream.ts` runs the usual pinned `TlsConn` handshake with the Signal host's name as SNI, and the proxy (for example [Signal-TLS-Proxy](https://github.com/signalapp/Signal-TLS-Proxy)) forwards by reading that name. The proxy learns that a Signal host was reached, never the traffic or the credentials inside it. `createNet` holds the proxy host; [`src/ui/data/proxy.ts`](../src/ui/data/proxy.ts) parses `https://signal.tube/#<host>` and `sgnl://signal.tube/?host=<host>` links as untrusted input, and changing the setting drops kept-alive connections and reconnects the chat socket.

While a proxy is set nothing for Signal's hosts goes out directly: the platform `WebSocket` fallback is refused, and a request to a `signal.org` host that can't use the pinned client fails instead of falling back to XHR. Link previews, and CDN redirects to hosts outside `signal.org`, still connect directly. Link previews skip IP literals and local names (`localhost`, `.local`, `.lan`, `.internal`, `.home.arpa`), though a public name that resolves to a private address still gets through, since the app can't resolve names itself.

The chat WebSocket authenticates with an `Authorization: Basic` header on the upgrade request. Signal's server treats query-string credentials as an anonymous socket that never receives messages, which is why only the pinned client can carry the main connection.

A ServiceWorker can't use any of this, because workers have no `TCPSocket`, and the browser `WebSocket` can't set the header. So a closed app can't receive messages, and Beacon instead works to stay running in the background and to come back when it's closed (next section). See [the user guide](user-guide.md#known-limitations).

### Staying alive in the background

Only the open app can hold Signal's connection, so 3.0.0 keeps the whole app running, with [`sw.js`](../src/app/sw.js) as its supervisor:

```mermaid
flowchart TD
  alarm["Wake alarm, 1 min hidden or 5 min shown, rescheduled on every wake"] --> sw["sw.js systemmessage"]
  sw --> alive{"Window open?"}
  alive -->|yes| relay["postMessage s4k-wake: keepalive, or reconnect if closed"]
  alive -->|no| hidden{"openWindow #bg, disposition background"}
  hidden -->|"opened (KaiOS 3.x)"| boot["Boots hidden, connects, notifies for the queue, re-arms the alarm"]
  hidden -->|"throws (KaiOS 4.0)"| notice["One notification: Beacon was closed, select to open"]
  tick["Hidden page asks for s4k-tick"] --> swt["sw.js setTimeout 25 s"] --> pump["ws.pump(): keepalive, due reconnect"] --> tick
```

- **Killing.** KaiOS kills a backgrounded app at the first memory pressure: `b2gkillerd` keeps only `bg/try_to_keep` apps (the home screen, the preallocated process, and apps playing audio), and its threshold for plain `bg` apps is unlimited. End and holding Back publish `home` with `kill: true` in the system app; closing the flip, or a short Back on the first screen, goes home without killing.
- **End** ([`app/exit-guard.ts`](../src/ui/app/exit-guard.ts), called from the router). The system app skips its kill when the app calls `preventDefault()` on `EndCall`, so End anywhere is held back once, with a toast. A second press within 3 seconds goes through. The first press brings the wake alarm forward to 20 seconds, so a Beacon closed that way is noticed quickly. Back on the first screen goes to the system, which goes home without killing, like closing the flip. Holding Back can't be held back: the system's own keydown handler starts a 2-second timer that kills the app whatever the app does. The call screen handles End itself, so it still declines or hangs up.
- **Suspended timers.** Gecko's `dom.suspend_inactive.enabled` suspends every timer in a page that isn't the active one, unless something holds a page-awake request (only running Web Audio, media sessions, and WebRTC do). Events still arrive. So while Beacon is hidden, [`ws.ts`](../src/ui/data/ws.ts) asks the ServiceWorker for a tick (`s4k-tick`), whose own timers keep running, and the worker answers after 25 seconds. Each tick runs `pump()`, which sends the keepalive or a reconnect that the suspended timers would have, then asks for the next one; each request is a new event, which keeps the worker alive. `keepalive()` skips a keepalive that isn't due, so the interval and the tick can't send two in a row. A socket that closes while hidden asks for a tick due when its reconnect is, so it doesn't wait out the 25 seconds; each request carries an id, and only the newest continues the chain, so two can't run side by side. Ticks don't wake the phone, though: with the screen off it suspends its CPU for up to two minutes at a time, and Signal's server closes a socket that's been quiet for about 90 seconds (code 1001). So while Beacon is hidden the wake alarm comes every minute instead of every five, since an alarm does wake the phone, and each one sends the keepalive if it's due. Incoming data wakes the phone too, so messages on an open socket arrive at once.
- **Wake alarm.** The alarm is armed when Beacon starts and rescheduled on every wake, so it is always pending while Beacon runs. It carries the closed notice's wording, because the worker has no strings of its own. With no window, the worker tries `clients.openWindow('/index.html#bg', { disposition: 'background' })`. KaiOS 4.0's `ClientDisposition` has only `auxiliary`, `top-level`, and `attention`, so the call throws there, and its system app opens hidden windows (`BACKGROUND_WINDOW`) only when `device.mvs` is set in the read-only `devicecapability.json`. KaiOS 3.x lists `background-window` as a core permission, which the manifest asks for; it's unverified on a 3.x phone. When the relaunch fails, the worker shows one tagged notification and lets the alarm chain end until Beacon opens again; selecting it opens Beacon through the usual `notificationclick`.
- **Hidden boot.** `main.tsx` reads `#bg`, drops it from the URL, and tells `ws.ts` that this launch was in the background, so the first offline queue notifies once per chat like any later one, instead of staying quiet as it does when you open Beacon yourself. The screen lock still locks at launch, and the update check waits until Beacon is shown.
- **Incoming calls.** `Clients.focus()` and `openWindow` are allowed only while the worker handles a system message or a notification click; from a page's `postMessage` both fail with `InvalidAccessError`. So a call that starts ringing while Beacon is hidden schedules an alarm due at once (`s4k-focus`), and the worker focuses the existing window, which shows the call screen. `openWindow` on the running app's own URL would reload it and end the call.

Measured on a TCL T440W (KaiOS 4.0, Gecko 123), November 2026:

| Test | Result |
| --- | --- |
| Alarm while Beacon is closed | Wakes the worker, about a second late at most |
| `alarmManager` inside the worker | Works; an alarm the worker sets fires and reaches it |
| `openWindow` with `disposition: 'background'` | `TypeError`: not a `ClientDisposition` value |
| `openWindow` with `disposition: 'attention'` from an alarm | Opens a visible attention window over everything, without a tap |
| `openWindow` to the home screen's URL | `TypeError: Unable to open window`; an app can't send itself home |
| `openWindow`, `focus()` from a page's `postMessage` | `InvalidAccessError` |
| `focus()` from an alarm, Beacon in the background | Brings the same window forward, state kept |
| `preventDefault()` on End | Beacon stays open in the foreground |
| `preventDefault()` on held Back | Killed after 2 seconds anyway |
| Unknown permissions in the manifest (`background-window`) | Install works; the permission isn't granted |
| Socket with Beacon hidden and the screen off, before ticks | Closed after about 80 seconds with no keepalive, and the 1-second reconnect timer never fired |
| The same with ticks, about 20 hours | Beacon still running in the same process. Ticks arrived every 25 seconds while the phone was awake and up to 2 minutes apart while it slept; the server's close (1001) was noticed at the next tick and the socket reconnected at the one after. A message sent meanwhile arrived over the socket and notified with the screen off |
| Wake alarm every minute while hidden, screen off, first 5 minutes | Alarms on time to the second, ticks every 25 seconds, no closes; the 20 hours before, with only ticks, had 44 closes (all 1001), each after 90 to 119 seconds without a tick |
| End twice, then wait | Beacon closed; the notice appeared about 20 seconds later; selecting it opened Beacon, which reconnected |

The phone was on USB power, so the screen-off tests don't show how deep sleep changes this. With the CPU asleep, neither the tick nor the keepalive runs; data arriving on the socket wakes the phone, and the wake alarm is the backstop. The remaining gap on 4.0 is `b2gkillerd`: a hidden Beacon is still killed under memory pressure, and only the reopen notice recovers it.

### WebAssembly on KaiOS 4.0

KaiOS 4.0 serves apps through [`api-daemon`](https://github.com/kaiostech/api-daemon), which sends every app page with a `Content-Security-Policy` header whose `script-src` lacks `'wasm-unsafe-eval'`, and Gecko 123 enforces that for `WebAssembly.compile`. The app can't change the daemon's config, but its own ServiceWorker answers its page loads: `sw.js` fetches the page and returns it with the same header plus `'wasm-unsafe-eval'` in each `script-src`, leaving every other directive and header alone. JavaScript `eval` and inline scripts stay blocked. Other requests are never answered by the worker, and a page that has no `script-src`, already allows WebAssembly, or fails to load passes through untouched. KaiOS 3.x (Gecko 84) doesn't gate WebAssembly on CSP, so the rewrite changes nothing there.

The first launch after an install or update can load before the new worker controls the page. When libsignal then fails with `blocked`, [`src/ui/data/wasm-reload.ts`](../src/ui/data/wasm-reload.ts) waits up to five seconds for the newest `sw.js` to be active and reloads once per session; only a second failure shows **Beacon couldn't start**.

## Repository layout

```text
src/
  app/                    the packaged KaiOS app (zipped as-is)
    index.html            loads build/app.js and build/app.css
    build/                esbuild output (gitignored): app.js, app.css, and backup.js
    assets/icons/         beacon.svg and the launcher PNGs rendered from it
    vendor/               libsignal_wasm_bg.wasm
    sw.js                 ServiceWorker: KaiOS 4.0 WebAssembly policy, background supervisor and ticks, notification taps
  ui/                     the app (Preact + TypeScript)
    main.tsx              startup: theme, engine host, ServiceWorker, first screen
    app/                  router, focus and key handling, the End guard, hooks, theme
    components/           shared building blocks (lists, dialogs, softkeys, QR, emoji)
    components/chat/      chat bubbles, message options, and the chat screen's session, composer, and key hooks
    screens/              one module per screen or group of related screens
    screens/settings/     the Settings sub-screens
    data/                 ws, db, config, http, attachments, platform (B2G APIs), wasm-reload
    data/updates/         finding, downloading, checking, and installing Beacon's own updates
    data/store/           conversations, messages, sends, and the event hub, behind the data/store.ts barrel
    data/normalize/       JSON frames to store events, behind the data/normalize.ts barrel
    theme/                CSS tokens and styles
    strings.ts            every user-facing string, plus the Debug screen's wording
  engine/                 on-device Signal engine (signalBridge, assembled in index.ts)
    bridge/               signalBridge methods by area: account, incoming, outgoing, contacts, groups, sync
    protocol/             libsignal loader, protocol operations, PreKeys, protocol store
    net/                  HTTP shapes, protobuf helpers, provisioning, receive, send client
    net/transport/        pinned TLS over TCPSocket: HTTP/1.1 and WebSocket clients
    services/             Storage Service (storage/), message history from linking (history/), profiles, Groups V2
    calling/              1:1 voice calls: call manager, ICE, TURN, SRTP connections, Opus audio
    crypto/               attachment and profile cipher primitives
    gen/                  generated protobuf codecs (never hand-edited)
  native/libsignal-wasm/  Rust wrapper crate (AGPL-3.0-only)
  protos/                 vendored Signal .proto files
scripts/                  build.mjs, icons.mjs, package.sh, install.sh
test/                     unit, interop, and known-answer tests
docs/                     these guides
```

## The app

The app is a single Preact tree built for Gecko 84, the oldest engine it supports (KaiOS 3.0). [`scripts/build.mjs`](../scripts/build.mjs) bundles `src/ui/main.tsx`, the engine, and the CSS into `src/app/build/`, so `index.html` loads one script and one stylesheet, with no inline code for the privileged CSP to reject. A second bundle, `backup.js`, holds the large Backups codec and the archive frame mapper; it loads with a `<script src>` tag only while message history is imported after linking (see [Message history](#message-history)), so it costs nothing at startup.

| Piece | Role |
| --- | --- |
| [`app/router.tsx`](../src/ui/app/router.tsx) | A screen stack. `router.push` opens a screen, `router.overlay` opens a menu or dialog above it and resolves a promise with the choice, `pop`/`replace`/`reset` move back. Screens below the top stay mounted, so going back keeps their state and scroll position |
| `useKeys`, `useSoftkeys` | Keys go to the top entry, innermost handler first. Each entry declares its softkey labels, and the left one defaults to **Back** on pushed screens. End that no handler takes goes to the [exit guard](#staying-alive-in-the-background) |
| [`components/RowList.tsx`](../src/ui/components/RowList.tsx) | The KaiOS list most screens are built from: rows with optional section headers, toggles, and per-row center labels |
| [`data/store.ts`](../src/ui/data/store.ts) | Conversations and messages in IndexedDB, plus an event hub, implemented in [`data/store/`](../src/ui/data/store). Screens subscribe with `useStoreEvents` and re-render on the events they care about |
| [`strings.ts`](../src/ui/strings.ts) | Every user-facing string. `S` must stay free of protocol jargon (a test enforces this); `DEBUG` holds the Settings > Debug wording |
| [`theme/`](../src/ui/theme) | KaiOS metrics (header, softkey bar, list rows) with Signal's light and dark colors, switched by `data-theme` on `<html>` |

Startup ([`main.tsx`](../src/ui/main.tsx)) loads libsignal and opens the database, then shows the chats if the phone is linked, or the welcome and linking screens if not. If libsignal or the database can't load, it shows a startup error with a restart option instead.

### Updates

KaiOS's own app manager (`AppsManager` in `api-daemon`) can't update Beacon, even for an app holding `webapps-manage`: it installs only packages signed with KaiOS's production certificate (an unsigned ZIP fails with `InvalidSignature`), and it won't install over an app that was installed from a ZIP. The installer that does take an unsigned ZIP is `api-daemon`'s local socket, which `appscmd` uses over USB and web apps can't reach. Instead, [`data/updates/`](../src/ui/data/updates) uses the community install services that OStore's Manual Install relies on, which run natively on the phone.

```mermaid
flowchart TD
  check["Open, foreground, or wake: at most once a day"] --> meta["GET releases/latest/download/update.json"]
  meta --> newer{"Newer than installed?"}
  newer -->|yes| offer["Home banner, Settings row, Options item; notification for a security release"]
  offer --> confirmStep["User confirms"]
  confirmStep --> zip["Download the ZIP, check size and SHA-256, save to phone storage"]
  zip --> service{"Install service?"}
  service -->|"Sideload, Flipfull, or appscmd"| install["Close the socket, install over Beacon, reload"]
  service -->|none| manual["Show OStore's Manual Install steps"]
```

- **Release metadata.** [`scripts/package.sh`](../scripts/package.sh) writes `dist/update.json` (`version`, `tag`, `zip`, `size`, `sha256`, and `security`, which is true when the version's `CHANGELOG.md` section has a `### Security` heading), and [`release.yml`](../.github/workflows/release.yml) attaches it next to the ZIP. GitHub serves the newest stable release's copy at `releases/latest/download/update.json`, which skips pre-releases and doesn't count against the API rate limit.
- **Checking** ([`check.ts`](../src/ui/data/updates/check.ts)). With **Check for updates automatically** on (the default), Beacon checks after the chats load, when it comes back to the foreground, and on the wake alarm, at most once every 24 hours, or an hour after a failed check. `update.json` is untrusted: the version must be `major.minor.patch`, the tag and file name must be exactly `v<version>` and `signal4kaios-<version>.zip`, the size at most 10 MB, and the hash 64 lowercase hex characters, or the whole file is ignored.
- **Downloading** ([`download.ts`](../src/ui/data/updates/download.ts)). The ZIP comes from `releases/download/v<version>/`, is capped at the listed size, and must match the listed SHA-256 before it's saved to `sdcard` storage as `signal4kaios-<version>.zip`. Saving never replaces a file, so a name that's taken gets `-2`, `-3`, and so on. Each saved ZIP's stored name and version go into `updateFiles` in `s4k.config`, and Beacon deletes only those files: the ones for the running version or older at launch, and all of them before saving a newer one. Deleting needs `readwrite` access to `sdcard`, so that's the one storage area that isn't create-only.
- **Installing** ([`install.ts`](../src/ui/data/updates/install.ts)). Beacon asks three services at once and uses the first in this order that answers within five seconds: `api-daemon`'s Sideload service (systems with the Sideload patch, for apps granted the `sideload` permission), Flipfull's self-updater on the TCL Flip 4 (the bridge must identify Beacon alone, then report the expected SHA-256 and `signal4kaios` origin for the staged ZIP), and the appscmd daemon on `127.0.0.1:5431`. Their scripts load only from fixed `http://127.0.0.1/` addresses. Before installing, Beacon closes the WebSocket and flushes pending storage writes; if the install fails, it reconnects. With no service, it keeps the saved ZIP and shows OStore's Manual Install steps.
- **After an update**, the first launch of a newer version says **Beacon updated to …** (`lastRunVersion` in `s4k.config`).

## Receiving

```mermaid
sequenceDiagram
  participant S as chat.signal.org
  participant WS as ws.ts
  participant E as signalBridge
  participant L as libsignal wasm
  participant St as store.ts
  S->>WS: WebSocketMessage PUT /api/v1/message
  WS->>E: processIncomingEnvelope(bytes)
  E->>L: unseal and decrypt (serialized queue)
  L-->>E: Content
  E-->>WS: normalized JSON frame
  WS->>St: ingestRaw(frame) via normalize.ts
  St->>St: persist to IndexedDB
  WS->>S: 200 ACK
```

A frame is acknowledged only after it has been decrypted and its writes have been stored ([`ui/data/ws.ts`](../src/ui/data/ws.ts)), and only on the connection that delivered it. Decryption advances the session, so a copy the server sends again can't be decrypted and is dropped as a duplicate. When the database refuses a write (storage full, say), the decrypted frame is kept in memory, retried every 5 to 60 seconds with a warning on screen, and acknowledged once it saves. Closing the app while one is waiting still loses it. Envelopes are decrypted one at a time ([`net/client.ts`](../src/engine/net/client.ts) `enqueueDecryptEnvelope`). A message that fails to decrypt triggers a `DecryptionErrorMessage` retry receipt to the sender. The offline queue Signal replays on the first connection after launch doesn't notify. On later reconnects, notifications wait until the queue drains (`/api/v1/queue/empty`) and then show once per chat, skipping chats read meanwhile. A keepalive goes out every 25 seconds; if nothing has come from the server by the next one, or the phone reports a network change (`online`), the socket is dropped and reopened.

When the main phone changes the account's number, it sends each linked device a `SyncMessage.PniChangeNumber` with that device's new PNI identity key pair, signed PreKey, last-resort Kyber PreKey, and registration ID, and the envelope carries the new PNI (`updatedPni`). [`services/change-number.ts`](../src/engine/services/change-number.ts) applies it inside the decryption queue, as Signal-Desktop does, because the envelopes after it may be addressed to the new PNI: libsignal parses the records, the old PNI identity is dropped, group credentials and the sender certificate are cleared, and fresh PNI PreKeys are uploaded. The app then shows the new number, but the account's database keeps the name it was created under (`dbNumber` in `s4k.config`), since IndexedDB can't rename a database.

A 1:1 chat is keyed by the person's number when Beacon knows it, else by their ACI. Identified envelopes carry no number, so [`bridge/incoming.ts`](../src/engine/bridge/incoming.ts) fills `sourceNumber` (and a synced send's `destinationNumber`) from the synced contacts, and the store maps every direct event to `canonicalDirectId`. When a contact turns out to have both a number chat and an ACI chat, `mergeConversations` moves the ACI chat's messages (and the bytes Retry needs for failed ones) into the number chat, keeps the newest activity and the furthest read point, and deletes the ACI chat.

A received disappearing message keeps its timer (`expireSecs`) but gets no `expiresAt` until it's read, here (`markRead`) or on another device (a read sync); the chat's `expiryFrom` marks the oldest one waiting. Messages we send, from Beacon or another device, start at their send time, as in Signal.

## Sending

`store.send*` in [`src/ui/data/store/send.ts`](../src/ui/data/store/send.ts) writes an optimistic `pending` message, then calls the engine's `signalBridge.send`. The engine:

1. Resolves the recipient to an ACI (phone numbers via synced contacts, including numbers found by [phone number lookup](#phone-number-lookup)).
2. Builds the `Content` protobuf and pads it.
3. For each of the recipient's devices, establishes a session from a PreKey bundle if needed (PQXDH) and encrypts with the Double Ratchet. When the recipient's profile key is known, it wraps the result in Sealed Sender with an `Unidentified-Access-Key`.
4. Sends `PUT /v1/messages/<aci>`, and on `409`/`410` updates the device list and retries.
5. Sends a sync copy to your other devices.

Group messages use Sender Keys, following Signal-Desktop's `sendToGroup`. [`services/group-send.ts`](../src/engine/services/group-send.ts) keeps the group send endorsements that come with each `GroupResponse` (refetched when they're missing, don't cover every member, or are about to expire) and a distribution ID per group, along with the member devices that already have our `SenderKeyDistributionMessage`. A send gives that message to devices that lack it (1:1, as above), then encrypts the content once with the sender key, wraps it in multi-recipient Sealed Sender, and sends one `PUT /v1/messages/multi_recipient` with a `Group-Send-Token` built from the endorsements. A `409`/`410` fixes the device lists and retries once, members in `uuids404` are dropped, and a member who left gets a new distribution ID so they can't read later messages. Groups without endorsements, groups with fewer than two other members, and any other failure fall back to sending to each member individually; so do group-change notifications.

Voice messages are recorded in [`src/ui/data/voice-recorder.ts`](../src/ui/data/voice-recorder.ts). Gecko's MediaRecorder only makes Ogg Opus, which not every Signal app plays, so the microphone comes through the call worklet (a capture-only `call-io` node) as 16 kHz mono, and each chunk is encoded to MP3 with [`@breezystack/lamejs`](https://github.com/shijinyu/lamejs) as it arrives, as Signal-Desktop sends them; a 15-minute note never sits in memory as raw audio. The waveform is Desktop's `WaveformBuilder` (up to 100 bars of 0 to 255). The send payload's `attachment_meta` carries the flag, waveform, and length to [`services/attachment-meta.ts`](../src/engine/services/attachment-meta.ts), which sets `VOICE_MESSAGE`, `audioWaveform`, and `audioDurationSeconds` on the uploaded pointer; received pointers are read back the same way, with the waveform cut to 100 bars.

Pins (`DataMessage.pinMessage` / `unpinMessage`), disappearing-timer updates in 1:1 chats (carrying Signal's timer version, so an older change never overrides a newer one), and the full blocked list (`SyncMessage.Blocked`) use the same send path. Read receipts go as one receipt and one Read sync per sender for each 100 messages read. Typing indicators and read receipts are not sent to blocked people, and content from blocked people and groups is dropped on receipt but still acknowledged.

## Storage Service writes

Contact nicknames, blocking, archive, mute, pinned chats, chat folders, and the username are account state that Signal keeps in the encrypted [Storage Service](https://github.com/signalapp/Signal-Desktop/blob/main/protos/SignalStorage.proto). Edits go through `mutateStorage` in [`services/storage/mutate.ts`](../src/engine/services/storage/mutate.ts), following Signal-Desktop's `storage.ts`:

```mermaid
sequenceDiagram
  participant B as signalBridge
  participant Q as StorageWriteQueue
  participant SS as storage.signal.org
  participant D as Your other devices
  B->>Q: enqueue(mutations)
  Note over Q: waits 1.5 s and batches
  Q->>SS: GET /v1/storage/manifest
  Q->>SS: PUT /v1/storage/read (only keys not cached)
  Q->>Q: apply mutations, re-encrypt changed records under new random keys
  Q->>SS: PUT /v1/storage (WriteOperation, manifest version + 1)
  SS-->>Q: 409 if another device wrote first: re-read and retry (3 attempts)
  Q->>D: SyncMessage.FetchLatest(STORAGE_MANIFEST)
```

The new manifest keeps every identifier it doesn't touch, including record types this app doesn't read, and unknown protobuf fields survive the re-encode. Each pull marks the records another device wrote since the previous pull as `changed`. Archive, mute, and pinned-chat state is applied only from those records, and the store's `applyChatState` applies it without writing it back, so local and remote changes don't overwrite each other in a loop.

Nicknames follow the same rule. Each name source has its own field on a `syncedContacts` entry, so one never overwrites another: `nickname` (from Storage Service or a rename here), `systemName` (the address-book name, from Storage Service or the phone's contacts sync), and `profile_name` (from the profile). `contactName` in [`store/contacts.ts`](../src/ui/data/store/contacts.ts) picks one in Signal-Desktop's order: nickname, address book, profile, username, then number. The first time the socket opens after launch, Beacon replays saved writes and then pulls, so a nickname set while offline goes up before the pull reads anything.

Edits come from bridge calls such as `setReadReceipts` or `syncChatState`. Each one that only sets values is saved in the account's kv (`pendingStorageWrites`) as its method name and JSON arguments until its write succeeds (`savedStorageWrite` in [`bridge/context.ts`](../src/engine/bridge/context.ts)), since the queued mutations themselves are closures that can't outlive the app. The app calls `flushStorageWrites` when it's hidden, so pressing Back doesn't wait out the 1.5 s, and `replayStorageWrites` each time the socket opens, which rebuilds the saved calls oldest first and writes them. Setting the same values again is harmless, so a call that was written just before Beacon closed costs only a no-op write.

The username itself is claimed on the chat server first: [`services/usernames.ts`](../src/engine/services/usernames.ts) reserves one of libsignal's candidates (`PUT /v1/accounts/username_hash/reserve`) and confirms it with a zero-knowledge proof and an encrypted username link (`PUT /v1/accounts/username_hash/confirm`). Only then are the username and link written to the account record. The QR code is `https://signal.me/#eu/` followed by the link's entropy and server ID.

## Group changes

Group edits are Groups V2 changes, built and signed as in Signal-Desktop's `groups.ts`. [`services/group-changes.ts`](../src/engine/services/group-changes.ts) fetches the group, builds `GroupChange.Actions` from a snapshot of the decrypted state (title, description, timer, access control, invite link, members, roles, invites, leave), and sends `PATCH /v2/groups/` at revision + 1 with a zkgroup auth credential presentation. A `409` rebuilds the change once against the new state; a `403` becomes "you don't have permission".

The server returns the signed `GroupChange`, which the bridge sends as `DataMessage.groupV2 { masterKey, revision, groupChange }` to everyone in the group before and after the change, plus a sync copy to your other devices. Adding someone joins them directly when their profile key credential can be fetched (`GET /v1/profile/{aci}/{version}/{request}?credentialType=expiringProfileKey`), and invites them otherwise.

Group photos follow Signal-Desktop's `decryptGroupAvatar`: the decoded state keeps `Group.avatarUrl` (a `groups/…` key on CDN 0), and [`services/group-avatar.ts`](../src/engine/services/group-avatar.ts) downloads that blob and decrypts it as a `GroupAttributeBlob` with the group's secret params. The bridge caches the photo per avatar key under `avatar:group:<id>`, so a changed photo is fetched again; groups saved before 2.9.1 get one state refresh to learn their key.

## Linking

```mermaid
sequenceDiagram
  participant P as KaiOS phone
  participant S as chat.signal.org
  participant M as Your main phone
  P->>S: open /v1/websocket/provisioning/
  S-->>P: provisioning address
  P->>P: show sgnl://linkdevice QR (address + ephemeral key)
  M->>P: scan QR
  M->>S: encrypted ProvisionMessage
  S-->>P: ProvisionEnvelope
  P->>P: decrypt (libsignal provisioning cipher)
  P->>S: PUT /v1/devices/link (signed and Kyber PreKeys)
  P->>S: PUT /v2/keys (one-time PreKeys)
  P->>S: request contacts, blocked, configuration, keys sync
```

This follows Signal-Desktop's linking flow ([`AccountManager`](https://github.com/signalapp/Signal-Desktop/tree/main/ts/textsecure)). Afterwards the engine pulls contacts and groups from the [Storage Service](https://github.com/signalapp/Signal-Desktop/blob/main/protos/SignalStorage.proto) and group state from `storage.signal.org/v2/groups/`.

### Message history

Beacon ports Signal-Desktop's link-and-sync. The QR code carries `capabilities=backup5`, so the main phone offers **Transfer message history**; its `ProvisionMessage` then includes a 32-byte `ephemeralBackupKey`, which the app keeps in config only until the import ends and never logs.

```mermaid
flowchart LR
  poll["GET /v1/devices/transfer_archive (5 min per request, 1 hour in all)"] -->|"cdn, key"| dl["Range GETs from cdnN/attachments/key, 1 MiB chunks into IndexedDB"]
  poll -->|CONTINUE_WITHOUT_UPLOAD| none[Start empty]
  poll -->|RELINK_REQUESTED| relink[Back to the QR code]
  dl --> mac["Pass 1: HMAC only"]
  mac --> dec["Pass 2: AES-CBC, gunzip, delimited Frames"]
  dec --> map["backup.js maps frames to Beacon records"]
  map --> db["Bulk writes, pruned to 500 per chat"]
  db --> start[Reload and connect]
```

- **Keys and reading.** `backup.rs` derives the `MessageBackupKey` with libsignal's `libsignal-account-keys` (`BackupKey::derive_backup_id`, then `MessageBackupKey::derive` with the legacy domain separator, as Desktop does for link-and-sync). Its streaming `BackupReader` takes the archive chunk by chunk: HMAC-SHA256 over everything but the last 32 bytes, AES-256-CBC, gzip (`flate2` on `miniz_oxide`), and varint-delimited frames. Gecko 84 has neither streaming WebCrypto nor `DecompressionStream`, so this all runs in wasm. The first pass only checks the MAC, so nothing is imported from a tampered or truncated file.
- **Mapping.** [`services/history/frames.ts`](../src/engine/services/history/frames.ts) follows Desktop's `backups/import`. Recipients become contacts (profile keys go to the profile cache) and groups (master keys go to the synced groups); chats carry archive, pin, mute, marked unread, the timer, and a bubble color preset, and the account frame carries the default one (automatic and custom colors are dropped); chat items become messages with text, styles, mentions, quotes, link previews, reactions, edits, send status, pins, polls, and deletions, or notices for timer changes, safety numbers, calls, payments, and group changes. Expired disappearing messages, stories, call links, and records Storage Service supplies (notification profiles, chat folders, sticker packs) are skipped. Every frame is untrusted: lengths are capped, unknown cases dropped, and a frame that fails to decode costs only that frame.
- **Attachments.** A pointer with a transit CDN copy becomes an attachment descriptor that downloads like a received one, checked against `encryptedDigest`, or for archive pointers against the plaintext SHA-256 in `plaintextHash`. One without a transit copy gets an empty ID, so opening it asks the phone to upload it again.
- **The app's side.** [`data/store/history.ts`](../src/ui/data/store/history.ts) runs the steps and records each one in config, so a reload resumes the download from the next chunk and restarts the import, whose writes are idempotent. Messages go through the same normalizer as received ones but straight to IndexedDB, with no notifications or receipts. The History screen shows at startup while a sync is pending and the message WebSocket stays closed, so new messages wait on the server, as on Desktop, and nothing arrives mid-import.

## The libsignal wrapper

The wrapper is record-in, record-out: libsignal never touches IndexedDB directly.

```mermaid
flowchart LR
  A["protocol.ts takes the lock"] --> B["load records from IndexedDB"]
  B --> C["hydrate a ProtocolStore in wasm"]
  C --> D["one libsignal call"]
  D --> E["take changed records"]
  E --> F["write back to IndexedDB"]
  F --> G["release the lock"]
```

Every libsignal call that touches protocol state goes through [`src/engine/protocol/protocol.ts`](../src/engine/protocol/protocol.ts), which serializes these cycles. So does every read and write of identity records (`identityRecord`, `saveIdentityKey`, `setIdentityTrust`, and the rest); `test/engine-sources.test.ts` fails if any other engine or app file calls the store's identity methods. Failures come back as JS errors whose `name` is a stable code such as `UntrustedIdentity` or `DuplicatedMessage`.

| Rust module | Provides |
| --- | --- |
| `store.rs` | In-memory libsignal stores, filled with `put*` and drained with `take*` |
| `keys.rs` | Identity keys, XEdDSA, registration IDs, and PreKey, signed PreKey, and Kyber PreKey records |
| `session.rs` | PreKey bundles, encrypt and decrypt (PQXDH, SPQR), `DecryptionErrorMessage`, `PlaintextContent` |
| `sealed.rs` | Sealed Sender with SenderCertificate validation against Signal's trust roots, and multi-recipient Sealed Sender for group sends |
| `group.rs` | Sender Key distribution and group encrypt and decrypt |
| `fingerprint.rs` | Safety numbers and scannable fingerprints |
| `provisioning.rs` | The linking cipher |
| `account.rs` | Account Entropy Pool to master key, and username hashes |
| `backup.rs` | Message backup keys and the streaming link-and-sync archive reader (see [Message history](#message-history)) |
| `username.rs` | Username candidates, zero-knowledge proofs, and encrypted username links |
| `zk.rs` | Profile key version, commitment, and access key; Groups V2 params, blob and member decryption, profile key encryption, auth and expiring profile key credential presentations; group send endorsements and tokens |
| `tls.rs` | TLS client for Signal's hosts with libsignal's pinned roots (see [Network](#network)) |
| `cdsi.rs` | `Cds2Client`: the contact discovery enclave's attestation and Noise channel, from libsignal's `attest` crate (see [Phone number lookup](#phone-number-lookup)) |
| `calling.rs` | A call's X25519 key pair, its SRTP keys and AEAD_AES_256_GCM contexts, and [libopus](https://opus-codec.org) (see [Calls](#calls)) |

## Phone number lookup

Starting a chat with a number that isn't a synced contact asks Signal's contact discovery service (CDSI), an SGX enclave at `wss://cdsi.signal.org/v1/<mrenclave>/discovery`. [`services/cdsi.ts`](../src/engine/services/cdsi.ts) follows libsignal-net's `cdsi.rs`:

1. `GET /v2/directory/auth` returns credentials for the enclave, sent as a Basic `Authorization` header on the WebSocket upgrade. Browser WebSockets can't set headers, so the lookup needs the pinned TLS client.
2. The enclave's first message is its attestation. `Cds2Client` (libsignal's `attest`, with BoringSSL compiled for WebAssembly; see [Contact discovery build](development.md#contact-discovery-build)) checks the SGX quote, Intel's endorsements, and the production `mrenclave` before it starts the Noise handshake. If attestation fails the socket closes and no number has been sent.
3. Over the Noise channel the client sends a `ClientRequest` with the numbers as 8-byte big-endian values, gets back a token, and acknowledges it. The enclave answers with 40-byte e164/PNI/ACI records and closes the socket normally.
4. Close code 4008 means rate limited; its JSON reason carries `retry_after` in seconds, which the app shows as minutes.

Each lookup is a fresh request without a saved token, so it counts against the account's discovery quota like a first lookup on another device. A number with no account, or whose owner turned off **Who can find me by number**, comes back without an ACI and is shown as not found. A found account is saved to `syncedContacts` with its number, ACI, and PNI, so sends and later lookups resolve it like a synced contact.

## Calls

Beacon takes part in 1:1 voice calls as one more of the account's devices, following [RingRTC](https://github.com/signalapp/ringrtc). It can't use WebRTC for them: Signal's calls turn DTLS off and key SRTP from the call's own signaling, which Gecko's `RTCPeerConnection` won't do, and KaiOS apps can't open UDP sockets (`UDPSocket` is chrome-only in gecko-b2g). So the engine carries the call itself, and the media reaches the other phone through one of Signal's TURN relays over TCP:

```mermaid
flowchart LR
  mic["Microphone"] --> worklet["call-worklet.js on the audio thread"]
  worklet --> opus["Opus encode in wasm"]
  opus --> srtp["SRTP in wasm"]
  srtp --> ice["ICE agent"]
  ice --> turn["TURN client over TCP or TLS"]
  turn --> relay["Signal's relay"]
  relay <-->|UDP| peer["The other person's phone"]
```

| Piece | Role |
| --- | --- |
| [`calling/manager.ts`](../src/engine/calling/manager.ts) | RingRTC's call manager and state machine (`call_manager.rs`, `call_fsm.rs`): offers, answers, ICE updates, busy, hangups, and glare, where the higher call ID wins. Offers older than 60 seconds become missed calls, measured as Signal-Desktop does from the server's `X-Signal-Timestamp` delivery header rather than the phone's clock, and an unanswered call rings for 60 seconds. A `rings` hook from the app turns a call from a message request into a missed call before any relay is opened or Answer sent. Signaling travels as `CallMessage` over the usual encrypted send path. An outgoing call opens a leg to each of the callee's devices that answers, and the first to accept wins |
| [`calling/relays.ts`](../src/engine/calling/relays.ts), [`calling/turn.ts`](../src/engine/calling/turn.ts) | `GET /v2/calling/relays` returns short-lived relay credentials, as Signal-Desktop's `getIceServers` gets them. The TURN client (RFC 8656) allocates over TCP to the relay's IP address, or over TLS to its hostname when that fails, and binds a channel for each peer address |
| [`calling/ice.ts`](../src/engine/calling/ice.ts) | A relay-only ICE agent (RFC 8445): our one candidate is the relayed address, and connectivity checks with the peer's candidates run through the relay. `RelayMux` shares one allocation among the legs of an outgoing call |
| [`calling/connection.ts`](../src/engine/calling/connection.ts), [`calling/rtp.ts`](../src/engine/calling/rtp.ts) | One leg: Opus over SRTP, and RingRTC's RTP data messages, which carry accepted, hangup, and mute status. The jitter buffer rebuilds a lost packet from the next one's forward error correction, or conceals it, and fills Opus DTX gaps with comfort noise |
| [`calling/media.ts`](../src/engine/calling/media.ts) | 60 ms Opus frames at 16 kHz and 32 kbps, as RingRTC sends them. The encoder starts at complexity 3 and steps down to 1, then 0, when encoding takes more than half of each frame's time |
| [`bridge/calls.ts`](../src/engine/bridge/calls.ts) | Wires the manager to the account, the relays, and `calling.rs`, and exposes the call to the app as `signalBridge` methods |

**Keys.** Each side puts a fresh X25519 public key in its `ConnectionParametersV4`, inside the encrypted offer or answer. `calling.rs` derives both directions' SRTP master keys with HKDF-SHA256 over the shared secret, with the caller's and callee's identity keys in the info string, exactly as RingRTC does. The private key and SRTP keys never leave wasm.

**The app's side.** [`data/calls.ts`](../src/ui/data/calls.ts) follows the engine's call state. It opens the call screen ([`screens/Call.tsx`](../src/ui/screens/Call.tsx)) over whatever is showing, rings with a tone that WebAudio synthesizes on the ringer channel plus vibration, and holds a CPU wake lock for the call and a screen wake lock while it rings. As in Signal-Desktop, it doesn't ring for a message request or for someone it doesn't know. Answering opens the microphone first and accepts only once it's running, so the first words aren't lost; if the microphone can't open, the call is declined. [`data/call-audio.ts`](../src/ui/data/call-audio.ts) runs the microphone and the speaker through an `AudioWorklet` ([`call-worklet.ts`](../src/ui/data/call-worklet.ts), built to `build/call-worklet.js`), which resamples to and from 16 kHz. The app keeps a short playback queue in the worklet that grows after a stall and shrinks once audio is steady again.

**Earpiece and speaker.** Gecko plays an `AudioContext` created with `audioChannel: 'telephony'` through the earpiece, but only for core apps, so the manifest sets `b2g_features.core: true` and asks for `audio-channel-telephony` and `audio-channel-ringer`. A telephony context is a separate audio graph that can't take the microphone. In earpiece mode the microphone therefore feeds a normal context and playback goes to a telephony one, while the speaker uses one content-channel context for both. The volume keys follow the channel that's playing. `getUserMedia` asks for echo cancellation and noise suppression, which on the phone selects its voice-call input and the DSP's own echo and noise canceller. Gecko's automatic gain control stays off; see [Development](development.md#calls) for why.

**Call log.** Each call leaves one line in its chat, keyed by the call ID and updated as its outcome becomes known ([`data/store/call-log.ts`](../src/ui/data/store/call-log.ts)). As Signal-Desktop does, Beacon sends `SyncMessage.CallEvent` when it answers, declines, or places a call. A `CallEvent` from another device stops ringing here and updates the line, and `DELETE` removes it. A `CallLogEvent` marks missed calls read, or clears call lines up to its timestamp. Video calls and group calls still show lines that point to the phone.

## Engine modules

| File | Responsibility |
| --- | --- |
| [`index.ts`](../src/engine/index.ts) | `signalBridge`, assembled from [`bridge/`](../src/engine/bridge): recipients, sync messages, sends, blocking, group changes, pins, usernames, chat-list state, Storage Service refresh |
| [`protocol/libsignal.ts`](../src/engine/protocol/libsignal.ts) | Loads the wasm module (`ready()`) |
| [`protocol/protocol.ts`](../src/engine/protocol/protocol.ts) | Hydrate, call, and flush around each libsignal operation; trust policy; Sealed Sender trust roots |
| [`protocol/prekeys.ts`](../src/engine/protocol/prekeys.ts) | Signed, last-resort Kyber, and one-time PreKeys, and the rotation record |
| [`protocol/store.ts`](../src/engine/protocol/store.ts) | `SignalProtocolStore` over IndexedDB (and in memory for tests) |
| [`net/http.ts`](../src/engine/net/http.ts) | Signal hosts, the HTTP function shapes passed in from [`src/ui/data/http.ts`](../src/ui/data/http.ts), and `asObject` for untrusted JSON |
| [`net/proto.ts`](../src/engine/net/proto.ts) | WebSocket framing, service IDs, and delimited streams over the generated codecs |
| [`net/provisioning.ts`](../src/engine/net/provisioning.ts) | Linking, device name cipher, and the initial PreKey upload |
| [`net/receive.ts`](../src/engine/net/receive.ts) | Envelope decryption and `Content` → JSON frames; contact sync blobs |
| [`net/incoming-json.ts`](../src/engine/net/incoming-json.ts) | Decoded `Content` → the JSON frames the app normalizes; attachment descriptors |
| [`net/client.ts`](../src/engine/net/client.ts) | `SignalClient`: device fanout, Sealed Sender, retry receipts, attachment upload and download |
| [`net/transport/`](../src/engine/net/transport) | `signalBridge.net`: pinned TLS, HTTP/1.1, and WebSocket for Signal's hosts |
| [`services/storage/`](../src/engine/services/storage) | Storage Service key derivation (`crypto.ts`), pull (`pull.ts`), and writes (`mutate.ts`: `mutateStorage`, `StorageWriteQueue`), following Signal-Desktop; chat folders (`chat-folders.ts`, read and written) and installed sticker packs (`sticker-packs.ts`, read only) |
| [`services/history/`](../src/engine/services/history) | Link-and-sync: the transfer archive poll, ranged download, two-pass import, and the frame mapper bundled into `backup.js` |
| [`services/profiles.ts`](../src/engine/services/profiles.ts) | Versioned profile fetch and decrypt, profile upload, username lookup, expiring profile key credentials; the cipher and avatars are in `profile-crypto.ts` and `profile-avatar.ts` |
| [`services/groups-v2.ts`](../src/engine/services/groups-v2.ts) | zkgroup group IDs, `GroupContextV2`, group state fetch and decode, invite links |
| [`services/group-changes.ts`](../src/engine/services/group-changes.ts) | Groups V2 change builders and `applyGroupChange` |
| [`services/group-avatar.ts`](../src/engine/services/group-avatar.ts) | Group photo download and decrypt |
| [`services/group-send.ts`](../src/engine/services/group-send.ts) | Group send endorsements and tokens, per-group sender key distribution IDs, and which member devices have our sender key |
| [`services/usernames.ts`](../src/engine/services/usernames.ts) | Username reserve, confirm, delete, and link URLs |
| [`services/cdsi.ts`](../src/engine/services/cdsi.ts) | Phone number lookup through contact discovery (see [Phone number lookup](#phone-number-lookup)) |
| [`calling/`](../src/engine/calling) | 1:1 voice calls (see [Calls](#calls)) |
| [`crypto/`](../src/engine/crypto) | WebCrypto AES and [`@noble/hashes`](https://github.com/paulmillr/noble-hashes) HMAC/HKDF for attachments, profiles, and storage |

## Storage

Each account has its own IndexedDB database ([`src/ui/data/db.ts`](../src/ui/data/db.ts), schema version 5), named `signal4kaios:<number>`:

| Store | Holds |
| --- | --- |
| `messages`, `conversations`, `contacts` | Chat history and the conversation list; messages are indexed by chat and time (`conv`) and by time alone (`ts`), which search walks newest first |
| `kv` | Synced contacts and groups, credentials caches, settings, and the downloaded history archive's chunks until the import ends |
| `attachments` | Cached decrypted media (LRU, up to 150 files and 50 MB; unsent files Retry needs go last, and avatars and view-once markers stay) |
| `signal_keystore`, `signal_identities`, `signal_sessions`, `signal_prekeys`, `signal_sender_keys` | Serialized libsignal records and remote identity keys |

Upgrading from a database older than version 4 discards the protocol state and asks you to link again. The database is named after the account's number, which isn't known until the `ProvisionMessage` arrives, so linking switches to the new account's database (`db.useAccount`) before it saves any keys. Each account's database name is also remembered by ACI (`accountDatabases` in `s4k.config`), so relinking after a number change opens the same history.

## Security model

- **Keys stay on the phone.** Identity keys and sessions live only in IndexedDB. The device password is kept in two places on the phone: the app's settings in `localStorage` (`s4k.config`), and the engine's account record in IndexedDB. 2.0.x also cached the login for the ServiceWorker; 2.1.0 deletes that copy on upgrade.
- **Untrusted input.** WebSocket frames, protobufs, and HTTP responses are all parsed defensively; a bad frame is logged and dropped.
- **Sync messages** are accepted only from our own ACI. Recipients must be ACIs.
- **Identity changes.** A contact's first identity key is trusted on first use. If it later changes, the contact drops to untrusted, and if you had verified them, sending stops until you review the new safety number. Every change adds a safety number notice to the contact's chat, whether Beacon learned the key from a message, a PreKey bundle when sending, a profile, or a sync message; a decrypt reports it through `identityChanged`, and the other paths through `onIdentityKeyChanged`, which [`bridge/incoming.ts`](../src/engine/bridge/incoming.ts) turns into a notice frame.
- **PreKey upkeep.** `maintainPreKeys` ([`bridge/account.ts`](../src/engine/bridge/account.ts)), after Signal-Desktop's `maybeUpdateKeys`, runs for the ACI and PNI when the socket opens or the wake alarm fires, at most every 12 hours. It reads the server's counts (`GET /v2/keys`) and uploads 100 one-time EC or Kyber PreKeys when either drops below 10, and replaces the signed and last-resort Kyber PreKeys every two days. Uploaded pairs are recorded in `preKeyRotation:{aci|pni}`; after each rotation the newest three are kept and older ones are deleted once they're 30 days old.
- **Group membership.** A group data message (including reactions and edits) from someone our copy of the group doesn't list as a member is acknowledged and dropped, unless it names a newer revision than ours or carries a `groupChange`. Groups we haven't fetched yet, and unvetted placeholders, aren't checked.
- **Photo metadata.** The composer re-encodes JPEG, PNG, and WebP photos as JPEG at Signal's Standard quality (longest edge 1600 pixels, quality 0.8; [`ui/data/image-scale.ts`](../src/ui/data/image-scale.ts) `preparePhoto`), which drops EXIF. A JPEG is first turned upright from its Exif orientation, unless the browser already does that when it draws (checked once with blueimp-load-image's test image, as Signal-Desktop's `scaleImageToLevel` uses that library); the same applies to the profile photo and link preview images. When the canvas can't decode a JPEG, its APP1 and APP13 segments are removed from the original bytes instead. GIFs go unchanged.
- **Sealed Sender** certificates are checked against Signal's production trust roots.
- **TLS.** Connections to Signal's hosts trust only the two roots libsignal pins, not the phone's certificate store, so a CA added to the phone can't intercept them.
- **CSP.** The privileged-app CSP forbids `eval`, `new Function`, and inline scripts, and `scripts/package.sh` fails the build if any shipped script contains them, or if `index.html` has an inline `<script>` or `<style>`, a `style` or `on*` attribute, or a `javascript:` URL (`scripts/check-html-csp.sh`). On KaiOS 4.0 the ServiceWorker adds only `'wasm-unsafe-eval'` to `api-daemon`'s policy ([WebAssembly on KaiOS 4.0](#webassembly-on-kaios-40)).
- **Screen lock** ([`src/ui/data/screen-lock.ts`](../src/ui/data/screen-lock.ts)) keeps only a salted PBKDF2-SHA-256 hash of the PIN in `s4k.config`, and the wrong-PIN count, so a restart doesn't reset the wait. The wait counts from when it started and restarts if the phone's clock moves back, capped at 15 minutes, so changing the clock can't skip it; it only passes while Beacon is open. It covers the UI and nothing else: the databases aren't encrypted with the PIN. It steps aside while a call's screen is showing, which takes every key and can't navigate anywhere else, and covers the app again when that screen closes. The PIN is read from the keypad's digit keys with no text field focused, so the keyboard never sees it.
- **Profile key.** Only the primary phone rotates the profile key; Signal-Desktop as a linked device doesn't either. A Storage Service pull whose `AccountRecord.profileKey` differs from ours replaces the account's key and drops our cached credential for the old one.
- **Updates.** Beacon installs only a ZIP whose size and SHA-256 match the latest release's `update.json`, both fetched over HTTPS from GitHub, and only through the phone's own install service; it never asks for `webapps-manage`. The checksum catches a damaged download, not a compromised GitHub account or release workflow, which could change both files ([Updates](#updates)).
- **Logs.** The debug log never records keys, passwords, or provisioning codes, and a shared log has phone numbers, account IDs, usernames, and long tokens shortened. Everyday screens show plain-language errors (`friendlyError` in [`src/ui/errors.ts`](../src/ui/errors.ts)); the technical detail goes only to the log, which Settings > Debug shows.
