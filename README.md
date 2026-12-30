# WingBalance legal & support pages

Static site published with GitHub Pages at <https://wingbalance.github.io/>.

- `/terms/` — Terms of Use
- `/privacy/` — Privacy Policy
- `/support/` — Support (email: wingbalance.app@icloud.com; GitHub Issues as secondary)
- `/guides/` — Weight & balance guides for common training aircraft (e.g. `/guides/cessna-172/`)
- `/sitemap.xml` / `/robots.txt` — search-engine discovery (update `lastmod` when a page changes)

- **Keep the Google Search Console verification tag** (`<meta name="google-site-verification">` in
  `index.html`'s `<head>`). Removing it may drop the site's verified status in Search Console.

- `/app/version.json` — version policy read by the app at launch (`minimumSupportedVersion`,
  `recommendedVersion`, `updateURL`). The App Store ID in `updateURL` is a placeholder until the
  App Store Connect record exists.

No build step: plain HTML, CSS, and one JSON file, no cookies, analytics, or JavaScript.
