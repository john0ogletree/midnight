# john0ogletree.github.io/midnight

A daily countdown to midnight at [john0ogletree.github.io/midnight](https://john0ogletree.github.io/midnight).

## In plain words

This page shows how much time is left until midnight on your own device.
It uses your device's time zone. It works on a watch, phone, tablet, computer, or TV.

## Words used here

- **Style sheet:** a file that tells web pages how to look.
- **Helper script:** a small set of instructions that the browser runs.
- **Service worker:** a small helper that saves copies of a page and its files in the browser for offline use.
- **Web manifest:** a small setup file. It gives a page a name, colours, and icons, and lets a visitor add the page to a phone home screen.
- **Tab icon:** the small picture in a browser tab. **Home-screen icons:** the pictures on a phone's main screen. **Share card:** the picture shown when a link is shared.
- **Local storage (`localStorage`):** a small storage box inside the browser. It keeps data on this device only, not on a server.
- **Cookie:** a small file a website can ask your browser to store so it can remember you later. **Tracking:** tools that follow what you do across sites.
- **Install prompt:** the question a device shows when you choose to add a page to the home screen.
- **GitHub Pages:** the service that keeps the site's files online.

## What the countdown does

The page shows the hours, minutes, and seconds left until midnight on the visitor's device, in the device's own time zone.
On days when the clocks change, it follows the device clock, so it can show 23 or 25 hours.
It updates every second and resets at midnight for the next day.
It follows the light or dark setting of the device, unless the visitor picks Light or Dark in the footer theme switch.

The web manifest lets a visitor add the countdown to a phone home screen and open it full screen. The install prompt shows a preview of the countdown.

## Privacy and offline use

The site sets no cookies, has no tracking, and needs no account.
The theme choice (Auto, Light, or Dark) is saved in this browser only, in local storage under `jao-theme`. It is never sent anywhere.

A service worker saves the page, the shared and page style sheets, and the shared helper script in the browser. The countdown then opens and works with no network.
The only requests to another site are for the style sheets at `john0ogletree.github.io/css`, the helper script at `john0ogletree.github.io/js`, the search box script at `john0ogletree.github.io/search`, the tab icon and home-screen icons, and the install screenshots when the install prompt asks for them.
A safety rule on the page allows only those requests, code written inside the page, and the page's own worker and web manifest.

The page also loads the shared search box script from `john0ogletree.github.io/search/search.embed.js`. It highlights matching words on the page and keeps nothing.

The footer has an About this site note, the updated date, a **Share this page** button, links to `john0ogletree.github.io/Link-in-bio`, Updates, and the privacy policy, and the **Auto / Light / Dark** theme buttons from the helper script.
The Share button opens the phone's Share menu when there is one. Otherwise it copies the page link.

The tab icon and home-screen icons are in the `icon` repo at `john0ogletree.github.io/icon/midnight/`. The share card is in the `midnight-og` repo at `john0ogletree.github.io/midnight-og/og.png`.
The tab icon follows the light or dark setting of the device. The home-screen icons stay black on white.

## Share card

<img src="https://john0ogletree.github.io/midnight-og/og.png" width="520" alt="The share card for the page">

This is `og.png` in the `midnight-og` repo, 1200 × 630. It is the picture that other sites show when a link to john0ogletree.github.io/midnight is shared.

## Files

- `index.html` — the countdown page. The countdown script sits inside the page.
- `sw.js` — the offline helper. The saved copy is named `midnight-page-v22`. Change that name when the page changes in a way the old copy must not keep.
- `404.html` — the not-found page. It links back to `john0ogletree.github.io/Link-in-bio`, Updates, and the privacy policy.
- `manifest.webmanifest` — the web manifest. It gives the page its name, colours, icons, and screenshots for the home screen.

The site has no build step, no ready-made code packages, and no server.
