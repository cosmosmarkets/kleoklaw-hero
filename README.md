# KleoKlaw — Hero

Standalone hi-fi landing hero for **KleoKlaw** ("Get a j*b. Just text.").

The page is a single self-contained `index.html` — assets are embedded and decoded client-side at runtime, so it renders with no build step.

## Files
- `index.html` — the hero page (renders client-side)
- - `og-image.png` — Open Graph / social share preview (1920x951)
  - - `vercel.json` — static deploy config (clean URLs + cache headers)
   
    - ## Deploy
    - Static site, no build step. Import this repo on Vercel, or run `vercel --prod` locally.
   
    - ## Local preview
    - ```bash
      npx serve .
      # or
      python3 -m http.server 8000
      ```
      
