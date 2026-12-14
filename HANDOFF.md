# ReWatched 1.0.0 handoff

The app ID is `io.github.kurrokin.rewatched`. The package includes the UI and a local HTML reader. ReAnime has its own ID, settings and installation.

## Verification

- All 18 Node tests passed. Built the app and service together. Installed on the webOS OSE emulator and LG C4.
- Both devices loaded the Watched catalog and alternate www host, seven home layouts, three themes and three episode views. Tested the Anime toggle, Movies, Shows, genre filtering, provider collections, local search, season selection, manual refresh and the GitHub draft dialog.
- Checked directional and pointer input using the device inspector. A physical handset was not independently tested.
- On the emulator the native player ran a W3C video sample. On the LG C4 a separate Apple HLS sample played, and the pointer sought to approximately 666 seconds of 1,800. The player settings gear and exit confirmation worked. These controlled tests used media fixtures through the inspector, separate from Watched.
- On the C4, Live TV and the website shortcuts moved the app to the background for the browser. Live channel playback was not verified. OSE denied the browser launch request.
- Watched's public playback pages provided no direct media. The LG player reached site confirmation. Verification and decoding of an actual Watched stream remain open. See [BUGS.md](BUGS.md).

## Release

Build instructions are in [README.md](README.md). The [1.0.0 release](https://github.com/Kurrokin/rewatched/releases/tag/v1.0.0) uses the same IPK as the last installation. SHA-256 is `60b0f31f06786cfff4243714503b53c430e5d74c1f9e390bf1840ac214f27e4d`.

## Returned files

Store returned files in `inbox/` and record their source and sanitized findings here. Do not publish personal data, verification codes or credentials.
