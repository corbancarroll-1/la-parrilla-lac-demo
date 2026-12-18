# La Parrilla LAC: demo website

Concept site for **La Parrilla L.A.C. (Latin American Cuisine)**, 209 Farley St, Hutto, TX 78634.
Live: https://corbancarroll-1.github.io/la-parrilla-lac-demo/

## The pitch
4.8★ with real demand, but Google has **no phone and no website**, Restaurantji files it under Georgetown, and the only online presence is a bare Toast ordering page. This site gives it a front door: menu with prices, the Latin American specialties, hours with live status, and an Order online button that hands off to their existing Toast page.

## Real vs. guessed
| Item | Source |
|---|---|
| Name, address, 4.8★ / 187 reviews, no phone, no website | Google Maps (lead research, Dec 2026) |
| Menu and prices | Toast ordering page |
| Hours | Toast online-ordering hours (Mon 5:15–7:45 PM looks odd): **confirm** |
| Phone (737) 240-2221 | Restaurantji, **not on Google: confirm** |
| Review lines, 93% five-star | Restaurantji (paraphrased) |
| Grill art | **Illustration**: photos pending (Chrome was offline) |

Look: Syne + DM Sans, charcoal / ember orange / smoke / teal.

## Stack & standards
- Plain HTML/CSS/JS, no build step. Preview with `python3 -m http.server` and open http://localhost:8000.
- Fonts self-hosted from Fontsource (SIL OFL, see `assets/fonts/OFL-LICENSE.txt`).
- Security: strict CSP (no inline JS/CSS, no third-party hosts), HSTS, nosniff, frame-deny, referrer and permissions policy in `_headers` and `vercel.json`. JSON data is validated before use and rendered with `textContent` only. Demo forms validate on the client, have a honeypot, and send nothing.
- Accessibility: semantic landmarks, skip link, visible focus, keyboard tabs and menu (Escape closes), labelled fields with inline errors, count-ups announce the final number only, pausable ticker, all motion off under `prefers-reduced-motion`. axe-core (WCAG 2.1 A/AA): 0 violations, desktop and 390px mobile, no horizontal scroll.
- Live open/closed status in Central Time from `data/hours.json` (where present): the owner edits one file.

## Before going live
- Confirm everything marked Confirm / Demo / Prices to add on the page.
- Swap Google Maps customer photos (or illustrations) for the business's own.
- Wire any form to a real endpoint and add its host to `connect-src` / `form-action`.

## Photos
Real photos pulled from the Google Maps listing (customer/owner uploads) on 2026-12-18. Swap for the owner's own shots once they send them.
