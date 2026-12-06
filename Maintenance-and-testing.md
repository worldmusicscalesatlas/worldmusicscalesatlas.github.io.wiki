# Maintenance and testing

[Home](Home) · [Repository](https://github.com/worldmusicscalesatlas/worldmusicscalesatlas.github.io) · [Actions](https://github.com/worldmusicscalesatlas/worldmusicscalesatlas.github.io/actions)

## Maintenance phase

The current scope is frozen against new features, broad catalog expansion and discretionary visual redesign. Essential defect fixes, security work, accessibility corrections and source-supported scientific corrections remain appropriate. A [recovery snapshot dated 6 December 2026](https://github.com/worldmusicscalesatlas/worldmusicscalesatlas.github.io/tree/snapshot/atlas-2026-12-06) preserves the application after the navigation and piano-voice changes. It is a recovery branch, not an immutable tag or a certification of a stable release.

## Local development

From the repository directory, serve the files using `python3 -m http.server 8000` and open `http://localhost:8000`. Node.js 22 or later is specified in the repository README. Run:

```sh
npm test
npm run seo:check
```

After an authorized catalog or built-in mode change, regenerate the static reference pages and sitemap with `npm run seo:generate`. Review the data changes and generated output together. Production changes affecting cached assets must maintain coherent service-worker versions and offline behavior.

## Release verification

A stable designation requires review of all automated quality checks and browser smoke tests (Chromium, Firefox and WebKit), along with practical checks on desktop and a physical mobile device. Check navigation, globe, comparison, keyboard, playback, custom tuning, saved collections, offline recovery and source links. Browser automation does not certify every device's audio behavior or perceptual sound quality. Review failed tests instead of treating a merge as proof of a successful release.

No new stable tag is asserted in this document. Consult the current Actions results and GitHub Releases for the release status.

## Reporting a defect

Open an issue with the affected page URL, model ID if relevant, browser/device, reproducible steps, expected and actual behavior, and relevant error messages. For scientific corrections include the original source and numerical evidence. Avoid attaching private recordings or user data unless authorized and essential.
