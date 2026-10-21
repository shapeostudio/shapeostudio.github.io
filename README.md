# shapeostudio.github.io

Website for Shapeo Studio on GitHub Pages: the studio page, the Crystal Sort privacy policy and `app-ads.txt` for AdMob.

| File | Public address |
|---|---|
| `index.html` | `https://shapeostudio.github.io/` |
| `crystal-sort/privacy.html` | `https://shapeostudio.github.io/crystal-sort/privacy.html` |
| `crystal-sort/terms.html` | `https://shapeostudio.github.io/crystal-sort/terms.html` |
| `app-ads.txt` | `https://shapeostudio.github.io/app-ads.txt` |
| `404.html` | shown for any address that doesn't exist |
| `style.css` | shared styling: dark by default, light when the visitor's device is set to light; the game's 12 crystal colours as accents |
| `fonts/` | Space Grotesk (headings) and JetBrains Mono (labels), self-hosted with their SIL Open Font License files; no requests to Google Fonts |
| `assets/` | the two Crystal Sort screenshots on the home page (432 x 768 JPG) |
| `.nojekyll` | empty; tells GitHub Pages to serve the files as they are, so this README isn't published as a page |

## Before publishing

1. Support email: shapeostudio99@gmail.com (already filled in on both pages).
2. Replace `EFFECTIVE_DATE` in `crystal-sort/privacy.html` and `crystal-sort/terms.html` with the date you publish them, e.g. "1 December 2026".
3. Check `app-ads.txt` against AdMob (Apps → View all apps → app-ads.txt → How to set up app-ads.txt). The line here uses the publisher ID from the game's AdMob app ID; copy AdMob's line exactly if it differs.
4. The policy says the game has Settings → Privacy options. That row must be in the game before release (Google Play Release.md, section 4).
5. In AdMob → Privacy & messaging, create and publish a **European regulations (GDPR)** message, and optionally a **US state regulations** message. The game's consent form only appears once these exist, and the policy's consent section depends on them.
6. The Terms page promises that Restore purchases brings back Remove ads and the Starter pack's crystal set (not coins). Make the billing code do exactly that (Google Play Release.md, section 3).

## Setting up GitHub Pages

1. Create a GitHub account or organisation named `shapeostudio`.
2. Create a **public** repository named exactly `shapeostudio.github.io`. A user or organisation site is served at the top level of the address, which `app-ads.txt` needs; a project site (`shapeostudio.github.io/<repo>/`) would not work.
3. Upload these files, keeping the folder layout.
4. Repository Settings → Pages: Source "Deploy from a branch", branch `main`, folder `/ (root)`. Turn on "Enforce HTTPS".
5. After a minute or two, open the three addresses above to check them.

## In Play Console and AdMob

- Store listing → Website: `https://shapeostudio.github.io`
- App content → Privacy policy: `https://shapeostudio.github.io/crystal-sort/privacy.html`
- AdMob checks `app-ads.txt` on the website named in the store listing once the app is published and linked. It can take up to a day to show as found.

## Updating the look

- Screenshots: replace `assets/crystal-sort-home.jpg` and `assets/crystal-sort-level.jpg` (keep 9:16) when the UI refresh lands.
- When the game is live, change the Status row in `index.html` to a Google Play link or badge.
- `404.html` uses root paths (`/style.css`), so it only looks right when served by GitHub Pages, not opened as a local file.

## Keep in step with the game

Update the privacy policy, and the Play Console Data safety form, whenever an SDK is added or changed. When analytics is added, replace its section in the policy and add it to the sharing table. The HTML comment near the top of the policy says the same.
