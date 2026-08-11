# Pixel Pomodoro — website

The public site for [Pixel Pomodoro](https://barbamx.github.io/pixel-pomodoro-site/), a
macOS menu bar Pomodoro timer. Served by GitHub Pages from `main`.

This repo holds **only the website**. The app's source lives in a separate private repo.

| Page | URL | Used for |
| --- | --- | --- |
| Home | `/` | App Store **Marketing URL** |
| Support | `/support/` | App Store **Support URL** |
| Privacy | `/privacy/` | App Store **Privacy Policy URL** |

Both the support and privacy URLs are required by App Store Connect and must keep
resolving for as long as the app is on sale.

## Structure

Plain static HTML — no build step, no dependencies, no Jekyll (`.nojekyll` is present,
so files are served exactly as committed).

```
index.html          home
privacy/index.html  privacy policy
support/index.html  support and FAQ
assets/style.css    shared styles, in the app's own Sweetie 16 palette
assets/icon.png     the app icon, rendered from the mascot sprite
assets/screen-*.png App Store screenshots
```

To change a page, edit the HTML and push to `main`. Pages redeploys in a minute or so.

## Keeping it in step with the app

`privacy/index.html` mirrors `PRIVACY.md` in the app repo, and the screenshots are
generated there by `scripts/store-assets.sh`. If either changes, update it here too —
the App Store listing points at these pages, so they are the version users and App
Review actually read.
