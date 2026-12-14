# Known limitations

- **Watched playback needs device confirmation.** The sampled movie and series HTML exposed empty media source lists. The site prohibits embedding on other origins. On the LG C4 the hosted player requested QR confirmation on a phone or computer. Playback of a Watched title remains unconfirmed.
- **Hosted controls differ.** Website controls, subtitle sizes, audio choices, seeking intervals and server menus belong to Watched. The custom TV bar and local resume time work only for direct media.
- **OSE browser handoff.** The emulator rejected browser launch with a permission error. Direct navigation to the verification page also stopped OSE's web runtime during an early prototype check. The app displays a link on launch failure. The LG C4 accepted browser launch.
- **Search coverage.** The TV indexes pages it has loaded. Search excludes titles outside that index. Browser-only catalog features and dynamically loaded pages are not mirrored.
- **Shared origin.** Both configured hosts point to Watched. The second hostname cannot recover from a service-wide outage.

[Report a bug](https://github.com/Kurrokin/rewatched/issues/new?template=bug.yml). Omit verification codes, private device addresses, cookies and account data.
