# KleoKlaw — Hero

Standalone hi-fi landing hero for **KleoKlaw** ("Get a j*b. Just text.").

Single self-contained `index.html` (assets are embedded and decoded client-side) plus an Open Graph preview image.

## Files
- `index.html` — the hero page (renders client-side)
- `og-image.png` — social share / Open Graph preview (1920×951)
- `vercel.json` — static deploy config

## Deploy
Static site — deploys as-is on Vercel (no build step). Push to GitHub and import, or `vercel --prod`.

## Local preview
```bash
npx serve .
# or
python3 -m http.server 8000
```
