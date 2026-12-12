# Obaidi Time — AI Handoff Document

Complete instructions for the AI building the 3D portfolio carousel to reproduce the Obaidi Time homepage as an interactive miniature.

---

## Project Overview

**Obaidi Time** is a luxury pre-owned watch commerce platform. The homepage is the showpiece:

1. A **full-viewport SVG clock dial** that shows the visitor's real local time, with a sunburst-finish background that tracks the mouse cursor
2. A **watch-on-wrist carousel** where transparent-background watch cutouts sit on a navy SVG wrist band, navigable by drag, arrows, or thumbnail rail
3. **Scroll-driven typography** — headlines split into lines that rise from masked containers as the visitor scrolls
4. A **considered luxury aesthetic** — navy-and-white palette, Bodoni Moda display type, long ease curves, deliberate negative space

The entire site runs on Next.js 16 + Tailwind v4 + GSAP + Lenis. For the portfolio miniature, **you do not need Next.js, Tailwind, React, Lenis, or a backend.** Build a self-contained vanilla HTML/CSS/JS page.

---

## Required Files

All source files are provided in `PORTFOLIO_EXPORT/homepage/`:

| File | Purpose | Use As |
|---|---|---|
| `page.tsx` | Homepage layout and section structure | **Reference** — translate to HTML |
| `hero-dial.tsx` | SVG clock face + sunburst + scroll parallax | **Port to vanilla JS** |
| `wrist-stage.tsx` | Watch carousel + drag/swipe + transitions | **Port to vanilla JS** |
| `motion.tsx` | Scroll animation engine (data attributes) | **Port to vanilla JS** |
| `site-header.tsx` | Navigation bar + auto-hide | **Port to vanilla JS** |
| `site-footer.tsx` | Footer with SVG wordmark | **Translate to HTML** |
| `primitives.tsx` | Arrow SVG component | **Copy SVG inline** |
| `globals.css` | Design tokens, component styles, animations | **Copy and adapt** |
| `layout.tsx` | Font loading + page structure | **Reference for fonts/structure** |
| `types.ts` | TypeScript types | **Reference for mock data shape** |
| `api.ts` | Display helpers (isSold, priceLabel, etc.) | **Inline the logic** |

### Assets in `PORTFOLIO_EXPORT/assets/`:

| Directory | Contents |
|---|---|
| `editorial/` | 3 editorial JPEGs used on the homepage |
| `products/` | 9 watch cutout PNGs (transparent background) |

---

## Homepage Reproduction — Section by Section

### 1. Header

- Fixed at top, `z-index: 40`
- Brand name "OBAIDI TIME" centered in Bodoni Moda, tracked uppercase
- Navigation: "Collection", "About" (left), "Contact" (right)
- Transparent initially → solid white with blur on scroll
- Hides on scroll-down, reappears on scroll-up
- No functional links needed — all `href="#"`

### 2. Hero Section (100vh)

**Left side (desktop)**: 
- `h1`: "Time, kept well" in Bodoni Moda, clamp(3.25rem → 8.5rem)
- Rise animation: Each word group rises from below with 130ms stagger delay
- Body text: fade-in after 1350ms
- Two CTAs: "Browse the collection" (solid navy pill) + "See them on the wrist" (underlined link)

**Right side (desktop)**:
- SVG clock dial, circular, aspect-square
- `.dial-face` CSS class with conic-gradient sunburst
- SVG elements: minute ticks, hour markers, brand name text, three hands
- Hands animate from zero to current time on load (wind-up effect, 2.6s)
- Second hand steps 8x/second (28,800 vph simulation)
- Mouse movement over section rotates `--light` CSS variable for sunburst reflection

**Scroll parallax**: Dial shrinks (0.82), rotates (-10°), moves down (18%) on scroll. Text fades up and out.

**Scroll cue**: Thin vertical line at bottom-center with pulsing animation.

**Background**: Subtle radial gradient `(60% 70% at 72% 45%, #e8edf5 0%, transparent 70%)`.

### 3. Wrist Stage Section

- Section heading: "On the wrist" (SplitText/rise reveal)
- Subtext: "Drag the watch along the wrist…"
- **SVG wrist band**: Custom path modeling a tapered forearm, navy gradient fill, radial sheen
- **Watch display**: Cutout PNG centered on the band, masked at top/bottom to simulate strap wrapping
- **Carousel**: GSAP transitions — outgoing watch slides off with rotation, incoming slides in
- **Drag**: Pointer-driven with 70px swipe threshold, elastic snap-back
- **Arrow buttons**: Circular, translucent, blur backdrop
- **Thumbnail rail**: Row of small watch cutouts, active has white background + underline
- **Info panel**: Brand name (italic maker class), model name, price/sold status, "View this watch" button

**Mock Data** (use this for the carousel):
```javascript
const WATCHES = [
  { id: 1, brand: "Rolex", model: 'Submariner Date "Kermit"', price: "$20,000", sold: false, cutout: "products/rolex-submariner-date-kermit.png" },
  { id: 2, brand: "Bulgari", model: "Octo Ultranero", price: "Price on request", sold: false, cutout: "products/bulgari-octo-ultranero.png" },
  { id: 3, brand: "Hublot", model: "Big Bang Unico", price: "$19,000", sold: true, cutout: "products/hublot-big-bang-unico.png" },
  { id: 4, brand: "Franck Muller", model: "Vanguard Titanium/Rose Gold", price: "$17,000", sold: true, cutout: "products/franck-muller-vanguard-titanium-rose-gold.png" },
  { id: 5, brand: "Rolex", model: "Sea-Dweller", price: "$12,000", sold: true, cutout: "products/rolex-sea-dweller.png" },
  { id: 6, brand: "Rolex", model: "Datejust II", price: "$11,000", sold: true, cutout: "products/rolex-datejust-ii.png" },
  { id: 7, brand: "Rolex", model: "Submariner", price: "$10,500", sold: true, cutout: "products/rolex-submariner.png" },
  { id: 8, brand: "Breitling", model: "Chronomat B01", price: "$8,000", sold: true, cutout: "products/breitling-chronomat-b01.png" },
  { id: 9, brand: "Zenith", model: "El Primero Chronograph LE", price: "$7,000", sold: true, cutout: "products/zenith-el-primero-chronograph-limited-edition.png" },
];
```

### 4. Brand Story Section

- Large display text: "Every watch here was bought carefully, is described honestly, and is offered to a small number of collectors at a time."
- "About the house" link (underlined, retracts on hover)
- Right side: Editorial image (`movement-exposed.jpg`) in 4:5 aspect frame with image-reveal animation

### 5. How Buying Works Section

- Top border line
- Left side: Parallax editorial image (`movement-macro.jpg`) in 4:5 frame, sticky on desktop
- Right side: Heading "Buying a watch, the considered way" (SplitText reveal)
- Ordered list with 3 steps:
  1. "Choose the piece"
  2. "Request it"  
  3. "Speak with the store"
- Vertical line connecting steps: static grey line + `data-draw` animated navy line
- "Browse the collection" CTA button

### 6. Closing CTA Section

- Dark section (`.on-dark`, `bg-surface-deep`)
- Background image (`movement-mono.jpg`) with `opacity-40` + parallax
- Left-to-right gradient overlay: `rgb(7 12 20 / 0.9)` → `rgb(7 12 20 / 0.2)`
- Heading: "Looking for a particular reference?"
- Body text + "Tell us what you are after" button (outline style)

### 7. Footer

- Dark background (`bg-surface-deep`, `.on-dark`)
- Left: Display text quote + "Make an inquiry" button
- Center: Navigation links
- Right: Contact info (use "info@obaiditime.com" placeholder)
- **SVG wordmark**: "OBAIDI TIME" stretched full width, `textLength="1000"`, faded clay color
- Bottom: Copyright line + "Condition stated, never implied."

---

## Design and Animation Preservation

### Critical Design Elements

1. **Color palette**: Navy (#0d1522, #1d3354) on white. No other accent colors.
2. **Fonts**: Bodoni Moda for display, Jost for body. Load from Google Fonts.
3. **Zero border-radius on cards** (`--radius-card: 0px`). Buttons are pills (`999px`).
4. **Long, soft transitions**: `--ease-luxury: cubic-bezier(0.22, 1, 0.36, 1)`. Everything decelerates slowly.
5. **Negative space**: Generous `clamp()` padding. Let things breathe.

### Critical Animations (Must Have)

1. ✅ SVG clock with real-time hands
2. ✅ Sunburst light tracking on mouse move
3. ✅ Hero text rise animation
4. ✅ Wrist carousel slide transitions
5. ✅ Watch drag/swipe interaction
6. ✅ Scroll-triggered text reveals (can simplify from SplitText to CSS `.rise`)
7. ✅ Button hover fill effect (CSS-only)
8. ✅ Link underline animations (CSS-only)

### Nice-to-Have Animations

- ⚡ Parallax image drift
- ⚡ Vertical rule draw animation
- ⚡ Image reveal with zoom settle
- ⚡ Header auto-hide on scroll
- ⚡ Page enter fade

---

## CSS Isolation

### If Using Iframe (Recommended)
The iframe provides complete isolation. No additional scoping needed.

### If Inline
Wrap all Obaidi Time HTML in a container:
```html
<div class="obaidi-preview" style="all: initial;">
  <!-- Homepage content -->
</div>
```

Prefix all CSS selectors:
```css
.obaidi-preview { /* root styles */ }
.obaidi-preview .btn { /* button styles */ }
.obaidi-preview h1 { /* heading styles */ }
```

Or use Shadow DOM for true isolation.

---

## Miniature Scrolling

The preview must scroll internally to show all homepage sections.

### Implementation
```css
/* Outer container (visible on the portfolio card) */
.preview-frame {
  width: 400px;     /* Card width */
  height: 260px;    /* Card height */
  overflow: hidden;
  border-radius: 12px;
}

/* Iframe rendered at full desktop size */
.preview-frame iframe {
  width: 1440px;
  height: 900px;
  transform: scale(0.278);  /* 400 / 1440 */
  transform-origin: top left;
  border: none;
}
```

The user can scroll within the iframe by scrolling/dragging inside the miniature. GSAP ScrollTrigger inside the iframe fires on the iframe's scroll position.

---

## Mouse and Hover Interactions

All pointer events work natively inside an iframe, even when scaled:

- **Sunburst tracking**: `pointermove` coordinates are relative to the iframe's internal viewport — works correctly at any scale
- **Wrist drag**: `pointerdown/move/up` with `setPointerCapture` — works in iframe
- **Button hovers**: CSS `:hover` states work in iframe
- **Link underlines**: CSS transitions work in iframe
- **Arrow clicks**: Standard click events

### Known limitation
At very small scales (< 0.2), hover targets become tiny. The 0.278 scale should be fine for desktop use. On mobile portfolios, consider disabling hover interactions and showing the static default state.

---

## Loading and Fallbacks

### Loading Sequence
1. Show placeholder: Obaidi Time wordmark on `#0d1522` background
2. Load the iframe with `loading="lazy"`
3. On iframe `load` event, fade in the iframe and fade out the placeholder
4. If iframe fails after 8 seconds, show static screenshot fallback

### Placeholder HTML
```html
<div class="obaidi-placeholder" style="background: #0d1522; display: flex; align-items: center; justify-content: center; width: 100%; height: 100%;">
  <svg viewBox="0 0 1000 118" style="width: 60%; color: rgba(185, 199, 222, 0.3);">
    <text x="0" y="108" textLength="1000" lengthAdjust="spacing" fill="currentColor"
          style="font-family: 'Bodoni Moda', serif; font-size: 124px;">
      OBAIDI TIME
    </text>
  </svg>
</div>
```

---

## Disabled Features

These features must NOT be functional in the portfolio preview:

| Feature | Reason | Visual Treatment |
|---|---|---|
| API calls | No backend | Use hardcoded mock data |
| Form submissions | No backend | Buttons are visual only |
| Navigation routing | No pages | Links go to `#` |
| Inquiry dialog | Complex, not homepage | Remove entirely |
| Admin dashboard | Irrelevant | Remove entirely |
| Cart/checkout | Doesn't exist in production either | N/A |
| Payment processing | No Stripe | N/A |
| Lenis smooth scroll | Adds complexity | Use native scroll |

---

## Testing Checklist

### Visual Fidelity
- [ ] Fonts load correctly (Bodoni Moda + Jost)
- [ ] Color palette matches (#0d1522 navy, #ffffff white, #1d3354 accent)
- [ ] Hero layout: text left, dial right on desktop
- [ ] Dial is circular with sunburst gradient
- [ ] Clock shows correct current time
- [ ] Wrist band is navy with gradient and sheen
- [ ] Watch cutouts have transparent backgrounds (no white box)
- [ ] Footer wordmark stretches full width
- [ ] Dark sections (.on-dark) have correct inverted colors
- [ ] Buttons are pill-shaped with fill-up hover effect

### Interactions
- [ ] Clock second hand ticks (not smooth, steps 8x/sec)
- [ ] Mouse over hero rotates the sunburst light
- [ ] Wrist carousel responds to arrow clicks
- [ ] Wrist carousel responds to drag/swipe
- [ ] Thumbnail rail highlights active watch
- [ ] Watch info panel updates on carousel change
- [ ] Button hover shows fill animation
- [ ] Link underlines animate on hover

### Scrolling
- [ ] Preview scrolls internally
- [ ] All 6 homepage sections are reachable by scrolling
- [ ] Text reveals fire when sections enter viewport
- [ ] Image reveals fire when sections enter viewport
- [ ] Parallax images drift on scroll (if implemented)

### Performance
- [ ] First paint under 2 seconds
- [ ] Total assets under 1 MB
- [ ] No console errors
- [ ] No CORS errors
- [ ] Animations run at 60fps on target hardware

### Integration
- [ ] Preview renders correctly inside portfolio card
- [ ] CSS does not leak into or from the portfolio
- [ ] Portfolio 3D animations are not affected
- [ ] Preview can be mounted/unmounted without memory leaks
- [ ] Lazy loading works (iframe not loaded until card is near viewport)

---

## Quick Reference: Key Values

| Property | Value |
|---|---|
| Brand name | "OBAIDI TIME" (uppercase in header/footer) |
| Display font | Bodoni Moda (Google Fonts) |
| Body font | Jost (Google Fonts) |
| Primary color | `#0d1522` (ink/dark navy) |
| Accent color | `#1d3354` (blued-steel navy) |
| Background | `#ffffff` (white) |
| Dark background | `#0d1522` |
| Hero title | "Time, kept well" |
| Hero body | "A private collection of fine pre-owned watches, selected one piece at a time." |
| Primary easing | `cubic-bezier(0.22, 1, 0.36, 1)` |
| Desktop viewport | 1440px |
| Scale factor | 0.278 (for 400px card) |
| GSAP CDN | `https://cdn.jsdelivr.net/npm/gsap@3/dist/gsap.min.js` |
| ScrollTrigger CDN | `https://cdn.jsdelivr.net/npm/gsap@3/dist/ScrollTrigger.min.js` |

---

*This handoff document was generated on 2026-09-25 from direct analysis of the Obaidi Time source code. All code references point to files in `PORTFOLIO_EXPORT/homepage/`. All assets are in `PORTFOLIO_EXPORT/assets/`.*
