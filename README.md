# ReWatched for webOS

[Download ReWatched 1.0.0](https://github.com/Kurrokin/rewatched/releases/tag/v1.0.0) · [Report a problem](https://github.com/Kurrokin/rewatched/issues/new?template=bug.yml)

ReWatched is an unofficial LG TV client for [Watched](https://watched.cx/home). It installs separately from ReAnime. The app and its local webOS service read public HTML without a Watched API key, API requests or a separate backend.

**Playback depends on Watched.** The pages tested supplied no direct video sources. The app opens Watched’s player on LG TVs. If a QR code appears, scan it and complete confirmation on your phone. Until the site accepts verification, playback cannot start. The hosted player uses Watched’s own menus, settings and controls. [Playback limitations](BUGS.md)

## Getting started

1. Install the IPK using webOS Dev Manager or `ares-install -d <device-name> <path-to-ipk>`.
2. Open ReWatched. Home defaults to **Watched**, with a rotating feature, streaming service tiles and poster rows from the site.
3. To add the Anime tab, turn on **Settings → Appearance → Show Anime**. It starts off. This hides navigation and the dedicated Anime catalog, not every animated title in Movies or Shows.
4. Select **Movies** or **Shows** to filter titles. Open series details to choose a season and episode. Use **+** to save a title. The Library and search index stay on the TV.
5. Use the circular arrow for a manual refresh. The app also refreshes at startup and when returning to the foreground.

## Build

With Node.js and the webOS CLI installed, run these commands from the repository root.

```sh
node --test tests/*.test.js
ares-package app service
node tools/release.cjs io.github.kurrokin.rewatched_1.0.0_all.ipk
```

The final command generates the update manifests for the packaged file. It does not upload anything.

[Features and controls](DOCUMENTATION.md) · [Device checks](HANDOFF.md) · [Tasks](TASKS.md) · [Known issues](BUGS.md)
