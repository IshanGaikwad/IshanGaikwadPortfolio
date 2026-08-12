# Ishan Gaikwad — Portfolio (Urban Jungle Edition)

Single-file portfolio site: scroll-driven metro-door hero, animated jungle,
LED tickers, custom cursor with leaf trail. No build step, no dependencies.

## Deploy on GitHub Pages

1. Create a new repository on GitHub (e.g. `portfolio` — or `<username>.github.io`
   to publish at the root URL).
2. Upload `index.html` (and `hero.webp` if you add it — see below).
3. In the repo: **Settings → Pages → Source: Deploy from a branch → main / (root) → Save**.
4. Your site goes live at `https://<username>.github.io/<repo>/` within a minute or two.

Works the same on Netlify or Vercel — just drag the folder in.

## Optional (recommended): make the hero image local

The photorealistic hero image currently loads from a CDN, with two automatic
fallbacks (so the site always works). To make the site fully self-contained:

1. Download the image:
   https://d8j0ntlcm91z4.cloudfront.net/user_3HSd6363nzXz8o7OSgqn6tCbKKt/hf_20260810_174435_50daf03d-8860-4284-b35f-88de6e646a4d.png
2. Convert/save it as `hero.webp` (any image tool; or just rename a .jpg to
   hero.webp won't work in all browsers — use an actual WebP or edit the
   HERO_SOURCES list in index.html to match your filename, e.g. "hero.png").
3. Put it next to `index.html` in the repo. The page tries `hero.webp` first,
   then the CDN, then an illustrated fallback.

## Notes

- Fonts (Archivo, Pirata One, Space Grotesk, VT323) load from Google Fonts.
- Reduced-motion users get a static, fully readable version automatically.
- Content sourced from Ishan's resume; edit `index.html` directly to update.
