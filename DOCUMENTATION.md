# ReWatched 1.0.1 features and controls

ReWatched is an unofficial webOS TV app for Watched. Its catalog comes from public HTML at `watched.cx` and `www.watched.cx`. Our code makes no Watched API calls. App behavior and sample media checks passed on OSE and LG C4. Actual Watched playback remains unverified.

## Browsing and website fallback

ReWatched reads public page data from [watched.cx](https://watched.cx/home) and [www.watched.cx](https://www.watched.cx/home). The webOS service decodes JSON in the HTML without evaluating page scripts. These two hostnames share a service and can be unavailable together. Choose the preferred host under **Settings → Connection**. A failed home request falls back to the last saved catalog when available.

| Area | Behavior |
| --- | --- |
| Home | Featured titles, provider collections and poster rows. Pause the feature rotation with the control beside the slide indicators. |
| Movies and Shows | Browse public results by genre, year or sort order. Select Random or open a provider collection. |
| Search | Searches titles indexed from pages opened on this TV. A website shortcut for broader browsing appears when website fallback is enabled. |
| Anime | Settings → Appearance → Show Anime reveals a dedicated tab. Mapped entries open the matching movie or TV season. Any website shortcut follows the website fallback setting. |
| Live TV | Shown when **Settings → Appearance → Show Live TV** is on. It is on by default and opens the Live TV page in the external browser. This setting is independent of Anime and website fallback. |
| Library | My list, Recently opened and New releases are stored locally. There is no sign-in or site account synchronization. |
| More | Local schedule based on dated episodes of saved and recently opened shows, search, services, optional website shortcut, issue drafts and updates. |
| Refresh | Startup, foreground return and the refresh button check home collections and episode counts for saved and recently opened series. |
| Support | Report a bug opens a public GitHub draft for review. Check for updates reads the public release manifest. Install via Homebrew Channel when available or download a release IPK. |

**Settings → Connection → Show website fallback** is off by default. It hides website shortcuts and external browser playback choices when disabled. GitHub actions and the in-app hosted player remain available. Enable website fallback to expose website shortcuts and optional browser playback. Live TV remains controlled by its independent setting.

## Appearance

Choose **Watched**, **Cinema**, **Gallery**, **Spotlight**, **Netflix**, **Prime Video** or **Apple TV**. The last three are TV presentation styles. All use Watched's catalog. Choose Midnight, Liquid Glass or Aurora Liquid Glass independently.

Classic shows episodes in two columns. List is a single column and Grid has six columns. The season selector and episode ranges remain accessible for long series. The playback bar setting lets you show both server and soundtrack, either one or neither on the direct player. Startup has a black background and small red in-app spinner.

## Playback

**On hosted Watched pages** the site handles playback, verification and player controls. Current public movie and TV pages return empty source lists and serve the hosted player after site verification. The hosted player is same-origin only. The in-app hosted-player path remains available when website fallback is disabled. On LG webOS this is the primary path. On webOS OSE a browser path is used when available. The optional browser playback setting appears only when website fallback is enabled. No local timecode is read from hosted pages.

**On direct video** the following controls apply when the page supplies a playable HTTPS source.

- Move the pointer over the timeline to preview a time and click to seek. Left and Right seek ten seconds. Up and Down switch control rows.
- Use −10s, +10s and +30s on the bar. The gear contains quality, subtitles, speed, audio and server selection. Choices depend on the media tracks supplied. The playback bar and gear never show a browser shortcut.
- English audio is preferred, with caption size at 50%. The player stays full screen. It has no screenshot, PiP or exit-full-screen action.
- Auto play, next episode within the current season, chapter-based skipping and exit confirmation are available. Playback progress is saved locally.

[Testing and limitations](HANDOFF.md)
