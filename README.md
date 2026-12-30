# LocalLens

**LocalLens connects your laptop and your phone over your home Wi-Fi so you can reach each other's files and find them by what's inside, with no cloud in between.**

> **Status:** Milestone 1 is built and runs on desktop: device discovery, authenticated pairing, a pinned trust store, and encrypted peer-to-peer sessions. File browsing, transfer and content search are Milestone 2 and are not in the code yet. The Android target is a Tauri scaffold that builds but does not run yet.

---

## The problem

Your files are split across two devices that are usually a metre apart. Getting at the other one's files means a cloud drive, an account, an upload, a wait, and a copy of your documents sitting on someone else's server. On a home network both devices are already on the same link. What's missing is a way to find the other device, prove it is the one you meant, and open a private channel to it without a server in the middle.

LocalLens is that layer. It is a Rust core with a Tauri desktop app on top, so the same discovery, identity and session code can run on a laptop and on a phone.

## What works today

- **Discovery.** Each device advertises itself over mDNS/DNS-SD (`_localshare._tcp.local.`) and also broadcasts a UDP beacon on port 52481, then sweeps all 254 hosts on each local IPv4 interface, so a peer still shows up when the router blocks multicast. Discovery is a 10-second scan; found devices appear with name, addresses, port, pairing state and fingerprint.
- **Identity.** A 32-byte seed is generated on first launch and never leaves the device in the clear. It yields an Ed25519 keypair and, through HKDF-SHA256, a separate X25519 key for Noise handshakes. The SHA-256 of the Ed25519 public key is the device fingerprint shown in the UI.
- **Pairing.** One device starts pairing mode and shows a QR code (containing a 256-bit secret, addresses and port) plus a 6-digit fallback code. Both are single-use and expire after 120 seconds. The peer either scans the QR or types the code, and the two devices run a `Noise_XXpsk3` handshake with the secret or code mixed in as a pre-shared key.
- **Short authentication string.** After the handshake both screens show the same 6-digit number and 4 emoji, derived from the handshake hash, so a man in the middle cannot produce a matching pair. Five failed attempts lock pairing for 60 seconds.
- **Trusted devices.** Paired peers are pinned in a trust store and listed with their name, fingerprint, paired-at and last-seen time. They can be renamed or revoked. Revoking drops any live session immediately and sends a `RevokeTrust` message so the peer drops this device too.
- **Encrypted sessions.** A paired peer connects over TCP with `Noise_XX`. The responder looks the peer's static key up in the trust store and drops the connection before any application data if it is not there; the initiator checks that the remote static key matches the one it pinned. The session carries encrypted application messages (`Ping`/`Pong`, `Hello`, `Disconnect`, `RevokeTrust`), and the UI can ping a peer and show round-trip latency.
- **Pair requests.** A discovered device can ask to pair; the other side gets an Allow/Deny prompt with 60 seconds to answer, and accepting turns on pairing mode with a fresh secret.
- **Desktop app.** A Tauri 2 window with four views (devices, pairing, trusted devices, settings), 13 IPC commands and two event streams from the Rust core.

**Not built yet:** browsing or transferring files, and searching by content. That is the next milestone, not a claim on this one.

## Architecture

```
core/                    Rust library, no UI, no Tauri
  identity.rs            Ed25519 identity + X25519 key derived via HKDF, fingerprint
  secure_store.rs        Keys at rest (Windows DPAPI), atomic file writes
  trust.rs               Pinned peer store, add / rename / revoke / last-seen
  protocol.rs            8-byte frame header, message types, app message enum
  pairing.rs             Noise_XXpsk3 pairing, PSK derivation, SAS, rate limiting
  session.rs             Noise_XX sessions, trust check before data, ping
  discovery.rs           mDNS/DNS-SD advertisement + UDP beacon and subnet sweep
  service.rs             Orchestrator: TCP listener, connection dispatch, events
  tests/                 Six integration tests, including two peers over live TCP

desktop/                 Tauri 2 + React + TypeScript app
  src-tauri/src/lib.rs   IPC commands, service startup, event forwarding to the UI
  src/                   App shell, discovery, pairing (QR/code/SAS), trusted, settings
  src-tauri/gen/android  Tauri mobile project (app id com.localshare.app)

mobile/                  Earlier React Native scaffold and a Kotlin Keystore /
                         MulticastLock module. Not part of the current build.
docs/protocol.md         Wire format, handshake sequences, threat model
```

The crate and app ids still read `localshare` (`localshare-core`, `localshare-desktop`, `com.localshare.app`) from the project's first name; LocalLens is the product name.

The desktop app is a thin shell: all protocol, crypto and state live in `core/`, and the UI reaches them through `#[tauri::command]` functions. `core/` has no Tauri dependency, which is what makes the same code compile for the mobile target.

## Security model, as implemented

| Concern | What the code does |
| :--- | :--- |
| **Device identity** | Ed25519 signing key from a random 32-byte seed; X25519 static secret derived from the same seed with HKDF-SHA256 and a fixed info string. Fingerprint is `SHA-256(Ed25519 public key)` in hex. |
| **Pairing** | `Noise_XXpsk3_25519_ChaChaPoly_BLAKE2s`. PSK = HKDF-SHA256 of the QR secret (salt `localshare-pairing-qr-v1`) or the 6-digit code (salt `localshare-pairing-code-v1`). Both expire after 120 s and are single-use: the session is marked consumed on success. |
| **Man in the middle** | The pairing secret never crosses the wire. The SAS (6 digits + 4 emoji from bytes of the handshake hash) is shown on both devices for a human comparison. |
| **Brute force** | A wrong PSK fails the handshake and increments a counter; five failures lock pairing for 60 s. Combined with the 120 s expiry that bounds guesses per window. |
| **Trust / pinning** | Each trusted record pins the peer's Ed25519 public key, its Noise static key and its fingerprint. A session whose remote static key is not in the store is dropped before application data, with a security log line. |
| **Revocation** | Removing a device deletes it from the store, aborts its live socket, and notifies the peer over an authenticated session so it removes this device too. |
| **Keys at rest** | Windows: DPAPI (`CryptProtectData`) on `identity.enc` and `trust_store.enc`, written through a temp file and renamed. Other targets: `protect`/`unprotect` are a pass-through today, so those files sit unencrypted inside the app-private directory. Wrapping them with the Android Keystore is a known gap, noted in the code. |
| **Framing** | Every frame is `LSHR` magic, version, message type, u16 payload length, capped at 65,535 bytes. Unknown frame types are dropped without a reply. |
| **What it does not protect** | Discovery beacons advertise the device name, port and fingerprint to the whole local subnet; that is how discovery works. There is no defence against flooding the mDNS or TCP port. The identity is only as safe as the OS account that can read the DPAPI-protected file. |

The full sequence diagrams and threat table are in [`docs/protocol.md`](docs/protocol.md).

## Tech stack

- **Rust**: `tokio` (async runtime, TCP), `snow` (Noise), `ed25519-dalek` / `x25519-dalek`, `sha2`, `hkdf`, `zeroize`, `mdns-sd`, `if-addrs`, `serde`, `thiserror`
- **Tauri 2** desktop shell, with the barcode-scanner plugin wired for the mobile target
- **React 19 + TypeScript + Vite** for the UI, `qrcode.react` for the pairing code, `lucide-react` for icons
- **Windows DPAPI** via `windows-sys` for keys at rest

## Running it

Prerequisites: Rust 1.77+, Node 18+, and the WebView2 runtime on Windows.

```bash
# tests: trust store, pairing handshake, wrong secret, rate limiting,
# expiry, and two peers over a real TCP socket (6 tests)
cargo test --manifest-path core/Cargo.toml

# desktop app in dev mode
cd desktop
npm install
npm run tauri dev

# production bundle
npm run tauri build
```

To try pairing, run the app on two machines on the same Wi-Fi, click **Connect** on one to scan, then start pairing on the other and enter the code (or scan the QR). Windows will ask for firewall permission for private networks on first launch.

The React UI also runs in a plain browser (`npm run dev`), where it falls back to mock data so the screens can be worked on without a second device.

## Status and next

**Milestone 1 (done):** discovery, pairing, trust, encrypted sessions, desktop UI, 6 tests.

**Milestone 2 (next):**

1. File catalog and transfer messages over the existing encrypted session, reusing the frame header's message-type byte so the envelope does not change.
2. Per-folder read permissions stored on the trusted-device record.
3. A local index of the shared folders, with search by what files contain rather than by filename.
4. Android: a store backed by the Keystore instead of the pass-through, a multicast lock for discovery, and a runnable APK.
