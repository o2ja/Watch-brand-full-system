# Obaidi Time — Homepage Interactions Analysis

Every meaningful interaction on the homepage, documented for isolated reproduction.

---

## 1. Hero Dial — Real-Time Clock

### Trigger
Automatic on page load.

### Behavior
SVG clock face displays the visitor's local time. The second hand steps 8 times per second (simulating a 28,800 vph mechanical movement). Hour and minute hands update continuously via `gsap.ticker`.

### Components
- `HeroDial` (`components/hero-dial.tsx`)

### Animation
- **Wind-up entrance**: Dial scales in from 0.86 with -12° rotation and fades from invisible. Simultaneously, a `wind.progress` value animates from 0 to 1, causing the hands to "wind" into their correct positions (minute hand makes an extra 360° turn). Duration: 2.6s, `expo.inOut` easing.
- **Tick loop**: `gsap.ticker.add(render)` calls `liveAngles()` every frame, computing hand rotations from `Date()`.

### Dependencies
- `gsap` (core + ScrollTrigger)
- `gsap.ticker` for frame-sync

### Backend Requirements
None — uses `new Date()`.

### Isolated Preview Implementation
**Standalone**: Copy the SVG markup and the `liveAngles()` function. Add a requestAnimationFrame loop or use GSAP ticker. No backend needed.

---

## 2. Sunburst Light Tracking

### Trigger
`onPointerMove` (mouse only, not touch) over the hero section.

### Behavior
The dial's conic gradient rotates so the "light reflection" follows the mouse cursor's angle relative to the dial center, mimicking how a real sunburst dial catches light as the wrist turns.

### Components
- `HeroDial` — `tilt()` function

### Animation
CSS custom property `--light` (registered via `@property` as `<angle>`) is set directly to the computed angle. The CSS `transition: --light 1.4s var(--ease-luxury)` handles smooth interpolation.

### Dependencies
- CSS `@property` support (all modern browsers)
- No animation library needed for this part

### Backend Requirements
None.

### Isolated Preview Implementation
**Standalone**: Include the `.dial-face` CSS class with the `@property --light` rule. Attach a `pointermove` listener that computes `Math.atan2` from the cursor to the center and sets the CSS variable. Works fully independently.

---

## 3. Hero Scroll Parallax

### Trigger
Scroll position between the hero `top` and `bottom top`.

### Behavior
As the user scrolls past the hero:
- The dial moves down (yPercent: 18), shrinks (scale: 0.82), and tilts (rotate: -10°)
- The hero text fades out and moves up (yPercent: -30, autoAlpha: 0)

### Components
- `HeroDial` — GSAP ScrollTrigger timelines

### Animation
GSAP `scrollTrigger` with `scrub: true` (scroll-linked, no playback).

### Dependencies
- `gsap` + `ScrollTrigger`

### Backend Requirements
None.

### Isolated Preview Implementation
**Requires GSAP ScrollTrigger**: Set up a scrollable container. Wire the same `gsap.to()` calls with `scrollTrigger`. If the miniature preview doesn't scroll, this effect can be omitted or simulated with a short auto-playing timeline.

---

## 4. Scroll Cue Indicator

### Trigger
Automatic, CSS-only.

### Behavior
A thin vertical line at the hero's bottom with a small bar that continuously animates downward, hinting at scrollability.

### Components
- Inline in `HeroDial` render output

### Animation
```css
@keyframes scroll-cue {
  from { transform: translateY(-100%); }
  to { transform: translateY(200%); }
}
```
Duration: 2.4s, `--ease-glide`, infinite loop.

### Dependencies
None — pure CSS.

### Backend Requirements
None.

### Isolated Preview Implementation
**Standalone**: Copy the HTML structure (a `div` with `overflow-hidden` and a `span` with the animation class). Pure CSS, zero dependencies.

---

## 5. SplitText Line Reveal

### Trigger
Element with `[data-split]` enters viewport at `top 88%`.

### Behavior
GSAP's `SplitText` divides the text into lines, wraps each in a masked container, then animates each line rising from below with stagger.

### Components
- `Motion` (`components/motion.tsx`)

### Animation
- `SplitText.create(el, { type: "lines", mask: "lines", autoSplit: true })`
- `gsap.from(lines, { yPercent: 115, duration: 1.3, ease: "expo.out", stagger: 0.1 })`
- Fires once per element.

### Dependencies
- `gsap` + `SplitText` (GSAP Club plugin) + `ScrollTrigger`

### Backend Requirements
None.

### Isolated Preview Implementation
**Requires GSAP SplitText**: This is a GSAP Club plugin (requires license for production). For isolated preview, either include SplitText or replace with a simpler CSS `.rise` animation using manually-wrapped lines.

---

## 6. Data-Reveal Fade Up

### Trigger
Element with `[data-reveal]` (not `[data-reveal="image"]`) enters viewport at `top 88%`.

### Behavior
Element fades in and translates up 16px.

### Components
- `Motion` (`components/motion.tsx`)

### Animation
`gsap.from(el, { y: 16, autoAlpha: 0, duration: 1.1, ease: "power2.out" })` — fires once.

### Dependencies
- `gsap` + `ScrollTrigger`

### Backend Requirements
None.

### Isolated Preview Implementation
**Standalone with GSAP**: Simple IntersectionObserver + CSS transform can substitute if GSAP is unavailable.

---

## 7. Image Reveal with Zoom Settle

### Trigger
Element with `[data-reveal="image"]` enters viewport at `top 88%`.

### Behavior
The frame fades in over 1.2s; the `img` inside scales down from 1.08 to 1.0 over 1.8s.

### Components
- `Motion` (`components/motion.tsx`)

### Animation
GSAP timeline:
1. `gsap.from(el, { autoAlpha: 0, duration: 1.2, ease: "power2.out" })`
2. `gsap.from(img, { scale: 1.08, duration: 1.8, ease: "power3.out" })` at time 0

### Dependencies
- `gsap` + `ScrollTrigger`

### Backend Requirements
None.

### Isolated Preview Implementation
**Standalone with GSAP**: Or use CSS keyframes with IntersectionObserver.

---

## 8. Parallax Image Drift

### Trigger
Element with `[data-parallax]` scrolls through the viewport.

### Behavior
Image drifts from -9% to +9% vertically against the scroll direction. The image must have `scale-125` to prevent gaps at the edges.

### Components
- `Motion` (`components/motion.tsx`)

### Animation
`gsap.fromTo(el, { yPercent: -9 }, { yPercent: 9, scrub: true })` between parent `top bottom` and `bottom top`.

### Dependencies
- `gsap` + `ScrollTrigger`

### Backend Requirements
None.

### Isolated Preview Implementation
**Requires scrolling + GSAP**: Can be simulated with CSS transforms or omitted in miniature.

---

## 9. Data-Draw Rule Animation

### Trigger
Parent of element with `[data-draw]` scrolls into viewport at `top 70%`.

### Behavior
A vertical line draws downward as the parent section scrolls through the viewport.

### Components
- `Motion` (`components/motion.tsx`)
- Used in the "buying steps" ordered list

### Animation
`gsap.fromTo(el, { scaleY: 0 }, { scaleY: 1, transformOrigin: "top", scrub: true })` between `top 70%` and `bottom 60%`.

### Dependencies
- `gsap` + `ScrollTrigger`

### Backend Requirements
None.

### Isolated Preview Implementation
**Requires scrolling + GSAP**: Can be substituted with a CSS animation on scroll or made always-visible in miniature.

---

## 10. Wrist Stage — Watch Carousel

### Trigger
- Click prev/next arrows
- Drag/swipe on the stage area
- Click thumbnail in the rail
- Arrow keys when focused

### Behavior
The current watch slides off along the wrist axis (with rotation and scale) while the incoming watch slides in from the opposite side. The wrist band's radial gradient sheen shifts to simulate a light change.

### Components
- `WristStage` (`components/wrist-stage.tsx`)
- `Arrow` from `primitives.tsx`

### Animation
**Slide out**: `gsap.to(outgoing, { xPercent: -120*dir, rotate: -10*dir, scale: 0.9, autoAlpha: 0, duration: 0.8, ease: "power3.in" })`

**Slide in**: `gsap.fromTo(incoming, { xPercent: 120*dir, rotate: 10*dir, scale: 0.9, autoAlpha: 0 }, { xPercent: 0, rotate: 0, scale: 1, autoAlpha: 1, duration: 1.1, delay: 0.35, ease: "expo.out" })`

**Drag**: Live `gsap.set()` with 0.8 damping factor, elastic snap-back if under swipe threshold.

**Sheen**: `gsap.to(sheenRef, { attr: { cx: ... }, duration: 1.4 })`.

### Dependencies
- `gsap`
- Watch cutout images (PNGs with transparent backgrounds)
- Product data (brand, model, price, slug, availability)

### Backend Requirements
**Product data needed**: The carousel needs `products` with `cutout_url`, `brand`, `name`, `pricing`, `slug`, `availability`. For isolated preview, provide mock product data with local image paths.

### Isolated Preview Implementation
**Partially standalone**: Supply static watch cutout images and mock data. Preserve the SVG wrist band, watch positioning, and GSAP transitions. Replace `next/image` with `<img>`. Replace `next/link` with `<a>`. The drag interaction is fully client-side and works independently.

---

## 11. Wrist Stage — Entry Animation

### Trigger
Section enters viewport at `top 85%` (scroll-linked, scrub to `top 15%`).

### Behavior
The wrist band scales in from 0.15x width with fade. The watches container drops in from above with rotation and scale.

### Components
- `WristStage` (`components/wrist-stage.tsx`)

### Animation
GSAP ScrollTrigger timeline:
1. Band: `from({ scaleX: 0.15, autoAlpha: 0, ease: "power2.out" })`
2. Watches: `from({ yPercent: -45, rotate: 16, scale: 1.25, autoAlpha: 0, ease: "power3.out" })` at 0.15

### Dependencies
- `gsap` + `ScrollTrigger`

### Isolated Preview Implementation
**Requires scrolling + GSAP**: In a non-scrolling miniature, trigger immediately on load instead.

---

## 12. Button Hover Fill Effect

### Trigger
Mouse hover on `.btn` elements.

### Behavior
A `::before` pseudo-element wipes up from the bottom, filling the button with a secondary color.

### Components
- CSS-only (`.btn::before` in `globals.css`)

### Animation
```css
.btn::before { transform: scaleY(0); transform-origin: bottom; transition: transform 600ms var(--ease-luxury); }
.btn:hover::before { transform: scaleY(1); }
```

### Dependencies
None — pure CSS.

### Isolated Preview Implementation
**Standalone**: Copy the `.btn` CSS classes. Works with zero JavaScript.

---

## 13. Link Underline Animations

### Trigger
Hover/focus on `.link-line` and `.link-under` elements.

### Behavior
- `.link-line`: Underline draws in from 0% to 100% width on hover
- `.link-under`: Underline retracts from 100% to 0% on hover

### Components
- CSS-only (`globals.css`)

### Animation
`background-size` transition over 700ms with `--ease-luxury`.

### Dependencies
None — pure CSS.

### Isolated Preview Implementation
**Standalone**: Pure CSS, zero dependencies.

---

## 14. Header Auto-Hide

### Trigger
Scroll position tracking via `scroll` event listener.

### Behavior
- Scrolled > 24px: Header gains solid background (`bg-canvas/85`) + blur
- Scrolled > 240px AND scrolling down: Header slides up out of view
- Scrolling up at any point: Header returns
- Menu open: Header always visible

### Components
- `SiteHeader` (`components/site-header.tsx`)

### Animation
CSS transition: `transition-[transform,background-color,color,border-color] duration-700 ease-[var(--ease-luxury)]`, with `translateY(-100%)` when hidden.

### Dependencies
None (vanilla JS + CSS).

### Isolated Preview Implementation
**Standalone**: Attach a scroll listener that sets `scrolled` and `hidden` states. Apply CSS classes accordingly. For a non-scrolling miniature, show the transparent state.

---

## 15. Mobile Menu

### Trigger
Hamburger button click (visible below `md:` / 768px).

### Behavior
Full-screen overlay with staggered text animation. Navigation items use the `.rise` CSS animation with increasing `--delay` values.

### Components
- `SiteHeader` (`components/site-header.tsx`)

### Animation
- Hamburger → X: CSS rotation of two `span` elements (500ms transition)
- Menu: `opacity` + `visibility` transition (500ms)
- Menu items: `.rise` animation with 70ms staggered delays

### Dependencies
None — CSS transitions + React state.

### Isolated Preview Implementation
**Standalone**: For portfolio miniature, likely not needed as desktop view would be rendered. If needed, implement the state toggle and CSS transitions.

---

## 16. Smooth Scrolling (Lenis)

### Trigger
All scroll interactions.

### Behavior
Overrides native scroll with smooth, momentum-based scrolling. Integrates with GSAP ScrollTrigger via `lenis.on("scroll", ScrollTrigger.update)`.

### Components
- `Motion` (`components/motion.tsx`)

### Dependencies
- `lenis` package
- `gsap.ticker` for frame sync

### Isolated Preview Implementation
**Optional**: For miniature preview, Lenis smooth scrolling is nice-to-have but not required. Native CSS `scroll-behavior: smooth` can substitute. If the miniature has internal scrolling, consider including it for fidelity.

---

## 17. Page Enter Transition

### Trigger
Every route navigation (template re-mount).

### Behavior
Page content fades in from opacity 0 over 900ms.

### Components
- `template.tsx`

### Animation
```css
@keyframes page-in { from { opacity: 0; } to { opacity: 1; } }
.page-enter { animation: page-in 900ms var(--ease-luxury) both; }
```

### Dependencies
None — CSS-only.

### Isolated Preview Implementation
**Standalone**: Apply the animation on load. Pure CSS.

---

## Summary: Standalone vs. Backend-Dependent Interactions

| Interaction | Standalone? | Notes |
|---|---|---|
| Real-time clock | ✅ Yes | Uses `Date()` only |
| Sunburst light tracking | ✅ Yes | CSS `@property` + `pointermove` |
| Scroll parallax | ✅ Yes | GSAP + ScrollTrigger |
| Scroll cue | ✅ Yes | Pure CSS |
| SplitText reveal | ⚠️ Partial | Needs GSAP SplitText (Club plugin) |
| Data-reveal fade | ✅ Yes | GSAP + ScrollTrigger |
| Image reveal + zoom | ✅ Yes | GSAP + ScrollTrigger |
| Parallax drift | ✅ Yes | GSAP + ScrollTrigger |
| Data-draw rule | ✅ Yes | GSAP + ScrollTrigger |
| Wrist carousel | ⚠️ Partial | Needs mock product data + cutout images |
| Wrist entry animation | ✅ Yes | GSAP + ScrollTrigger |
| Button fill | ✅ Yes | Pure CSS |
| Link underlines | ✅ Yes | Pure CSS |
| Header auto-hide | ✅ Yes | Vanilla JS + CSS |
| Mobile menu | ✅ Yes | React state + CSS |
| Smooth scroll | ✅ Yes | Lenis (optional) |
| Page enter | ✅ Yes | Pure CSS |

---

*All interaction details extracted from source code analysis of `hero-dial.tsx`, `wrist-stage.tsx`, `motion.tsx`, `site-header.tsx`, and `globals.css`.*
