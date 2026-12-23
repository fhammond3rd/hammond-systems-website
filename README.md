# Hammond Systems Laboratory LLC Website Package

This is a static, editable website package for Hammond Systems Laboratory LLC.

## What's included

- `index.html` — the main one-page website
- `assets/css/styles.css` — site styling and brand colors
- `assets/js/main.js` — mobile navigation and small enhancements
- `assets/img/` — logo, submark, favicon, source logo sheet, and optimized WebP blueprint-style concept illustrations
- `content/site-copy.md` — editable copy reference
- `robots.txt` and `sitemap.xml` — starter search-engine files

## How to preview locally

Open `index.html` in a web browser.

For a more accurate local preview, you can run a simple local server from this folder:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Concept artwork

All artwork is AI-generated concept imagery, not photographs of HSL hardware or specifications of filed inventions. The page images are crops of two original files, which are kept in `assets/img/`:

- `hsl-wearable-augmentation-blueprint.webp`: source for `hero-figure.webp` and the four `project-*.webp` images
- `hsl-device-blueprint-studies.webp`: source for the three `pillar-*.webp` images

`share-card.jpg` is the 1200x630 picture shown when the site is linked on LinkedIn or in messages.

## Adding the founder photo and profile links

Open `index.html` and search for `FOUNDER PHOTO` and `PROFILE LINKS`. Each marks a ready-made block that is switched off. Add your photo file or addresses, then remove the comment marks as described there.

## Font

The site uses Inter, bundled in `assets/fonts/` with its open-source license, so it looks the same on every computer.

## Intellectual property portfolio

The IP Portfolio navigation item opens a dedicated section near the end of the page. It lists the three formal U.S. provisional patent application titles, with an explicit distinction between provisional applications and issued patents. Application numbers, filing PDFs, and additional technical details are deliberately not included. Keep the portfolio status accurate as the applications progress.

## How to change the brand color

Open:

```text
assets/css/styles.css
```

At the top, edit these variables:

```css
--hsl-navy: #021124;
--hsl-blue: #043ac1;
```

The blue value was sampled from the provided Hammond Systems Laboratory logo image.

## How to publish

This package can be uploaded to most static hosting services, including Netlify, Vercel, Cloudflare Pages, GitHub Pages, or a conventional web host.

For a simple launch, upload the full contents of this folder so that `index.html` is at the web root.

## Suggested next edits

1. Add the founder portrait and profile links (see above).
2. Replace concept images with cleared photos of real prototypes where possible.
3. Add a downloadable PDF capability statement.
4. If the live domain is not `https://hammondsystems.io/`, update `sitemap.xml` and the link addresses at the top of `index.html`.
