# Changelog

Notable changes to midnight.jao.life. Dates and times are UTC, newest first.

## 2026-12-18

### 16:49 UTC

- Switch the SVG tab icon to a dark tile with white art in dark mode.

### 08:16 UTC

- Use the new John Ogletree branded favicon, ICO fallback and app icons.
- Mark the 192 px app icon as maskable too.

### 01:55 UTC

- Add a small ICO favicon fallback for old browsers, bookmarks and crawlers.
- Bump the page cache to v5.

### 01:04 UTC

- Match the home screen and Apple touch icons to the new black J mark favicon.

### 00:29 UTC

- Remove the noindex tag, so search engines can list the countdown.
- Allow the page to fetch its own files in the content security policy.
- Set a 12px floor on the small text, so the badge, labels, note and footer stay legible on phones.
- Bump the page cache to v4.

### 00:05 UTC

- The countdown panel and its parts now scale with the screen at every size.

## 2026-12-17

### 23:42 UTC

- Add phone and desktop screenshots to the web manifest, so the install prompt shows a preview of the countdown.

### 23:24 UTC

- Add a web manifest and app icons, so the countdown can be added to a phone home screen and open full screen.
- Allow the manifest in the content security policy and set the browser bar colour for light and dark mode.
- Add a jao.life link to the footer.
- Note how the countdown follows the device clock on clock-change days in the README.
- Bump the page cache to v3.

### 23:10 UTC

- Show a share card from `media.jao.life/midnight/og.png` when the page is shared.
- Add the Open Graph and Twitter card tags.
- Add the share card to the README.
- Bump the page cache to v2.

### 22:59 UTC

- On short or narrow screens, keep the Midnight title and show a larger countdown.

### 22:53 UTC

- Add the daily countdown page with an inline script and a layout that scales from smartwatch to TV screens.
- Add a service worker so the page and its shared stylesheet open offline.
- Add the `CNAME` file for `midnight.jao.life`.
- Add the README.
