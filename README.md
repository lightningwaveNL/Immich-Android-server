# immich-android-server

Experimental build recipes for running an [Immich](https://github.com/immich-app/immich) server **directly on an Android phone** (arm64), so the official Immich Android app can talk to `http://localhost:2283` with no other server involved.

> **Status: early work in progress. Nothing here is verified to run on a device yet.**
> This is an unofficial hobby project and is **not affiliated with or endorsed by the Immich team**.

## Goal

- Two apps: a small server app (foreground service) that runs Immich's server on the phone, and the unmodified official Immich app as the client.
- Photos stay where they are. The server reads the gallery through Immich's *External Library* feature instead of keeping a second copy.
- Pinned to **Immich v3.4.2**, so server and app versions always match.

## What is in this repo

This repo contains only **build recipes**, not the programs' source code. Everything is downloaded at build time from the official upstream sources at pinned versions.

| Part | Version | Status |
|---|---|---|
| PostgreSQL (+ `pg_trgm`, `unaccent`, `uuid-ossp`, `cube`, `earthdistance`) | 18.7 | build script written, untested |
| pgvector | 0.8.7 | build script written, untested |
| Redis | 8.12.2 | build script written, untested |
| Node.js | 24.22.1 | build script written, untested |
| ffmpeg, libvips (sharp), exiftool | - | not started |
| Immich server v3.4.2 packaging | - | not started |
| Android wrapper app (foreground service) | - | not started |

Not planned for the first version: the machine-learning service (face recognition and smart search) and heavy video transcoding.

## How the build works

`.github/workflows/build-native.yml` runs on GitHub Actions with Android NDK r28c and cross-compiles for `aarch64-linux-android` (API 33). Binaries are linked with 16 KB page alignment, and the build fails if that check does not pass.

- `config.env` holds versions and the install prefix.
- `scripts/` holds one build script per component.
- `patches/` holds the small patches that make the programs compile and run on Android.

Run it from the repo's **Actions** tab with **Run workflow**. The results appear as downloadable artifacts on the run page.

## Delete behaviour (read this before using it on real photos)

In Immich v3.4.2, emptying the Immich trash (or letting it expire after 30 days) also deletes the **original file** of external-library photos. On a single phone that file is usually the only copy. Keep the Immich trash enabled and be careful. A safer option that moves originals to Android's own trash is planned.

## Credits

- [Immich](https://github.com/immich-app/immich) by the Immich team.
- [Termux](https://github.com/termux/termux-packages): the Android patches for PostgreSQL, Redis and Node.js used here are taken from their package recipes, and `libandroid-shmem` is from the Termux project too.
- PostgreSQL, pgvector, Redis, Node.js and util-linux (libuuid) keep their own upstream licenses.

## License

AGPL-3.0, the same license family as Immich. See `LICENSE`. This is not legal advice; check the licenses of all included components before you distribute a built app.
