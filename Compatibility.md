# Compatibility

HyperHLE is a **high-level emulator**: each app needs the iPhone OS APIs it uses to be implemented in Rust. Compatibility is therefore per-app and grows continuously.

## What tends to work

* Early iPhone OS apps/games (2.x–4.x era) that stick to UIKit / Core Graphics / OpenGLES 1.1
* Many GLES 2.0 games, thanks to the GLES→desktop-OpenGL translation layer
* Apps using GameKit/StoreKit partially (stubbed unless the feature is implemented)

## Known-good & recently fixed apps

The upstream changelog (mirrored in the repo's `CHANGELOG.md`) tracks newly working titles per release — e.g. Devil May Cry 4 Refrain, Eternal Legacy, Dungeon Hunter 2, N.O.V.A. 2, Star Battalion, Doom Resurrection and others. Treat those lists as guidelines, not guarantees.

## Reporting results

The best channel is **AppDB** — the compatibility-report web app at https://appdb.touchhle.org, built into this repo (see [[AppDB]]):

1. Search for the app; if it exists, add your report (works / partial / broken, device, notes).
2. If it doesn't exist yet, submit a new entry.
3. Attaching the output of `--dump=linking-info` (see [[Debugging]]) makes triage much faster — it shows exactly which APIs the app requested that aren't implemented.

Reports can also be filed as GitHub issues on the repository, but AppDB is preferred since it builds a public compatibility database.

## Tips when an app misbehaves

* Black screen → often Core Animation/EAGL composition; try a newer build, these get fixed regularly.
* Missing UI text → font issue; check `touchHLE_fonts/` is shipped with the build.
* Crash with unimplemented symbols → see [[Debugging]]; check if a newer build already implements them.
