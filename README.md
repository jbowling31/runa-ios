# RUNA Harbor — iOS (TestFlight)

This repo holds the Godot-exported Xcode project for **the whole RUNA game** (TestFlight 17, Dec 7 2026: built from AnimeMMORPG 4548f7c1; opens in Dawncrest, like
`Play Runa.cmd`), split into `parts/` because GitHub caps single files at 100 MB. The App Store Connect app
record is still named "RUNA Harbor"; rename it there any time (App Information), the bundle ID stays. A GitHub Actions workflow builds it on a
Mac runner and uploads it to TestFlight. No Mac needed.

## One-time setup: repo secrets

Settings → Secrets and variables → Actions → **New repository secret**, four times:

| Name | Value |
|---|---|
| `ASC_KEY_ID` | App Store Connect API key ID (10 characters) |
| `ASC_ISSUER_ID` | Issuer ID (UUID shown above the keys list) |
| `ASC_KEY_P8` | The whole contents of the `AuthKey_XXXX.p8` file, including the BEGIN/END lines |
| `APPLE_TEAM_ID` | Team ID (10 characters, Membership details) |

Secrets are never shown in logs and can't be read back, even in a public repo.

## Build

Actions → **Build and upload to TestFlight** → **Run workflow**. Takes about 15–25 minutes.
Each run uses the run number as the build number, so every upload is new.
After it finishes, Apple processes the build (5–30 min), then it appears in
App Store Connect → RUNA Harbor → TestFlight and in the TestFlight app on your iPhone.

## Memory

The whole game is big (about 2.4 GB of memory on a PC while Dawncrest builds). The workflow asks iOS for the
**increased memory limit** (on by default, `big_memory` when running it). If Apple's signing step rejects that
entitlement, run the workflow again with `big_memory` unticked.

## Signing

By default (`signing: manual`) each run creates its own App Store distribution certificate and profile through the
API (`tools/asc_sign.py`), signs the app with them, uploads, then revokes and deletes them. That keeps the app's
entitlements (the increased memory limit). The API key needs the **Admin** role. `signing: cloud` uses Xcode's cloud
signing instead, which drops entitlements.

## Logs on the phone

The game writes `logs/godot.log` into its own folder, visible in the iPhone **Files** app (On My iPhone > RUNA).

## If signing fails

Automatic signing on a fresh Mac runner relies on Apple's cloud-managed certificates.
If the log says the key isn't allowed to create or use a distribution certificate,
make a new API key with the **Admin** role (Users and Access → Integrations → App Store
Connect API), and update `ASC_KEY_ID` and `ASC_KEY_P8`. The issuer and team IDs stay the same.

## Updating the game

Re-export from the main project (`tools/web_build_v01/build_web.sh` with `TARGET=ios`: `slim`, `ios settings`,
`import` until done, `ios`),
tar + gzip `build_ios/`, split into 90 MB pieces, replace `parts/`, regenerate `parts.sha256`.

## TestFlight 18 / iOS v13 (Dec 15 2026)
AnimeMMORPG d09161c8 + the on-disk Dawnweaver rename (uncommitted app-chat edits) + the Harbor Rescue exit fix
(harbor_depths.gd). Opens in the new Dawncrest (`RUNA_TOWN` = `new`), its own Harbor Rescue, rebuilt heroes,
townsfolk, quest givers and enemies. No town bake in this pack (the new town builds live; about 24 s to play on the VM).
Pack 1,396,888,812 bytes, 10 parts (part10 of build 17 removed). Handoff: docs/production/ios_v13_HANDOFF.md.

## TestFlight 19 / iOS v15 (Dec 19 2026)
AnimeMMORPG 370382a7 (ios_v15_HANDOFF: one game, two zones) + the on-disk Dawnweaver rename. The hand-built Dawncrest, Goldenreach and its
warren, the world in zones with the blue border line, both bakes (Dawncrest heights/plants, Goldenreach p1), HUD v30, Mixamo / KayKit motion.
Pack 1,697,518,960 bytes, 12 parts.
