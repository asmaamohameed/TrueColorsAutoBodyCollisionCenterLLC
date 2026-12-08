# True Colors Auto Body Collision Center: website

A one-page static site. No build step: `index.html` plus the `images/` folder.

## Preview locally
```
python -m http.server 5173
```
Then open http://localhost:5173

## Deploy (GitHub → Vercel)
1. Push this folder to a new GitHub repo.
2. In Vercel: **Add New → Project → Import** the repo.
3. Framework preset: **Other**. Leave the build command empty and set the output directory to `./`.
4. Deploy. After you connect a domain, put the full URL in the `og:image` meta tag in `index.html`.

## Editing
- Phone, address and hours are in `index.html`. Search for `702` or `Monday`.
- Logo: `images/logo-mark.svg`
- Photos: `images/*.webp` (the originals from Google Maps are in `images/raw/`, which git ignores)
