# bustedpluggerstudios.com

Website for Busted Plugger Studios, served by GitHub Pages from this repo with the custom domain
`bustedpluggerstudios.com` (set in `CNAME`). It is a normal project repo, so other Pages sites on the account
are not served under this domain; the Spudillion game is deliberately not playable here.

- `index.html`: studio page (pure HTML/CSS, no build step)
- `spudillion/privacy.html`: Spudillion privacy policy (linked from the Play listing and the app)
- `assets/`: pixel art and screenshots (copies of the Spudillion repo's `store/screenshot-*.png`: farm 01, weather 02, tools 03, look 04, house 05, daily 07)
- `CNAME`: the custom domain
- Add `app-ads.txt` here once AdMob is set up (it must be at the domain root).

(c) 2026 Busted Plugger Studios. All rights reserved.

When you change an image in `assets/`, bump the `?v=` number on its `src` in `index.html`.
Browsers keep files for up to 10 minutes, so without that phones can show the old image.
