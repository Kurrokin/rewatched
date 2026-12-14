# Known limitations

## Version 1.0.2 status

- All 24 automated tests passed. Title-card actions and direct-media color buttons were checked with inspector input on OSE and LG C4. No physical remote was tested.
- Sample English and Japanese track labels pointed to the same source. This verified source selection only, not Japanese audio.
- Actual Watched-stream playback remains unverified. The last hosted playback check in 1.0.1 stopped at phone confirmation.

## Version 1.0.1 status

- All 20 automated tests passed. Website-toggle and Live TV visibility behavior were checked on OSE and LG C4. Playback of a real Watched title remains unverified.
- Website fallback is off by default. It hides website shortcuts and external browser playback choices. GitHub actions and the in-app hosted player remain available.
- Live TV visibility is controlled independently and is on by default. It is intended to open in the external browser when shown. The Live TV browser handoff and channel playback were not tested for 1.0.1.
- The browser playback option appears only when website fallback is enabled.
- Current public Watched pages returned no direct media sources. The hosted player requested phone confirmation and the video remained at 0 during the latest attempt.
- Sample W3C MP4 and Apple HLS files played on the tested devices. These fixtures do not confirm playback from Watched.

- **Watched playback needs device confirmation.** The sampled movie and series HTML exposed empty media source lists. The site prohibits embedding on other origins. On the LG C4 the hosted player requested QR confirmation on a phone or computer. Playback of a Watched title remains unconfirmed.
- **Hosted controls differ.** Website controls, subtitle sizes, audio choices, seeking intervals and server menus belong to Watched. The custom TV bar and local resume time work only for direct media.
- **OSE browser handoff.** The emulator rejected browser launch with a permission error. Direct navigation to the verification page also stopped OSE's web runtime during an early prototype check. The app displays a link on launch failure. The LG C4 accepted browser launch.
- **Search coverage.** The TV indexes pages it has loaded. Search excludes titles outside that index. Browser-only catalog features and dynamically loaded pages are not mirrored.
- **Shared origin.** Both configured hosts point to Watched. The second hostname cannot recover from a service-wide outage.

[Report a bug](https://github.com/Kurrokin/rewatched/issues/new?template=bug.yml). Omit verification codes, private device addresses, cookies and account data.
