# ReWatched repository guidance

- Keep documentation aligned with the app source and distinguish implementation behavior from tested behavior.
- The catalog reads public HTML from `watched.cx` and `www.watched.cx`. Do not add calls to Watched API endpoints as part of catalog browsing.
- Search is limited to titles indexed locally from Watched pages.
- Keep the Library local. Do not add account, profile, or sign-in shortcuts.
- Website fallback is under Settings → Connection and is off by default. When disabled, hide website shortcuts and external browser playback options. Keep GitHub actions and the in-app hosted player available.
- Show Live TV is a separate Appearance setting, on by default. It is independent of website fallback and the Anime setting. Live TV opens in the external browser.
- Do not show a browser playback option unless website fallback is enabled.
- A direct media source may be used only when the public page HTML provides one. Hosted playback requires the site's same-origin verification and may behave differently by target. Do not claim playback success without recorded evidence.
- Record emulator and TV results in `HANDOFF.md`. Keep known playback limitations in `BUGS.md`.
- Preserve returned files in `inbox/`. Never include private device addresses, credentials, cookies, or tokens in tracked files.
- GitHub pull and push actions occur only on an explicit user request.
