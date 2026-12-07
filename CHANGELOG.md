# Version 2.3 (7 Dec 2026)

- Renamed to **ARMYVERSE – KL Concert Edition** (title, header, home-screen name, manifest, passport image, footer, icon).
- Footer credit "Made with 💜 by Munmun from India" now on every tab.
- Latest forecast from the scheduled check (7 Dec, 2:30 PM MYT).
- Vercel Speed Insights and Web Analytics (plain script tags, Vercel only).
- Service worker cache `klkit-v7-2026-12-07`.

# Version 2.1: change log, test report and open issues

## What changed

**Compatibility (most important)**
- Replaced all 44 uses of CSS `light-dark()`. iOS Safari 17.4 and older don't support it, so on those iPhones many colours would have failed. Colours now come from plain tokens with `prefers-color-scheme` media queries, which work everywhere.
- Added fallbacks for `color-mix()` (top and bottom bars) and `dvh` units (emergency sheet, fan sign).
- Detects when the browser blocks storage (private mode) and shows a warning in My Plan instead of failing silently.

**Visual design**
- The Home hero is now a concert ticket: an "ADMIT ONE · ARMY" header, a large Fraunces countdown with thin dividers, a perforated tear line with notches, and a stub with Date, Show, Gate and Venue fields. Your saved seat appears on the stub.
- New **Next step** card under the ticket, pointing to the first unfinished task (seat, leave-by time, checklists, squad points).
- Type scale tightened. Fraunces (weight 600) is used for headings, the hero, the countdown, the chant and the passport. Outfit is used for everything else, and the unused 800 weight is gone. Fallbacks are Georgia / Times for headings and the system font for text.
- Ticket-stub dashed dividers between sections replace plain lines.
- Links have clear underlines, and buttons give a small press response.
- Contrast: small pink text on pale pink rose from 3.6:1 to 4.9:1 (new pink `#b5285f`). Every key text and background pair tested is at or above 4.5:1 in both themes.

**Labels**
- Renamed to Officially confirmed, Historical guidance, Community-sourced, To be verified, Not announced yet and Estimate, with a definition list on Home and a "not an official app" line.

**Usability**
- Transport steps now read as a numbered timeline: "Step 1 · Train", a dashed connector, and an "Open in Maps" link on each step.
- Map pins are bigger (14 px radius, 22 px tap area). The map itself is labelled "Schematic · not to scale".
- Passport: guilloche background, serial number, machine-readable line, and long names and cities that shrink to fit instead of breaking mid-word. The saved PNG has the same details, with no overlaps even for very long text.
- Fan sign: a landscape screen-style preview whose text sizes itself to fit, a visible ✕ close button in full screen, and a "turn sideways" tip. Pulse stays off when the phone asks for reduced motion.
- Squad card: a privacy note **before** the form, and the emergency contact still hidden by default.
- Emergency sheet and fan sign now lock the page behind them, move focus inside, trap Tab, close with Escape, and return focus when closed. The countdown no longer announces every second to screen readers.

**Offline (`sw.js`, `manifest.json`)**
- Cache bumped to `klkit-v3`. Only this app's old caches are deleted.
- A failed font or file request offline now returns an empty response instead of an error.
- Navigation falls back to the saved page even with query strings.
- The manifest gained `id`, `lang` and `categories`.

**Content:** no concert times, rules, transport timings, event dates or setlist entries were changed. Only the label names changed.

## Features preserved

Countdown for 12 and 13 Dec (7:30 PM MYT, Live Nation) · night selector · ARIRANG colour mode · five-tab bottom navigation and section chips · SOS sheet · latest updates · quick access · readiness ring · fan events · route planner (8 starting points) · schematic venue map with 12 pins · Grab, driving, gates and bags tabs · entry rules (confirmed vs historical) · seat finder and category table · rain plan and forecast · getting home · setlist · pop-up and billboard · Touch 'n Go guide · places and maps · BTS guide, members, glossary, chant, tips · outfit lookbook and comfort rules · ARMY passport, image save, use on fan sign, copy · fan sign with 6 colours, pulse and full screen · My seat · leave-by planner · travel and concert-day checklists with custom items · squad card with hidden emergency contact and copy · install help · sources list · PWA manifest and offline service worker. All `kl26_*` storage keys are unchanged.

## Test report (Chromium via Playwright, 6 Dec 2026)

| Check | Result |
| --- | --- |
| Widths 320, 375, 390, 430, 768, 1280 × purple and ARIRANG modes × light and dark phone settings (24 combinations), all 5 tabs | No sideways scrolling, nothing clipped, last content clear of the bottom bar |
| JavaScript errors | None. The only console messages were the test machine blocking Google Fonts, which also confirmed the fallback fonts work |
| Countdown | Matches 13 Dec 19:30 MYT (11:30 UTC) within 3 seconds |
| Saved data from v1/v2 | Night, ticks, custom item, leave-by, squad, sign, colour, route, pin, passport and seat all loaded; all 14 keys intact afterwards |
| Route planner, map pins, seat finder (208a → CAT 4), places | Pass |
| Passport with a very long name and city | Card text fits, PNG downloads, no overlaps |
| Fan sign | Opens, focus moves to ✕, page behind locked, closes and unlocks |
| SOS | Focus moves in, Tab stays inside, Escape closes |
| Checklists, readiness ring, next-step card | Pass |
| Colour mode toggle on and off | Pass |
| Internal links, unlabelled fields, unnamed buttons | 0 broken, 0 unlabelled, 0 unnamed |
| Storage blocked | No errors; warning shown; countdown works |
| Offline | Service worker active; network off, page reloaded from the saved copy with "Offline · saved copy" |

## Needs real-device testing or outside checks

- **Real phones:** home-screen install on iPhone Safari and Android Chrome, the safe-area spacing around the notch and home bar, and the share sheet for the passport image (Web Share with files). Also check older iPhones (iOS 15–17) now that the colour fallbacks are in.
- **Inside Claude's viewer:** offline mode isn't available, and "Save image" may be blocked; it falls back to a screenshot tip.
- **Content still waiting on official sources:** gate times, bag size, power bank, poncho and bottle rules (Live Nation's BTS guide); late or extended train hours, especially for Sunday 13 Dec (Rapid KL); the weather forecast (refresh closer to the date).
- **Fan-compiled details:** last month's late-train times, gate and hub positions on the map, and the section-to-category table are labelled Community-sourced or To be verified. Check them against official notices.
