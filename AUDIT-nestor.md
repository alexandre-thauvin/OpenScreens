# OpenScreens: security pass by Nestor (Claude Opus), 2026-12-17

Upstream `burakgon/OpenScreens` v1.6.6 (`846874a`), GPLv3. Scope: the iOS app connecting to
macOS Screen Sharing over Tailscale. This was a targeted pass (network egress, secrets,
crypto/trust, dependencies, build phases, entitlements), not a line-by-line read of all ~75k lines.

## Network egress (non-test code)
| Where | What | iOS? |
|---|---|---|
| `Vendor/rootshell-vnc/Sources/RFBTransport/Connection/*` | RFB TCP/UDP to the host you pick | yes, needed |
| `Packages/OpenScreensKit/Sources/OpenScreensCore/SSH/SSHClient.swift` | optional SSH tunnel (swift-nio-ssh) | yes, opt-in |
| `.../Network/WakeOnLAN.swift` | magic packet to the LAN | opt-in |
| `.../Tailscale/TailscaleAPISource.swift` | `api.tailscale.com` device list, only if you paste an API token / OAuth client | opt-in, not needed |
| `.../OpenScreensUI/Updates/SparkleUpdater+macOS.swift` | GitHub releases updater | **macOS only** (`Package.swift:60`, `.when(platforms: [.macOS])`) |
| iCloud key-value store (`Sync/KeyValueCloudStore.swift`) | the computer list (no passwords, `CloudSyncEngine.swift:13`) | yes, via the `ubiquity-kvstore` entitlement |

No analytics, telemetry or crash-reporting SDK (grep: none). Hardcoded hosts are sample/debug
data only (`DebugSampleData.swift`, `AppModel.swift:270`).

## Secrets
- Passwords and Tailscale tokens: Keychain (`Store/SecretStorage.swift`), data-protection keychain,
  default accessibility `afterFirstUnlock`, **`synchronizes: true` by default (`:103`) → iCloud Keychain**.
  iCloud Keychain is end-to-end encrypted, but the password leaves the phone.
- SSH private keys: Keychain, `whenUnlocked` (`SSH/SSHKeyStore.swift:56`).
- Last-connection credential in the vendored engine: `WhenUnlockedThisDeviceOnly` (good).
- No secret logged: the only hits are "computed shared secret" messages without the value
  (`MacAuthenticator.swift:432`, `DHAuthenticator.swift:72`).

## Crypto and trust
- Mac auth: Apple SRP (type 36, `AppleSRPAuthenticator.swift`) and the older ARD Diffie-Hellman
  (type 30/33). High Performance media is SRTP-encrypted (`AppleSRTPContext.swift`).
- Server identity: trust-on-first-use with a stored key/cert, mismatch rejected
  (`OpenScreensUI/Session/RemoteSession.swift:889-959`). Once known, a computer that suddenly
  offers a sign-in without its identity is refused (`requiresServerIdentity`, same file).
- SSH: host key checked against the known-hosts store, prompts on unknown, rejects on mismatch
  (`SSHClient.swift:37-94`, `RemoteSession.swift:826`).
- RDP (Windows only, unused here): TLS with `.noHostnameVerification` (`Packages/RDP/.../ByteStream.swift:75`),
  then server-identity TOFU. Not relevant to Mac use.

## Supply chain
- SPM deps are all Apple (swift-nio, -ssl, -ssh, -crypto, -asn1, -atomics, -collections, -system),
  pinned by revision in `Package.resolved`, plus `attaswift/BigInt`, and Sparkle (macOS only).
- `Vendor/rootshell-vnc`: MIT, upstream `kitknox/rootshell-vnc` v0.1.15 `8834c77`; local changes are
  separate commits (`git log -- Vendor/rootshell-vnc`).
- No prebuilt binaries (.a/.xcframework/.dylib/.framework): none found.
- No Xcode shell-script build phases (`PBXShellScriptBuildPhase`: 0); `scripts/` are release helpers, not run by the build.

## iOS entitlements / Info.plist
`ubiquity-kvstore-identifier` (iCloud KV sync), Local Network usage + Bonjour, background modes.

## Verdict
OK to build. Changes recommended for "everything stays on the phone":
1. `SecretStorage.swift:103`: default `synchronizes: false`, and accessibility `WhenUnlockedThisDeviceOnly`.
2. Drop the `ubiquity-kvstore` entitlement (`Apps/iOS/OpenScreens.entitlements`) to turn off iCloud sync of the computer list.
3. Leave the Tailscale API feature unconfigured (just type the tailnet IP or MagicDNS name).

Not checked: the RFB/SRP implementation line by line, the UI layer, the Linux app.
