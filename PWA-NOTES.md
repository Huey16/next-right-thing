# Next Right Thing — PWA wrap notes

The public edition served from this folder is a self-contained export of the
`next-right-thing-public-edition` artifact. The export itself knows nothing
about being an installable app; the PWA pieces below were added around it on
2026-12-05 so visitors can install it to a phone home screen from the GitHub
Pages link. **Nothing was pushed to GitHub from this staging pass** — the push
is a separate step.

## What was added

- `index.html` — two surgical insertions only (verified: removing them
  restores the pristine export byte-for-byte; diff is +106 / −0 lines):
  1. In `<head>`, immediately before `</head>` (after the app's `</style>`):
     manifest link, `theme-color`, mobile/apple web-app-capable metas,
     apple-mobile-web-app-title/status-bar-style, apple-touch-icon link, and
     PNG icon links (192/512).
  2. Immediately before `</body>` (after the app's final `</script>`): one
     self-contained script that registers `sw.js` and shows a slim install
     banner — Android/Chromium via `beforeinstallprompt` with an Install
     button, iOS Safari with Share → "Add to Home Screen" guidance. The
     banner never shows when the app runs standalone or after dismissal
     (remembered in `localStorage` key `nrt-install-dismissed`), and it sits
     above the app's fixed bottom tab bar so it never covers the tabs or the
     crisis block.
- `manifest.json` — name/short_name "Next Right Thing", `start_url`/`scope`
  ".", `display: standalone`, portrait. Colors taken from the page's own CSS
  variables: `theme_color` #7e22ce (the app's `--purple`), `background_color`
  #faf6ec (the app's `--bg`).
- Icons, all rendered from the clean green-letters emblem
  (`~/workspace/your_files/gaming-branding/nrt-logo-green-letters.jpg`):
  - `icon-192.png` (192×192, full-bleed emblem)
  - `icon-512.png` (512×512, full-bleed emblem)
  - `apple-touch-icon.png` (180×180, emblem composited on #faf6ec — opaque)
  - `icon-maskable-512.png` (512×512, emblem at 60% centered on #faf6ec,
    ~20% safe-zone padding; the emblem is dark/full-bleed, so its square edge
    shows against the cream padding — expected)
- `sw.js` — service worker, cache name `nrt-v1`. Cache-first for the app
  shell (`./`, index.html, manifest.json, the four icons), network-first with
  cache fallback for navigations, same-origin GETs only — nothing
  cross-origin is cached. Old caches are deleted on activate.

## Rule for future rebuilds

Any re-export of the public edition (artifact export → new `index.html`)
**must be re-wrapped with these same PWA pieces before pushing**: the two
`index.html` insertions, plus `manifest.json`, `sw.js`, and the four icons
alongside it. An unwrapped re-export would silently strip home-screen
installs. If the app shell's file list changes, update `APP_SHELL` in
`sw.js` and bump the cache name (`nrt-v2`, …) so installed phones pick up
the new shell.
