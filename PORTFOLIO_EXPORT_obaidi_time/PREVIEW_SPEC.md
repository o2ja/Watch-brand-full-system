# Obaidi Time — Interactive Preview Specification

How to present the Obaidi Time homepage as a faithful miniature inside a 3D portfolio carousel.

---

## Recommended Approach: Scaled-Down Iframe with Live Reconstruction

### Strategy

**Render the original desktop layout at native viewport dimensions (1440×900), then visually scale it down** using CSS `transform: scale()` to fit the portfolio card dimensions.

This preserves:
- The exact desktop layout and proportions
- All CSS breakpoints firing at their intended widths
- Font sizes, spacing, and visual hierarchy
- Animation fidelity

### Why Not Responsive Breakpoints?

Forcing the layout into a narrow container (e.g., 400px wide) would trigger the mobile layout — a completely different visual experience. The desktop layout with its side-by-side hero (dial + copy), horizontal wrist band, and 12-column grid is the **signature presentation**. Scaling it down preserves the "boutique website" look at a glance.

---

## Implementation Options

### Option A: Isolated HTML Page in Iframe (Recommended)

Build a self-contained `obaidi-preview.html` that reconstructs the homepage without Next.js, and embed it in an iframe.

**Pros:**
- Complete CSS/JS isolation — no style conflicts with the 3D portfolio
- The homepage scrolls independently inside the iframe
- Mouse/hover interactions work naturally within the frame
- Can be developed and tested independently
- No CORS, no backend, no build step needed

**Cons:**
- Slightly heavier than inline HTML
- Cross-origin restrictions if served from a different domain (use same-origin or `srcdoc`)

**Iframe Embedding:**
```html
<div style="width: 400px; height: 260px; overflow: hidden; border-radius: 12px;">
  <iframe
    src="obaidi-preview.html"
    style="
      width: 1440px;
      height: 900px;
      transform: scale(0.278);
      transform-origin: top left;
      border: none;
      pointer-events: auto;
    "
    loading="lazy"
    title="Obaidi Time — Luxury Watch Platform"
  ></iframe>
</div>
```

Scale factor: `400 / 1440 = 0.278` (adjust to your card size).

### Option B: CSS Transform Scaling (No Iframe)

Render the homepage HTML inline and use `transform: scale()` to shrink it.

**Pros:**
- No iframe overhead
- Slightly faster initial paint

**Cons:**
- **CSS leaks both ways** — portfolio styles can affect the preview and vice versa
- Requires careful scoping with a unique container class or Shadow DOM
- Scroll handling is more complex (need to intercept and contain)

### Option C: Full Next.js Dev Server in Iframe

Run the actual `npm run dev` and iframe `localhost:3000`.

**Pros:**
- 100% accurate rendering
- Real CMS data if backend is running

**Cons:**
- Requires backend + frontend running
- Not portable or deployable
- Only works on the developer's machine

---

## Recommended: Option A — Detailed Spec

### File Structure
```
obaidi-preview.html      # Single self-contained file
obaidi-preview.css       # Or inline in <style>
assets/
  editorial/             # 3 homepage images
  products/              # 9 watch cutout PNGs
```

### HTML Structure
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=1440">
  <link href="https://fonts.googleapis.com/css2?family=Bodoni+Moda:ital,wght@0,400;1,400&family=Jost:wght@300;400;500&display=swap" rel="stylesheet">
  <script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/gsap.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/ScrollTrigger.min.js"></script>
  <style>/* Inline globals.css tokens + component styles */</style>
</head>
<body>
  <!-- Header -->
  <!-- Hero section with SVG dial -->
  <!-- Wrist stage with watch carousel -->
  <!-- Brand story section -->
  <!-- How buying works section -->
  <!-- Closing CTA section -->
  <!-- Footer -->
  <script>/* Inline JS for dial clock, wrist carousel, scroll animations */</script>
</body>
</html>
```

### What to Include

| Feature | Include? | Notes |
|---|---|---|
| SVG watch dial (real time) | ✅ Yes | Signature element |
| Sunburst light tracking | ✅ Yes | Works within iframe |
| Hero scroll parallax | ✅ Yes | Iframe scrolls independently |
| Wrist carousel | ✅ Yes | With 3-4 cutout images (lazy-load rest) |
| Drag/swipe on wrist | ✅ Yes | Pointer events work in iframe |
| Scroll choreography | ✅ Yes | data-reveal, data-parallax, data-draw |
| SplitText reveals | ⚠️ Simplified | Replace with CSS `.rise` animations |
| Smooth scrolling (Lenis) | ❌ Skip | Adds complexity, not visually essential |
| Navigation links | ✅ Visual only | Links go nowhere or `#` |
| Mobile menu | ❌ Skip | Desktop layout only |
| Footer wordmark SVG | ✅ Yes | Signature element |
| CTA buttons | ✅ Visual only | No real navigation |
| Editorial images | ✅ Yes | 3 images (compress further if needed) |
| Watch cutouts | ✅ Yes | Include 3-5 at minimum, lazy-load rest |

### What to Disable / Modify

| Feature | Action | Reason |
|---|---|---|
| API calls | ❌ Remove | No backend in portfolio |
| `next/image` | Replace with `<img>` | No Next.js |
| `next/link` | Replace with `<a href="#">` | No routing |
| React | ❌ Remove | Use vanilla JS for interactions |
| TypeScript | ❌ Remove | Plain JS in the preview |
| Inquiry form | ❌ Remove | Not functional |
| Admin dashboard | ❌ Remove | Not relevant |

---

## Internal Scrolling Spec

The miniature must scroll internally, revealing all homepage sections as the user scrolls within the iframe.

### Scroll Behavior
- The iframe has `overflow-y: auto` (or smooth via CSS)
- Native browser scrolling within the scaled content
- GSAP ScrollTrigger fires on the iframe's internal scroll position
- No Lenis needed — native scroll is sufficient at this scale

### Scroll Sections (in order)
1. **Hero** — Full viewport height (1 screen), dial + copy
2. **Wrist Stage** — ~60vh, draggable carousel
3. **Brand Story** — Text block + editorial image
4. **How Buying Works** — Steps list with parallax image + draw animation
5. **Closing CTA** — Dark section with background image overlay
6. **Footer** — Dark, wordmark SVG

### Estimated Total Height
At 1440px width: approximately 4500-5000px total content height.

---

## Performance Considerations

### Lazy Loading
- Load only the first 2-3 watch cutouts eagerly; lazy-load the rest
- Use `loading="lazy"` on editorial images below the fold
- The iframe itself should use `loading="lazy"` in the portfolio

### Asset Optimization
- Compress editorial JPEGs to 60-70% quality (sufficient at scaled-down size)
- Compress watch PNGs with `pngquant` or convert to WebP with alpha
- At 0.278 scale, a 1400px-wide image only renders at ~389px — resize to 800px max

### Animation Performance
- GSAP ScrollTrigger with `scrub` is GPU-accelerated (uses `transform`)
- The clock uses `gsap.ticker` (raf-synced) — lightweight
- Consider reducing animations in the iframe if the portfolio has its own 3D rendering overhead

### Total Bundle Estimate
| Asset | Size |
|---|---|
| HTML/CSS/JS | ~30 KB (minified) |
| GSAP + ScrollTrigger | ~100 KB (CDN, gzipped ~33 KB) |
| Editorial images (3) | ~200 KB (compressed) |
| Watch cutouts (5) | ~400 KB (compressed) |
| Google Fonts | ~50 KB (subset) |
| **Total** | **~780 KB** |

---

## Desktop/Mobile Support

### In the Portfolio
- **Desktop portfolio**: Show the scaled-down 1440px layout (primary presentation)
- **Mobile portfolio**: Either show a static screenshot/thumbnail or scale further with `transform: scale(0.18)` for a 260px-wide card

### Pointer Interactions Inside the Miniature
- At 0.278 scale, the iframe's internal coordinate system is 1440×3200+
- Browser handles pointer coordinate mapping automatically within iframes
- Drag on the wrist stage works natively
- Hover effects on buttons and links work natively
- The sunburst light tracking works natively

### Touch Considerations
- On touch devices, the iframe may capture scroll gestures
- Add `touch-action: pan-y` to the outer container to allow vertical scroll-through
- Or disable internal scrolling on mobile and show a static hero snapshot

---

## Fallback Strategy

If the interactive preview fails to load or takes too long:

1. **Loading state**: Show a placeholder with the Obaidi Time wordmark (SVG from footer) on a `#0d1522` background
2. **Static fallback**: Capture a screenshot of the homepage at 1440px width and display as an image
3. **Error state**: Show the wordmark + "Interactive preview unavailable"

---

## Integration with 3D Portfolio Carousel

### Mounting
- Create the iframe when the card becomes active/visible (not on page load)
- Destroy the iframe when the card leaves the viewport or is 2+ cards away

### Z-Index
- The iframe must sit on the card's face, behind any 3D transforms
- Use `will-change: transform` on the outer container for GPU compositing

### Texture Mapping (if using WebGL card)
- If the portfolio card is a 3D plane, you can render the iframe to a canvas and use it as a texture
- Use `html2canvas` or an offscreen canvas approach
- Update the texture on scroll/interaction for live updates

### Click-Through
- On click/tap of the portfolio card, navigate to the full Obaidi Time site or expand the preview to full screen

---

*Specification based on analysis of the Obaidi Time homepage architecture, viewport at 1440px, and standard 3D portfolio card dimensions.*
