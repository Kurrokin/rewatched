# ReWatched 1.0.2 handoff

## 1.0.3 · December 14, 2026

The More tab is gone. Its catalog shortcuts are in Settings → Browse. Select Aurora Liquid Glass under Appearance for matching launcher materials. Opening uses a composited red spinner. Tap Green for the controls or hold it for 650 ms to toggle player settings during direct playback. The hosted website handles its own controls. Hold OK on a title and choose **Remove from Continue watching/Recently watched** to clear both lists and its resume position. My list is unchanged.

All 25 local tests passed. The C4 installer reported success. No TV or emulator tests were run for this version.

Version 1.0.2 is published. Actual Watched stream playback remains unverified. The physical remote was not tested.

## 1.0.2 verification

- All 24 automated tests passed.
- On both OSE and LG C4, inspector-simulated OK holds on focused titles and pointer click holds checked the action order, repeated-OK prevention, My list add/remove, Recently watched removal, Continue watching hide, Go to title, Back, and unchanged short presses. Pointer hover alone does not open the menu.
- In the OSE foreground, checked the first card and all rendered title-button bindings across seven home layouts. On the Watched layout, also checked featured Watch, My list, and Details controls. These featured controls were not checked on the LG C4.
- On OSE, the W3C MP4 sample verified Green control visibility, Blue subtitle on/off with a test caption track, and Yellow switching between English and Japanese labels while preserving position. Both labels referred to the same sample. This verifies source selection only and does not confirm Japanese audio.
- On the LG C4, the Apple HLS sample verified Green control visibility, Blue subtitle on/off with a test caption track, and Yellow English/Japanese label switching while preserving playback position. The labels referred to the same sample and do not confirm Japanese audio.
- The last hosted playback check in 1.0.1 stopped at phone confirmation. Actual Watched playback is unverified.

Hold Magic Remote OK for 650 ms on a focused title or press and hold it with the pointer. The ordered actions are Go to title, My list add/remove, then the relevant history action. Go to title opens the main title page without playback. Remove from Recently watched clears history and resume for that title and removes it from Continue watching. Remove from Continue watching only hides it from Home and Up next, keeping history and resume until it is played again. No action affects other titles. Back dismisses the menu.

On direct video, Green toggles TV controls, Yellow switches English and Japanese track labels when available, and Blue toggles subtitles. Watched hosted playback retains its own controls.

## ReWatched 1.0.1 handoff (previous release)

## 1.0.1 checks

- All 20 automated tests passed. The total was counted from the two test files in this repository.
- On OSE at 1920 × 1080, verified the black app screen with a centered 40px animated red spinner at (960, 540). This is the app screen. No operating system launch frames were observed.
- On both OSE and LG C4, website fallback could be turned on and off and the setting persisted. On OSE the error-screen website shortcut was hidden by default.
- On both devices, Show Live TV appeared in navigation and More. Its on/off setting was independent of Anime and website fallback. The Live TV browser handoff and channel playback were not tested for this release.
- On OSE, played a W3C MP4 fixture. On the LG C4, played an Apple HLS fixture, sought with the pointer, used D-pad controls, opened native settings without a browser action, and confirmed the exit prompt. These were sample media fixtures, not Watched streams.
- The public Watched movie page again requested phone confirmation. The video remained at 0, so playback of an actual Watched title remains unverified.

Website fallback is off by default. It hides website shortcuts and external browser playback choices while GitHub actions and the in-app hosted player remain. The playback menu has no website button. Show Live TV is on by default, independent of website fallback and Anime. The browser playback option appears only when website fallback is enabled.

## ReWatched 1.0.0 handoff (historical)

The app ID is `io.github.kurrokin.rewatched`. The package includes the UI and a local HTML reader. ReAnime has its own ID, settings and installation.

## Verification

- All 18 Node tests passed. Built the app and service together. Installed on the webOS OSE emulator and LG C4.
- Both devices loaded the Watched catalog and alternate www host, seven home layouts, three themes and three episode views. Tested the Anime toggle, Movies, Shows, genre filtering, provider collections, local search, season selection, manual refresh and the GitHub draft dialog.
- Checked directional and pointer input using the device inspector. A physical handset was not independently tested.
- On the emulator the native player ran a W3C video sample. On the LG C4 a separate Apple HLS sample played, and the pointer sought to approximately 666 seconds of 1,800. The player settings gear and exit confirmation worked. These controlled tests used media fixtures through the inspector, separate from Watched.
- On the C4, Live TV and the website shortcuts moved the app to the background for the browser. Live channel playback was not verified. OSE denied the browser launch request.
- Watched's public playback pages provided no direct media. The LG player reached site confirmation. Verification and decoding of an actual Watched stream remain open. See [BUGS.md](BUGS.md).

## Release

The current public release is [1.0.1](https://github.com/Kurrokin/rewatched/releases/tag/v1.0.1). Build instructions are in [README.md](README.md). The following hash and IPK details belong to historical release 1.0.0. Its SHA-256 was `60b0f31f06786cfff4243714503b53c430e5d74c1f9e390bf1840ac214f27e4d`.

## Returned files

Store returned files in `inbox/` and record their source and sanitized findings here. Do not publish personal data, verification codes or credentials.
