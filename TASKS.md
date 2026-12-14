# ReWatched tasks

## 1.0.3 · December 14, 2026

The More tab is gone. Its catalog shortcuts are in Settings → Browse. Select Aurora Liquid Glass under Appearance for matching launcher materials. Opening uses a composited red spinner. Tap Green for the controls or hold it for 650 ms to toggle player settings during direct playback. The hosted website handles its own controls. Hold OK on a title and choose **Remove from Continue watching/Recently watched** to clear both lists and its resume position. My list is unchanged.

All 25 local tests passed. The C4 installer reported success. No TV or emulator tests were run for this version.

## Release · 1.0.2

- [x] Pass all 24 automated tests.
- [x] Verify 650 ms title-card actions, ordering, single-title effects, short presses, and Back with inspector input on OSE and LG C4.
- [x] Verify Green, Yellow, and Blue shortcuts on sample direct video on both devices.
- [x] Verify all seven layout first cards and rendered title-button bindings in the OSE foreground. Check featured Watch, My list, and Details on the Watched layout.
- [x] Publish release 1.0.2.
- [x] Verify the Library history tab reads Recently watched on OSE.
- [ ] Verify physical Magic Remote input and hosted Watched playback controls.
- [ ] Confirm actual Watched playback after site verification succeeds.

## Release · 1.0.1

- [x] Add a black launch background and small red in-app spinner.
- [x] Add **Settings → Connection → Show website fallback**, off by default.
- [x] Hide website shortcuts and external browser playback choices when fallback is off while retaining GitHub actions and the in-app hosted player.
- [x] Add **Settings → Appearance → Show Live TV**, on by default and independent of Anime and website fallback.
- [x] Keep Live TV browser launch available when its separate visibility setting is on.
- [x] Pass the 20 automated tests and check website fallback persistence, hidden error shortcut, Live TV toggle, navigation, sample media controls, and exit confirmation on OSE and LG C4.
- [ ] Confirm actual Watched playback after site verification succeeds.
- [ ] Verify physical Magic Remote input and Live TV channel playback.
- [x] Publish the 1.0.1 release after app and sample media verification.

- [x] Set up the public repository, issue form, inbox and release manifests.
- [x] Read Watched public catalog pages without a Watched API integration.
- [x] Add the Watched layout, six alternative layouts, three themes and an optional Anime tab.
- [x] Add series seasons, three episode views, local history, refresh and indexed search.
- [x] Implement the full-screen player for direct video and handoff for hosted playback.
- [x] Run automated tests and install on OSE and LG C4.
- [x] Verify sample playback, pointer seeking and navigation with inspector input.
- [ ] Confirm an actual Watched stream after the TV's site verification succeeds.
- [ ] Verify physical Magic Remote input, Live TV channel playback and an in-place upgrade.
- [ ] Recheck OSE browser handoff on an image that permits external app launch.
- [ ] Extend catalog search if the site exposes server-rendered search pages.
- [ ] Recheck native player integration if Watched starts listing playable media in its HTML.
