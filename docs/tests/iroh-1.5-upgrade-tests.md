# Iroh 1.5.0 upgrade (version 0.5.5): test steps and results

| | |
|---|---|
| **Work** | `iroh` and `iroh-relay` from 1.4.1 to 1.5.0 for the apps and our relay; app version 0.5.5 (Android versionCode 5005). No code changes. |
| **Machines** | The Mac (automated checks, a mixed-version check); later the server's relay, the Mac app and the Motorola Edge 60 Pro |
| **Decisions** | ADR-013, section "Iroh 1.5.0" |
| **Date written** | 28 November 2026 |
| **Status** | Upgraded in the repo and checked on the Mac. Not yet deployed to the server or installed on any device. |

---

## What changed

| Area | Change |
|---|---|
| Apps | `mirrorleaf-net` runs on Iroh 1.5.0: fixes to the device side of relay connections; newer network monitoring (`netwatch` 0.20, `netdev` 0.47). |
| Relay | `mirrorleaf-relay` runs on `iroh-relay` 1.5.0: the whole handshake has a 30 s timeout; an empty or unencodable packet no longer disconnects the recipient; frame lengths are checked in full. |
| Ledger | Nothing: it links no Iroh. It is rebuilt with the relay. |
| Sync protocol, database | Unchanged (`mirrorleaf/sync/3`, schema 5): 0.5.5 syncs with 0.5.1. |

---

## Automated checks (Claude, 28 November 2026)

| Check | Result |
|---|---|
| Every new `Cargo.lock` entry at least 7 days old, checked by the hour | ✅ After holding `lru` at 0.19.0. `url` 2.5.9 (fixes RUSTSEC-2026-0592) qualifies from 28 Nov 2026, 04:33 IST |
| `cargo fmt --all -- --check` | ✅ Clean |
| `cargo clippy --workspace --all-targets -- -D warnings` | ✅ Clean |
| Android clippy (`mirrorleaf-ffi`, `mirrorleaf-app`, arm64) | ✅ Clean; `netdev` 0.47 builds with the patched `ndk-context` |
| `cargo test --workspace` | ✅ 152 pass, including sync, pairing and photo transfer over Iroh on one machine and the relay's access test |
| The ledger's database tests on a throwaway Postgres 18 | ✅ 18 pass |
| `cargo deny check` | ✅ Bans, licences and sources ok; duplicate versions 40 → 37. Advisories: see ADR-013 (`cookie` exception until 30 Nov 2026; `url` to be updated) |
| Windows (CI, after the owner pushes) | ⏳ |

## Mixed versions on one Mac (Claude, 28 November 2026)

Two throwaway CLI devices in the session's scratch folder: one built from the last commit (Iroh 1.4.1), one from the upgrade (1.5.0). They weren't registered with any ledger, so our relay refused them and they could only connect directly.

| Check | Result |
|---|---|
| 1.5.0 device joins a 1.4.1 device's account (ticket) | ✅ Direct; notes received |
| 1.4.1 device joins a 1.5.0 device's account (ticket) | ✅ Direct; notes received |
| Later syncs (dialled from the remembered address) | 1.5.0 ↔ 1.5.0 ✅ direct in 0.1 s. Any pair with a 1.4.1 build, **including 1.4.1 ↔ 1.4.1**: not reachable. On one Mac the 1.4.1 build connects over loopback, which isn't remembered (1.5.0 uses 192.168.1.13 and remembers it). Two separate devices can't connect over loopback, so this doesn't affect real use. |
| Photo transfer between versions | Not covered here (needs the relay or two machines): owner test 3 |

---

## Owner tests

Run after the owner commits and pushes. The draft release from the `v0.5.5` tag has the release-signed APK, which installs over 0.5.1 and keeps the phone's notes.

| # | Step | Expected | Result |
|---|---|---|---|
| 1 | Redeploy the server (rsync, keep the secrets' owner, `docker compose --profile relay up -d --build`), then open `https://relay.mirrorleaf.app/healthz` and `https://ledger.mirrorleaf.app/health` | Both answer; the other sites on the server still answer | |
| 2 | With the server on 1.5.0, leave the phone and the Mac on 0.5.1. Turn the phone's Wi-Fi off and edit a note on the Mac | The edit reaches the phone over mobile data (0.5.1 devices through the 1.5.0 relay) | |
| 3 | Install 0.5.5 on the phone only. Add a note with a photo on the phone, with Wi-Fi on, then with Wi-Fi off | The note and the photo reach the 0.5.1 Mac both times | |
| 4 | Close the phone app. Edit a note on the Mac | The phone's push-woken job fetches it within about 10 s (`adb logcat -s mirrorleaf`) | |
| 5 | Switch the phone between Wi-Fi and mobile data while both apps are open | Sync carries on after each switch | |
| 6 | Install 0.5.5 on the Mac. Settings → About on both | "Mirrorleaf 0.5.5"; notes and photos intact | |
| 7 | Windows: install the 0.5.5 x64 or ARM build over 0.5.1 | Opens with its notes and syncs | |
