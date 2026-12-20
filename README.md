# midnight.jao.life

A daily countdown to midnight at [midnight.jao.life](https://midnight.jao.life).

## What this is

Four files: `index.html`, `page.css`, `sw.js` and `manifest.webmanifest`. The countdown script sits inside the page. Its styles come from the shared stylesheet at [css.jao.life/kernel.css](https://css.jao.life/kernel.css), like the other sites, plus its own `page.css` for the Midnight page styles (`.page-midnight`). A service worker keeps the page and both stylesheets in the browser, so the countdown opens and works with no network. It has no build step, no npm, no cookies, no tracking and no saved state. The only requests to another site are for that stylesheet, the tab icon and the app icons, and a strict content security policy allows those, the page's own stylesheet, inline code and the page's own worker and manifest only. Footer links go to `jao.life` and the privacy policy at `privacy.jao.life`. The tab icon, app icons and share card are in the `media` repo, served at `media.jao.life`, at `midnight/favicon.svg`, `midnight/icon-192.png`, `midnight/icon-512.png`, `midnight/apple-touch-icon.png` and `midnight/og.png`. The SVG tab icon follows the light or dark setting of the device; the app icons stay black on white.

The page shows the hours, minutes and seconds left until midnight on the visitor's device, in the device's own time zone. On days when the clocks change, it follows the device clock, so it can show 23 or 25 hours. It updates every second and resets at midnight for the next day. It follows the light or dark setting of the device and scales from smartwatch screens to TVs.

A web manifest lets a visitor add the countdown to a phone home screen and open it full screen, with a preview of the countdown in the install prompt.

## Share card

<img src="https://media.jao.life/midnight/og.png" width="520" alt="The share card for the page">

This is `midnight/og.png` in the `media` repo, 1200 × 630. It is the image that other sites show when a link to midnight.jao.life is shared.

## Files

- `index.html` — the countdown page.
- `page.css` — the Midnight page styles (`.page-midnight`).
- `sw.js` — keeps the page, its page stylesheet and the shared stylesheet for offline use. The cache is named `midnight-page-v6`; change that name when the page changes in a way the old copy must not keep.
- `manifest.webmanifest` — the name, colours, app icons and screenshots used when the page is added to a home screen.
- `CNAME` — the subdomain name for GitHub Pages.

The sites have no build step and no npm.
