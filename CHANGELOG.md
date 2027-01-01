# Changelog

Notable changes to midnight.jao.life. Dates and times are Eastern Time (Augusta, Georgia), newest first.

## 2027-01-01

### 17:30 ET

- Add the shared search box from `search.embed.js`. It highlights matching words on the page. Bump the page cache to `midnight-page-v22`.

## 2026-12-31

### 15:17 ET

- Make the Midnight countdown fill the screen width by dropping the width cap in `midnight.css`, update the README, and bump the cache to `midnight-page-v21`.

## 2026-12-30

### 16:31 ET

- Move the share card and install screenshots into single-file repos, update links and manifest screenshots, and bump the page cache to `midnight-page-v20`.

### 14:38 ET

- Update the remaining jao.life labels and description text to use the GitHub Pages addresses, and bump the saved copy to `midnight-page-v19`.

### 13:51 ET

- Move the page to `https://john0ogletree.github.io/midnight/`, remove the custom domain and CNAME file, update manifest links, and bump the saved copy to `midnight-page-v18`.

### 12:47 ET

- Load icons from `icon.jao.life`, allow `icon.jao.life` in the content security policy image list, and bump the saved copy to `midnight-page-v17`.
### 12:18 ET

- Replace utility classes on the Midnight page with semantic component names and bump the saved copy to `midnight-page-v16`.

### 10:01 ET

- Load the page style sheet `midnight.css` from `css.jao.life` after `kernel.css`, keep it in the service worker, and bump the saved copy to `midnight-page-v15`.

### 09:03 ET

- Restore the regular page markup, class names and cache name used with the regular style sheet, and drop the utility-only conversion fixes.

## 2026-12-29

### 23:11 ET

- Center the badge text in the Midnight header.

### 18:14 ET

- Use utility classes only for the brand header, shared footer, button, work-in-progress notice and 404 page; remove the old class hooks from the markup and script, load `site.js?v=2`, and bump the cache to `midnight-page-v15`.

## 2026-12-27

### 09:50 ET

- Add the work in progress notice in the countdown card under the header and in the footer, bump the cache to `midnight-page-v14` and update the README.

## 2026-12-24

### 18:20 ET

- Load the shared helper script from `js.jao.life` as `https://js.jao.life/site.js?v=1`, allow `https://js.jao.life` in the content security policy, bump the cache to `midnight-page-v13` and update the README.

## 2026-12-22

### 01:12 ET

- Point the Updates link in the footer and `404.html` at `updates.jao.life`, and update the Updated date to December 22, 2026.
- Bump the page cache to `midnight-page-v12`.

## 2026-12-20

### 22:05 ET

- Load the shared helper script `https://css.jao.life/site.js` in the page head and allow `https://css.jao.life` in the content security policy. It adds the Auto, Light and Dark theme switch to the footer and handles the new Share this page button (the phone Share menu when there is one, otherwise it copies the page link).
- Replace the footer with the shared `.site-foot` block: an About this site note, the Updated date, the Share this page button and links to jao.life, Updates and the privacy policy. The footer still hides on compact and short screens and in print.
- Add `404.html`, the shared not-found page.
- Keep `https://css.jao.life/site.js` in the service worker cache beside the shared stylesheet, and bump the page cache to `midnight-page-v11`.
- Update the README: the theme choice is saved in this browser only, in local storage under `jao-theme`.

## 2026-12-19

### 23:48 ET

- Use colon responsive class names on the countdown page, such as `compact:p-4rem`, `compact:text-15vmin` and `print:hidden`. The page looks the same. Bump the cache to `midnight-page-v10`.

### 23:05 ET

- Share more duplicate utility classes in `css.jao.life/kernel.css`, so the page uses fewer class names and the shared stylesheet is smaller. The page looks the same. Bump the cache to `midnight-page-v9`.

### 22:08 ET

- Share duplicate utility classes in `css.jao.life/kernel.css`, so the page uses fewer class names and the shared stylesheet is smaller. The page looks the same. Bump the cache to `midnight-page-v8`.

### 21:49 ET

- Go back to one global utility-first stylesheet. Remove the local `page.css` file, put the Midnight page styles in `css.jao.life/kernel.css` as utility classes, and load only the shared stylesheet. Remove the page's own stylesheet from the content security policy and the service worker cache. Bump the cache to `midnight-page-v7`.

### 20:47 ET

- Move the Midnight page styles (`.page-midnight`) into a local `page.css` file loaded after `kernel.css`. Allow the page's own stylesheet in the content security policy and keep it in the service worker cache. Bump the cache to `midnight-page-v6`. The page looks the same.

## 2026-12-18

### 11:49 ET

- Switch the SVG tab icon to a dark tile with white art in dark mode.

### 03:16 ET

- Use the new John Ogletree branded favicon, ICO fallback and app icons.
- Mark the 192 px app icon as maskable too.

## 2026-12-17

### 20:55 ET

- Add a small ICO favicon fallback for old browsers, bookmarks and crawlers.
- Bump the page cache to v5.

### 20:04 ET

- Match the home screen and Apple touch icons to the new black J mark favicon.

### 19:29 ET

- Remove the noindex tag, so search engines can list the countdown.
- Allow the page to fetch its own files in the content security policy.
- Set a 12px floor on the small text, so the badge, labels, note and footer stay legible on phones.
- Bump the page cache to v4.

### 19:05 ET

- The countdown panel and its parts now scale with the screen at every size.

### 18:42 ET

- Add phone and desktop screenshots to the web manifest, so the install prompt shows a preview of the countdown.

### 18:24 ET

- Add a web manifest and app icons, so the countdown can be added to a phone home screen and open full screen.
- Allow the manifest in the content security policy and set the browser bar colour for light and dark mode.
- Add a jao.life link to the footer.
- Note how the countdown follows the device clock on clock-change days in the README.
- Bump the page cache to v3.

### 18:10 ET

- Show a share card from `media.jao.life/midnight/og.png` when the page is shared.
- Add the Open Graph and Twitter card tags.
- Add the share card to the README.
- Bump the page cache to v2.

### 17:59 ET

- On short or narrow screens, keep the Midnight title and show a larger countdown.

### 17:53 ET

- Add the daily countdown page with an inline script and a layout that scales from smartwatch to TV screens.
- Add a service worker so the page and its shared stylesheet open offline.
- Add the `CNAME` file for `midnight.jao.life`.
- Add the README.
