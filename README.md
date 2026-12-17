# midnight.jao.life

A daily countdown to midnight at [midnight.jao.life](https://midnight.jao.life).

## What this is

Two page files: `index.html` and `sw.js`. The countdown script sits inside the page. Its styles come from the shared stylesheet at [css.jao.life/kernel.css](https://css.jao.life/kernel.css), like the other sites. A service worker keeps the page and that stylesheet in the browser, so the countdown opens and works with no network. It has no build step, no npm, no cookies, no tracking and no saved state. The only requests to another site are for that stylesheet and the tab icon, and a strict content security policy allows those, inline code and the page's own worker only. A footer link goes to the privacy policy at `privacy.jao.life`. The tab icon and share card are in the `media` repo, served at `media.jao.life`, at `midnight/favicon.svg` and `midnight/og.png`.

The page shows the hours, minutes and seconds left until midnight on the visitor's device, in the device's own time zone. It updates every second and resets at midnight for the next day. It follows the light or dark setting of the device and scales from smartwatch screens to TVs.

## Share card

<img src="https://media.jao.life/midnight/og.png" width="520" alt="The share card for the page">

This is `midnight/og.png` in the `media` repo, 1200 × 630. It is the image that other sites show when a link to midnight.jao.life is shared.

## Files

- `index.html` — the countdown page.
- `sw.js` — keeps the page and its shared stylesheet for offline use. The cache is named `midnight-page-v2`; change that name when the page changes in a way the old copy must not keep.
- `CNAME` — the subdomain name for GitHub Pages.

The sites have no build step and no npm.
