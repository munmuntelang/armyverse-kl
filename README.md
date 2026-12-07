# ARMYVERSE – KL Concert Edition (version 2.3)

Formerly "ARMY KL Concert Kit". Made by Munmun from India.

An unofficial, fan-made mobile companion for BTS WORLD TOUR 'ARIRANG' at TM Stadium Nasional, Bukit Jalil, Kuala Lumpur, on 12 and 13 December 2026. Not affiliated with BTS, HYBE, BIGHIT MUSIC, Live Nation, GoLive Asia or Rapid KL.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app: HTML, CSS and JavaScript in one file |
| `manifest.json` | Install settings (name, colours, icons) |
| `sw.js` | Service worker that saves the app for offline use (cache `klkit-v4-2026-12-07`) |
| `icons/` | 192, 512 and maskable 512 PNGs, plus the Apple touch icon |
| `CHANGELOG.md` | What changed in 2.1, features kept, test report, open issues |

## Deploy it (free, about 5 minutes)

Offline mode and installing as an app need a normal **HTTPS** website. They don't work inside Claude's artifact viewer, which blocks service workers.

**Netlify Drop (easiest)**
1. Go to app.netlify.com/drop.
2. Drag the whole `army-kl-kit` folder onto the page.
3. You get an https link straight away. Share it with fans.

**GitHub Pages:** create a public repository, upload every file and the `icons` folder, then go to Settings → Pages → Deploy from branch → `main` / root.

**Cloudflare Pages or Vercel:** upload the folder as a static site with no build step.

### Updating the content later
1. Edit `index.html`.
2. In `sw.js`, change `VERSION` (for example to `klkit-v4-2026-12-10`). **If you skip this, phones keep showing the old saved copy.**
3. Upload again. Phones pick up the new version the next time they open the app with signal.

These are the parts most likely to need updating when Live Nation publishes the BTS event guide: `#gates-line` (Home), `#rules-confirmed` / `#rules-likely` (Concert → Entry rules), `#wx-forecast` / `#wx-updated` (Rain plan), `#train-home` (Getting home) and `#last-updated` (My Plan → Sources).

## Install on a phone

- **iPhone (Safari):** open the link → Share → **Add to Home Screen**.
- **Android (Chrome):** open the link → **Install app** (or ⋮ → Add to Home screen). My Plan → Install shows an Install button where Chrome offers it.
- Open it once with signal before concert day. After that it opens without data, and the top bar shows "Offline · saved copy".

## Visitor stats and speed (Vercel)

`index.html` loads Vercel **Speed Insights** and **Web Analytics** with plain script tags, so no `npm install` is needed. They load only on the Vercel site (never inside Claude or on localhost). To start collecting data:

1. Vercel dashboard → your project → **Speed Insights** → **Enable**.
2. Same project → **Analytics** → **Enable**.
3. Redeploy (drop the folder again, or push to Git). Data appears after the first visits.

Visits opened from the installed home-screen app carry `?src=app` in Web Analytics, so you can filter installed-app use.

## Privacy

Everything a fan types (seat, checklists, squad card, emergency contact, passport, fan sign) is stored only in that browser's `localStorage`, under keys starting with `kl26_`. Nothing is uploaded. The service worker caches only the app's own static files and Google Fonts, never personal data, and never Vercel's `/_vercel/` analytics routes. Web Analytics and Speed Insights are anonymous and cookie-free.
