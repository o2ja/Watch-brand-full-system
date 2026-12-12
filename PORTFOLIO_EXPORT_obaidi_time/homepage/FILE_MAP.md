# Homepage Source Files — Origin Map

Each extracted file and its original location in the project.

## Homepage Components

| Extracted File | Original Path | Type |
|---|---|---|
| `homepage/page.tsx` | `frontend/app/page.tsx` | Homepage entry (server component) |
| `homepage/layout.tsx` | `frontend/app/layout.tsx` | Root layout (fonts, chrome, Motion) |
| `homepage/template.tsx` | `frontend/app/template.tsx` | Page enter animation wrapper |
| `homepage/globals.css` | `frontend/app/globals.css` | Design tokens, component styles, keyframes |
| `homepage/hero-dial.tsx` | `frontend/components/hero-dial.tsx` | SVG clock hero (client component) |
| `homepage/wrist-stage.tsx` | `frontend/components/wrist-stage.tsx` | Watch carousel (client component) |
| `homepage/motion.tsx` | `frontend/components/motion.tsx` | Scroll choreography (client component) |
| `homepage/site-header.tsx` | `frontend/components/site-header.tsx` | Navigation header (client component) |
| `homepage/site-footer.tsx` | `frontend/components/site-footer.tsx` | Footer with wordmark (server component) |
| `homepage/primitives.tsx` | `frontend/components/primitives.tsx` | Arrow, DialMark, PhotoPlaceholder |
| `homepage/types.ts` | `frontend/lib/types.ts` | TypeScript type definitions |
| `homepage/api.ts` | `frontend/lib/api.ts` | API client + display helpers |

## Assets

| Extracted File | Original Path | License |
|---|---|---|
| `assets/editorial/movement-exposed.jpg` | `frontend/public/editorial/movement-exposed.jpg` | Unsplash License |
| `assets/editorial/movement-macro.jpg` | `frontend/public/editorial/movement-macro.jpg` | Unsplash License |
| `assets/editorial/movement-mono.jpg` | `frontend/public/editorial/movement-mono.jpg` | Unsplash License |
| `assets/editorial/CREDITS.md` | `frontend/public/editorial/CREDITS.md` | Attribution record |
| `assets/products/rolex-submariner-date-kermit.png` | `frontend/public/products/rolex-submariner-date-kermit.png` | Owner's product photo |
| `assets/products/bulgari-octo-ultranero.png` | `frontend/public/products/bulgari-octo-ultranero.png` | Owner's product photo |
| `assets/products/hublot-big-bang-unico.png` | `frontend/public/products/hublot-big-bang-unico.png` | Owner's product photo |
| `assets/products/franck-muller-vanguard-titanium-rose-gold.png` | `frontend/public/products/franck-muller-vanguard-titanium-rose-gold.png` | Owner's product photo |
| `assets/products/rolex-sea-dweller.png` | `frontend/public/products/rolex-sea-dweller.png` | Owner's product photo |
| `assets/products/rolex-datejust-ii.png` | `frontend/public/products/rolex-datejust-ii.png` | Owner's product photo |
| `assets/products/rolex-submariner.png` | `frontend/public/products/rolex-submariner.png` | Owner's product photo |
| `assets/products/breitling-chronomat-b01.png` | `frontend/public/products/breitling-chronomat-b01.png` | Owner's product photo |
| `assets/products/zenith-el-primero-chronograph-limited-edition.png` | `frontend/public/products/zenith-el-primero-chronograph-limited-edition.png` | Owner's product photo |

## Files NOT Extracted (Not Needed for Homepage)

| File | Reason |
|---|---|
| `components/collection.tsx` | Shop page only |
| `components/inquiry.tsx` | Dialog sheet, not part of homepage render |
| `components/product-gallery.tsx` | Product detail page only |
| `components/admin/*` | Admin dashboard |
| `lib/admin.ts` | Admin API client |
| `lib/admin-types.ts` | Admin types |
| `app/about/*` | About page |
| `app/shop/*` | Shop pages |
| `app/contact/*` | Contact page |
| `app/admin/*` | Admin dashboard |
| `public/watches/*` | Lead watch photos (used on detail pages, not homepage) |
| `public/cutouts/*` | Higher-res cutouts (not used on homepage) |
| `public/pieces/*` | Additional imagery (not used on homepage) |

## External Dependencies Not Extracted

| Dependency | How to Obtain |
|---|---|
| GSAP 3.15+ | `npm install gsap` or CDN |
| GSAP SplitText | GSAP Club subscription (or use CSS fallback) |
| Lenis | `npm install lenis` or omit |
| Bodoni Moda font | Google Fonts CDN |
| Jost font | Google Fonts CDN |
