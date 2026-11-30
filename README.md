# Cura homepage, Concept 10

This is Concept 10 of the Cura homepage. It takes the Concept 9 layout and swaps in UI drawn from the real Cura dashboards: a flip hero for employees, companies and providers, navy dashboard cards, and the dashboard's own blue buttons. It also adds the partner logos and the new copy.

Live canvas: https://claude.ai/artifact/JqaxDNHs8k2qj2bd5DQbyz (the Concept 10 row)

## What's in here

| Folder | What it is |
|---|---|
| `canvas/` | The design source. `Main.dc.html` is the page. There are seven device boards for checking layouts (360, 393 and 430 phones; 768 and 1024 tablets; a 1280 laptop; a 1920 desktop), plus `canvas.json`, which lays out the boards. Images in here point at the canvas uploads (`/_blob/…`). |
| `website/` | The same page as a standalone website, with responsive images. |
| `website/dist/` | The built site, ready for any static host (Vercel, Netlify, S3, cPanel). Serve it from a web server; double clicking `index.html` won't work. |
| `website/images-original/` | Full quality source images. The build generates every optimized size from these. |

## Run or rebuild

You need Node 18 or newer.

```
cd website
npm install
npm run dev      # local preview at http://localhost:5173
npm run build    # optimizes the images, then builds dist/
npm run preview  # serves dist/ to check the production build
```

The site reads its design from `website/src/Main.dc.html`, which is a copy of `canvas/Main.dc.html`. `src/main.tsx` does three things:

1. Reads the markup and logic straight from that file.
2. Swaps each canvas upload for the optimized `<picture>` set.
3. Renders the result with React.

To change the design, edit `Main.dc.html` and rebuild.

### Porting to your own stack

If you're porting this to Next.js or another framework instead of shipping `dist/` as is, treat `Main.dc.html` as the spec:

- **Styles:** everything is in the `<helmet>` block, including every breakpoint and the container queries on `.c9-hero`.
- **Markup:** follows the helmet block. `{{name}}` holes are filled from `renderVals()`, `<sc-for>` is a loop and `<sc-if>` is a condition.
- **Behaviour:** lives in the `Component` class at the bottom of the file. That covers the hero flip and balance count, the hide on scroll navbar, the scroll stories and the slider arrows.

## Screen sizes

The layout is fluid from 320px up to 2560px. Spacing and type use `clamp()`, so they scale smoothly between the breakpoints below rather than jumping.

| Width | What changes |
|---|---|
| 1280 and up | Full desktop: hero text left with the flip card right; feature and process cards two up, two down; Built for Everyone as a full grid |
| 901 to 1279 | Same layout, tighter gutters; the hero stacks once its container gets too narrow (container query) |
| 900 and below | Everything stacks and centres; feature and process cards go to one column; Built for Everyone becomes a slider with centred arrows |
| 560 and below | Hero tabs switch to short labels (Employees, Companies, Providers); buttons go full width; phone spacing |

Tested by rendering the built site at 360, 393, 430, 768, 1024, 1280, 1440 and 1920 wide. There was no sideways scrolling at any width.

## Images: one set per screen

`npm run images` (also part of `build`) turns `images-original/` into `public/img/` and writes `src/images.json`, which the page uses to write `srcset`.

| Image | Original | Sizes made | Formats |
|---|---|---|---|
| wellness (yoga, keyhole and Wellness slide) | 2400×2400 | 480, 768, 1080, 1440, 1920, 2400 wide | AVIF, WebP, JPEG |
| pharmacy | 2000×1333 | 480, 768, 1080, 1440, 1920, 2000 wide | AVIF, WebP, JPEG |
| team | 1600×1067 | 480, 768, 1080, 1440, 1600 wide | AVIF, WebP, JPEG |
| doctor | 1400×933 | 480, 768, 1080, 1400 wide | AVIF, WebP, JPEG |
| logo-white | drawn 32px tall | 1x, 2x, 3x | PNG, WebP |
| mark-cura (chat avatar, favicon) | drawn 20px tall | 1x, 2x, 3x | PNG, WebP |
| partner-hygeia | drawn 56px tall | 1x, 2x, 3x | PNG, WebP |
| partner-dm-pharmacy | drawn 88px tall | 1x, 2x, 3x | PNG, WebP |
| partner-mycover | drawn 40px tall | 1x, 2x, 3x | PNG, WebP (transparent) |
| partner-heala | drawn 48px tall | 1x, 2x, 3x | PNG, WebP |
| keymask | vector | one file | minified SVG |

How the images load:

- Each photo tells the browser how wide it's drawn (`sizes`), so the browser downloads the smallest file that stays sharp on that screen. It prefers AVIF, then WebP, then JPEG.
- Logos and partner marks are cut at exactly 1x, 2x and 3x of the height they're drawn at, so they're crisp on retina screens without being oversized.
- Everything below the fold loads lazily.

Measured on the built site, total images downloaded for the whole page (scrolled to the bottom):

| Screen | Images downloaded |
|---|---|
| Phone 360 at 3x | 88 KB |
| Phone 393 / 430 at 3x | 115 KB |
| Tablet 768 at 2x | 142 KB |
| Tablet 1024 at 2x | 378 KB |
| Laptop 1280 / 1440 | 153 KB |
| Desktop 1920 | 231 KB |
| Original files, for comparison | 2.0 MB |

To add or replace an image:

1. Drop the file into `images-original/`.
2. For a logo or graphic, name it `logo-…`, `mark-…` or `partner-…` and add its drawn height to `GRAPHIC_HEIGHT` in `scripts/optimize-images.mjs`.
3. Map its canvas upload id to the file name in `BLOB` in `src/main.tsx`.

## Notes for production

- Fonts are Inter and Inter Tight from Google Fonts, loaded in the helmet block. To self host them, replace that `<link>`.
- `index.html` holds the title, description and social preview tags. Change `og:image` to an absolute URL once the domain is live.
- The partner logos are the brands' own marks (the MyCover.ai logo comes from their official SDK package). Confirm the partners are happy with them before launch.

## Credits

- Wellness photo: Madison Lavern on Unsplash
- Icons: Lucide (https://lucide.dev)
- Fonts: Inter and Inter Tight (Google Fonts)
