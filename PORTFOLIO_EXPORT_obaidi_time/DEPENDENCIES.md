# Obaidi Time — Dependency Manifest

Complete dependency listing for reproducing the homepage in an isolated environment.

---

## Essential Frontend Dependencies

### NPM Packages

| Package | Version | Purpose | Required for Homepage? |
|---|---|---|---|
| `gsap` | ^3.15.0 | Animation engine (ScrollTrigger, SplitText, ticker) | **Yes** — core animations |
| `lenis` | ^1.3.26 | Smooth scrolling | Optional — nice-to-have |
| `react` | 19.2.8 | UI framework | **Yes** (or equivalent) |
| `react-dom` | 19.2.8 | React DOM renderer | **Yes** (or equivalent) |
| `next` | 16.3.5 | Framework (SSR, routing, Image component) | **No** — can replace with static HTML |
| `three` | ^0.186.0 | 3D library (Vanta dependency) | **No** — not used on homepage |
| `vanta` | ^0.5.24 | Background effects | **No** — not used on homepage |

### GSAP Plugins Required

| Plugin | Distribution | Purpose |
|---|---|---|
| `ScrollTrigger` | Free (included with gsap) | Scroll-linked animations |
| `SplitText` | **GSAP Club** (paid/licensed) | Text line splitting + masks |

> **Important**: `SplitText` is a GSAP Club plugin, not included in the free distribution. For the portfolio miniature, either:
> 1. Include it if you have a GSAP license
> 2. Replace with manual line-wrapping and CSS `.rise` animations
> 3. Use a free alternative like `splitting.js` (different API)

### CSS Dependencies

| Dependency | Source | Purpose |
|---|---|---|
| Tailwind CSS v4 | `@tailwindcss/postcss` | Utility classes |
| Lenis CSS | `lenis/dist/lenis.css` | Smooth scroll styles |

### Google Fonts

| Font | Weights | Styles | CSS Variable |
|---|---|---|---|
| Bodoni Moda | 400 | normal, italic | `--font-bodoni` |
| Jost | 300, 400, 500 | normal | `--font-jost` |

**Import URL** (for standalone use):
```html
<link href="https://fonts.googleapis.com/css2?family=Bodoni+Moda:ital,wght@0,400;1,400&family=Jost:wght@300;400;500&display=swap" rel="stylesheet">
```

---

## Optional Dependencies

| Package | Purpose | Alternative |
|---|---|---|
| `lenis` | Smooth scrolling | `scroll-behavior: smooth` in CSS |
| `three` | 3D (unused on homepage) | Omit entirely |
| `vanta` | Background effects (unused on homepage) | Omit entirely |
| `next/image` | Optimized images | Standard `<img>` tags |
| `next/link` | Client-side navigation | Standard `<a>` tags |
| `next/font/google` | Self-hosted fonts | Google Fonts `<link>` tag |

---

## Component Dependencies

### Homepage Page (`app/page.tsx`)

| Imports | Source | Replaceable? |
|---|---|---|
| `Image` | `next/image` | ✅ Use `<img>` |
| `Link` | `next/link` | ✅ Use `<a>` |
| `HeroDial` | `@/components/hero-dial` | ❌ Core component |
| `WristStage` | `@/components/wrist-stage` | ❌ Core component |
| `getCollection` | `@/lib/api` | ✅ Replace with mock data |
| `getHomepage` | `@/lib/api` | ✅ Replace with mock data |
| `getSiteSettings` | `@/lib/api` | ✅ Replace with mock data |
| `isSold` | `@/lib/api` | ✅ Inline the logic |
| `HomepageSection` | `@/lib/types` | ✅ TypeScript type only |

### HeroDial (`components/hero-dial.tsx`)

| Imports | Source | Replaceable? |
|---|---|---|
| `gsap` | `gsap` | ❌ Essential |
| `ScrollTrigger` | `gsap/ScrollTrigger` | ❌ Essential (for parallax) |
| `Link` | `next/link` | ✅ Use `<a>` |
| `useEffect`, `useRef` | `react` | ❌ Essential |

### WristStage (`components/wrist-stage.tsx`)

| Imports | Source | Replaceable? |
|---|---|---|
| `gsap` | `gsap` | ❌ Essential |
| `ScrollTrigger` | `gsap/ScrollTrigger` | ❌ Essential |
| `Image` | `next/image` | ✅ Use `<img>` |
| `Link` | `next/link` | ✅ Use `<a>` |
| `useEffect`, `useRef`, `useState` | `react` | ❌ Essential |
| `Arrow` | `@/components/primitives` | ❌ Required (SVG arrow) |
| `isSold`, `modelName`, `priceLabel` | `@/lib/api` | ✅ Inline the logic |
| `ProductSummary` | `@/lib/types` | ✅ TypeScript type only |

### Motion (`components/motion.tsx`)

| Imports | Source | Replaceable? |
|---|---|---|
| `gsap` | `gsap` | ❌ Essential |
| `ScrollTrigger` | `gsap/ScrollTrigger` | ❌ Essential |
| `SplitText` | `gsap/SplitText` | ⚠️ Club plugin |
| `Lenis` | `lenis` | ✅ Optional |
| `usePathname` | `next/navigation` | ✅ Not needed in static |
| `useEffect` | `react` | ❌ Essential |

### SiteHeader (`components/site-header.tsx`)

| Imports | Source | Replaceable? |
|---|---|---|
| `Link` | `next/link` | ✅ Use `<a>` |
| `usePathname` | `next/navigation` | ✅ Hardcode "/" |
| `useEffect`, `useId`, `useState` | `react` | ❌ Essential |
| `SocialLink` | `@/lib/types` | ✅ TypeScript type only |

### SiteFooter (`components/site-footer.tsx`)

| Imports | Source | Replaceable? |
|---|---|---|
| `Link` | `next/link` | ✅ Use `<a>` |
| `SiteSettings`, `SocialLink` | `@/lib/types` | ✅ TypeScript type only |

---

## External Services

| Service | Usage | Required for Preview? |
|---|---|---|
| Backend API (`localhost:8000`) | Product data, CMS content, settings | **No** — use mock data |
| Google Fonts CDN | Font loading | **Yes** — unless self-hosted |
| Instagram | Social link | **No** — hardcode URL |
| Stripe | Payments | **No** — not on homepage |

---

## Asset Requirements

### Homepage Images (Essential)

| Path | Format | Size | Purpose |
|---|---|---|---|
| `/editorial/movement-exposed.jpg` | JPEG | 286 KB | Brand story section image |
| `/editorial/movement-macro.jpg` | JPEG | 402 KB | "How buying works" parallax image |
| `/editorial/movement-mono.jpg` | JPEG | 405 KB | Closing section background |

### Watch Cutouts (For Wrist Stage)

| Path | Format | Size | Purpose |
|---|---|---|---|
| `/products/rolex-submariner-date-kermit.png` | PNG (transparent) | 611 KB | Wrist carousel watch |
| `/products/bulgari-octo-ultranero.png` | PNG (transparent) | 411 KB | Wrist carousel watch |
| `/products/hublot-big-bang-unico.png` | PNG (transparent) | 367 KB | Wrist carousel watch |
| `/products/franck-muller-vanguard-titanium-rose-gold.png` | PNG (transparent) | 473 KB | Wrist carousel watch |
| `/products/rolex-sea-dweller.png` | PNG (transparent) | 360 KB | Wrist carousel watch |
| `/products/rolex-datejust-ii.png` | PNG (transparent) | 151 KB | Wrist carousel watch |
| `/products/rolex-submariner.png` | PNG (transparent) | 430 KB | Wrist carousel watch |
| `/products/breitling-chronomat-b01.png` | PNG (transparent) | 497 KB | Wrist carousel watch |
| `/products/zenith-el-primero-chronograph-limited-edition.png` | PNG (transparent) | 447 KB | Wrist carousel watch |

### Image Licensing

All editorial photos: **Unsplash License** (free for commercial use, no attribution required).
All watch cutout photos in `/products/`: Owner's product photos.
See `CREDITS.md` files in each asset directory for full attribution.

---

## Environment Requirements

| Requirement | Details |
|---|---|
| Node.js | Latest LTS (for build tooling) |
| Browser | Chrome/Edge 105+, Firefox 110+, Safari 16.4+ (CSS `@property` support) |
| GSAP License | Free tier sufficient for ScrollTrigger; **SplitText requires Club** |
| Screen | Desktop 1024px+ preferred; responsive down to 375px |

---

## Integration Conflicts

| Potential Conflict | Description | Mitigation |
|---|---|---|
| CSS Custom Properties | Obaidi Time declares ~25 CSS variables at `:root` level | Scope inside a container class or iframe |
| Tailwind v4 | If portfolio uses a different Tailwind version | Isolate via iframe or extract to plain CSS |
| GSAP ScrollTrigger | May conflict with other GSAP instances | Only one ScrollTrigger instance globally |
| Lenis | Overrides native scroll behavior | Scope to the preview container or omit |
| Font variables | `--font-bodoni` and `--font-jost` are global | Namespace if needed |
| `@property --light` | Globally registered CSS property | No conflict if unique name retained |
| `.on-dark` class | Overrides color tokens | Ensure no parent has this class unintentionally |

---

*All versions and dependencies extracted from `package.json`, source imports, and `globals.css` on 2026-09-25.*
