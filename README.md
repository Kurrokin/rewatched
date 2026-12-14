# ReWatched for webOS

Latest release **1.0.2** is available from [GitHub Releases](https://github.com/Kurrokin/rewatched/releases/tag/v1.0.2). It passed 24 automated tests and inspector-simulated checks on OSE and LG C4. Actual Watched playback remains unverified. No physical remote was tested. [Report a problem](https://github.com/Kurrokin/rewatched/issues/new?template=bug.yml)

ReWatched is an unofficial webOS TV client for [Watched](https://watched.cx/home). It installs separately from ReAnime. The app and its local webOS service read public HTML. Our code makes no Watched API calls and needs no API key or separate backend.

**Playback depends on Watched.** Current public pages supplied no direct video sources. The app's hosted player remains available on LG TVs. If a QR code appears, the site requires its own confirmation before playback. The hosted player uses Watched’s menus, settings and controls. OSE browser playback and actual Watched streams are unverified. [Playback limitations](BUGS.md)

## Getting started

1. Install the IPK using webOS Dev Manager or `ares-install -d <device-name> <path-to-ipk>`.
2. Open ReWatched. Startup shows a black background and a small red in-app spinner while the catalog loads. Home defaults to **Watched**, with a rotating feature, streaming service tiles and poster rows from the site.
3. To add the Anime tab, turn on **Settings → Appearance → Show Anime**. It starts off. This hides navigation and the dedicated Anime catalog, not every animated title in Movies or Shows.
4. Select **Movies** or **Shows** to filter titles. Open series details to choose a season and episode. Use **+** to save a title. The Library history tab is labeled **Recently watched**. Saved titles and search data stay on the TV.
5. Hold Magic Remote OK for 650 ms on a focused title or press and hold it with the pointer. Pointer hover alone does not open its action menu. Featured Watch, Details, and My list controls are included. The order is **Go to title**, Add or Remove from My list, then a relevant history action. Go to title opens the main title page without playback. Removing from Recently watched clears that title's local history and resume and removes it from Continue watching. Removing from Continue watching hides it only from Home and Up next, keeping history and resume until it is played again. Other titles are unaffected. Back dismisses the menu. Short presses keep their existing action.
6. **Settings → Connection → Show website fallback** is off by default. This hides website shortcuts and external browser fallback. GitHub actions and the in-app hosted player remain available. Turn the option on to show website shortcuts and browser playback choices.
7. **Settings → Appearance → Show Live TV** is on by default and independent of both website fallback and the Anime toggle. Live TV opens in the external browser even if general website fallback is off. To select browser playback for other content, enable website fallback first.
8. Use the circular arrow for a manual refresh. The app also refreshes at startup and when returning to the foreground.

During direct video playback, Green toggles TV controls, Yellow switches between English and Japanese track labels when both are available, and Blue toggles subtitles. The test tracks both pointed to the same sample source, so no Japanese audio playback is confirmed. Watched hosted pages use their own controls for these actions.

## Build

With Node.js and the webOS CLI installed, run these commands from the repository root.

```sh
node --test tests/*.test.js
ares-package app service
node tools/release.cjs io.github.kurrokin.rewatched_1.0.2_all.ipk
```

The final command generates the update manifests for the packaged file. It does not upload anything.

[Features and controls](DOCUMENTATION.md) · [Device checks](HANDOFF.md) · [Tasks](TASKS.md) · [Known issues](BUGS.md)
