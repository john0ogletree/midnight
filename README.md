# midnight.jao.life

A daily countdown to midnight at [midnight.jao.life](https://midnight.jao.life).

## What this is

Four files: `index.html`, `sw.js`, `404.html` and `manifest.webmanifest`. The countdown script sits inside the page. Its styles come from the shared stylesheet at [css.jao.life/kernel.css](https://css.jao.life/kernel.css), like the other sites, with the Midnight page styles (`.page-midnight`) as utility classes on the page elements. A service worker keeps the page, the shared stylesheet and the shared helper script in the browser, so the countdown opens and works with no network. It has no build step, no npm, no cookies, no tracking and no account. The theme choice (Auto, Light or Dark) is saved in this browser only, in local storage under `jao-theme`; it is never sent anywhere. The only requests to another site are for the stylesheet at `css.jao.life`, the helper script at `js.jao.life`, the tab icon and the app icons, and a strict content security policy allows those, inline code and the page's own worker and manifest only. The footer has an About this site note, the Updated date, a Share this page button (the phone Share menu when there is one, otherwise it copies the page link), links to `jao.life`, Updates and the privacy policy, and the Auto, Light and Dark theme buttons that the helper script adds. The tab icon, app icons and share card are in the `media` repo, served at `media.jao.life`, at `midnight/favicon.svg`, `midnight/icon-192.png`, `midnight/icon-512.png`, `midnight/apple-touch-icon.png` and `midnight/og.png`. The SVG tab icon follows the light or dark setting of the device; the app icons stay black on white.

The page shows the hours, minutes and seconds left until midnight on the visitor's device, in the device's own time zone. On days when the clocks change, it follows the device clock, so it can show 23 or 25 hours. It updates every second and resets at midnight for the next day. It follows the light or dark setting of the device, unless the visitor picks Light or Dark in the footer theme switch, and scales from smartwatch screens to TVs.

A web manifest lets a visitor add the countdown to a phone home screen and open it full screen, with a preview of the countdown in the install prompt.

## Share card

<img src="https://media.jao.life/midnight/og.png" width="520" alt="The share card for the page">

This is `midnight/og.png` in the `media` repo, 1200 × 630. It is the image that other sites show when a link to midnight.jao.life is shared.

## Files

- `index.html` — the countdown page.
- `sw.js` — keeps the page, the shared stylesheet and the shared helper script for offline use. The page shows the work in progress notice in the countdown card under the header and in the footer. The cache is named `midnight-page-v14`; change that name when the page changes in a way the old copy must not keep.
- `404.html` — the not-found page, which links back to `jao.life`, Updates and the privacy policy.
- `manifest.webmanifest` — the name, colours, app icons and screenshots used when the page is added to a home screen.
- `CNAME` — the subdomain name for GitHub Pages.

The sites have no build step and no npm.
