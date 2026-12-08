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

## Quote form
The hero form works without a backend. On submit it opens the visitor's text app with a pre-filled message to (702) 802-1042.
To receive requests by email instead (more reliable on desktop):
1. Create a free form at https://formspree.io and copy its endpoint (`https://formspree.io/f/xxxxxxx`).
2. In `index.html`, search for `FORM_ENDPOINT` and paste the endpoint between the quotes.
