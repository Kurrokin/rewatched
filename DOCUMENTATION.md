# ReWatched features and controls

## Browsing

ReWatched reads public page data from [watched.cx](https://watched.cx/home) and [www.watched.cx](https://www.watched.cx/home). The webOS service decodes JSON in the HTML without evaluating page scripts. These two hostnames share a service and can be unavailable together. Choose the preferred host under **Settings → Connection**. A failed home request falls back to the last saved catalog when available.

| Area | Behavior |
| --- | --- |
| Home | Featured titles, provider collections and poster rows. Pause the feature rotation with the control beside the slide indicators. |
| Movies and Shows | Browse public results by genre, year or sort order. Select Random or open a provider collection. |
| Search | Searches up to 1,400 titles indexed from pages opened on this TV. The globe opens the website for broader browsing. |
| Anime | Settings → Appearance → Show Anime reveals a dedicated tab and its service shortcut. Mapped entries open the matching movie or TV season. |
| Live TV | Opens the site's Live TV page in the TV browser. |
| Library | My list, Recently opened and New releases are stored locally. There is no sign-in or site account synchronization. |
| More | Local schedule based on dated episodes of saved and recently opened shows, search, services, website, issue drafts and updates. |
| Refresh | Startup, foreground return and the refresh button check home collections and episode counts for saved and recently opened series. |
| Support | Report a bug opens a public GitHub draft for review. Check for updates reads the public release manifest. Install via Homebrew Channel when available or download a release IPK. |

## Appearance

Choose **Watched**, **Cinema**, **Gallery**, **Spotlight**, **Netflix**, **Prime Video** or **Apple TV**. The last three are TV presentation styles. All use Watched's catalog. Choose Midnight, Liquid Glass or Aurora Liquid Glass independently.

Classic shows episodes in two columns. List is a single column and Grid has six columns. The season selector and episode ranges remain accessible for long series. The playback bar setting lets you show both server and soundtrack, either one or neither on the direct player.

## Playback

**On hosted Watched pages** the site handles playback, verification and player controls. The packaged app does not request streams from private APIs. Watched’s own website may make its own requests. Current movie and TV pages require the hosted player. The TV browser is an alternative under **Settings → Playback → Open playback in**. No local timecode is read from hosted pages.

**On direct video** the following controls apply when the page supplies a playable HTTPS source.

- Move the pointer over the timeline to preview a time and click to seek. Left and Right seek ten seconds. Up and Down switch control rows.
- Use −10s, +10s and +30s on the bar. The gear contains quality, subtitles, speed, audio, server selection and Open in browser last. Choices depend on the media tracks supplied.
- English audio is preferred, with caption size at 50%. The player stays full screen. It has no screenshot, PiP or exit-full-screen action.
- Auto play, next episode within the current season, chapter-based skipping and exit confirmation are available. Playback progress is saved locally.

[Testing and limitations](HANDOFF.md)
