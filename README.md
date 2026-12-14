# ReWatched for webOS

Current public release **1.0.1** is available from [GitHub Releases](https://github.com/Kurrokin/rewatched/releases/tag/v1.0.1). Automated tests and device checks passed for app behavior and sample media. Actual Watched playback remains unverified. [Report a problem](https://github.com/Kurrokin/rewatched/issues/new?template=bug.yml)

ReWatched is an unofficial webOS TV client for [Watched](https://watched.cx/home). It installs separately from ReAnime. The app and its local webOS service read public HTML. Our code makes no Watched API calls and needs no API key or separate backend.

**Playback depends on Watched.** Current public pages supplied no direct video sources. The app's hosted player remains available on LG TVs. If a QR code appears, the site requires its own confirmation before playback. The hosted player uses Watched’s menus, settings and controls. OSE browser playback and actual Watched streams are unverified. [Playback limitations](BUGS.md)

## Getting started

1. Install the IPK using webOS Dev Manager or `ares-install -d <device-name> <path-to-ipk>`.
2. Open ReWatched. Startup shows a black background and a small red in-app spinner while the catalog loads. Home defaults to **Watched**, with a rotating feature, streaming service tiles and poster rows from the site.
3. To add the Anime tab, turn on **Settings → Appearance → Show Anime**. It starts off. This hides navigation and the dedicated Anime catalog, not every animated title in Movies or Shows.
4. Select **Movies** or **Shows** to filter titles. Open series details to choose a season and episode. Use **+** to save a title. The Library and search index stay on the TV.
5. **Settings → Connection → Show website fallback** is off by default. This hides website shortcuts and external browser fallback. GitHub actions and the in-app hosted player remain available. Turn the option on to show website shortcuts and browser playback choices.
6. **Settings → Appearance → Show Live TV** is on by default and independent of both website fallback and the Anime toggle. Live TV opens in the external browser even if general website fallback is off. To select browser playback for other content, enable website fallback first.
7. Use the circular arrow for a manual refresh. The app also refreshes at startup and when returning to the foreground.

## Build

With Node.js and the webOS CLI installed, run these commands from the repository root.

```sh
node --test tests/*.test.js
ares-package app service
node tools/release.cjs io.github.kurrokin.rewatched_1.0.1_all.ipk
```

The final command generates the update manifests for the packaged file. It does not upload anything.

[Features and controls](DOCUMENTATION.md) · [Device checks](HANDOFF.md) · [Tasks](TASKS.md) · [Known issues](BUGS.md)
