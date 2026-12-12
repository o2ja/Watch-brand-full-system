# Obaidi Time — Design System

Extracted from the actual source code (`globals.css`, component files, and `layout.tsx`).

---

## Color Palette

### Light Mode (Default)

| Token | Hex | Usage |
|---|---|---|
| `--color-canvas` | `#ffffff` | Page background |
| `--color-surface` | `#ffffff` | Card/panel background |
| `--color-surface-muted` | `#f4f5f8` | Subtle backgrounds, product card gradients |
| `--color-sand` | `#e7eaf0` | Text selection background |
| `--color-clay` | `#1d3354` | Primary accent — blued-steel navy |
| `--color-bark` | `#0d1b33` | Darkest navy, button primary fill |
| `--color-gold` | `#1d3354` | Alias for clay (named gold but is navy) |
| `--color-surface-deep` | `#0d1522` | Deepest background (footer, dark sections) |
| `--color-ink` | `#0d1522` | Primary text color |
| `--color-ink-muted` | `#4b5568` | Secondary text |
| `--color-ink-subtle` | `#697386` | Tertiary text, labels |
| `--color-ink-inverse` | `#ffffff` | Text on dark backgrounds |
| `--color-line` | `#e6e8ee` | Borders, dividers |
| `--color-line-strong` | `#cdd3dd` | Stronger borders |
| `--color-danger` | `#b42318` | Error states |
| `--color-success` | `#2e6b3f` | Availability dot |

### Dark Mode (`.on-dark` class)

| Token | Hex | Usage |
|---|---|---|
| `--color-canvas` | `#0d1522` | Dark section background |
| `--color-surface` | `#13203a` | Panels within dark sections |
| `--color-surface-muted` | `#16243d` | Subtle dark backgrounds |
| `--color-clay` | `#b9c7de` | Accent in dark context |
| `--color-bark` | `#ffffff` | White on dark |
| `--color-ink` | `#f3f5f9` | Text on dark |
| `--color-ink-muted` | `#b8c1d1` | Secondary text on dark |
| `--color-ink-subtle` | `#8f9bb0` | Tertiary text on dark |
| `--color-ink-inverse` | `#0d1522` | Dark text on light elements |
| `--color-line` | `rgb(255 255 255 / 0.12)` | Subtle borders |
| `--color-line-strong` | `rgb(255 255 255 / 0.28)` | Stronger borders |

> **Note**: The site does NOT use a `dark:` Tailwind mode. Dark sections use the `.on-dark` class which re-declares CSS custom properties, making all child components automatically adapt.

---

## Typography

### Font Families

| Variable | Stack | Weight | Style |
|---|---|---|---|
| `--font-display` | `Bodoni Moda`, `Didot`, `Bodoni 72`, serif | 400 | normal, italic |
| `--font-sans` | `Jost`, `Futura`, system-ui, sans-serif | 300, 400, 500 | normal |

### Type Scale

| Element | Size | Line Height | Tracking |
|---|---|---|---|
| Hero `h1` | `clamp(3.25rem, 1.4rem + 6.6vw, 8.5rem)` | 0.98 | -0.035em |
| Section `h2` (large) | `clamp(2.75rem, 1.4rem + 5vw, 6.5rem)` | 0.96 | -0.025em |
| Section `h2` (medium) | `clamp(2.25rem, 1.5rem + 3vw, 4.25rem)` | 1.02 | — |
| Brand story text | `clamp(1.9rem, 1.2rem + 2.4vw, 3.4rem)` | 1.12 | -0.01em |
| Body text | `1.075rem` | relaxed (~1.625) | — |
| Eyebrow | `0.8125rem` | — | 0.01em |
| Nav links | `0.9375rem` | — | — |
| Buttons | `0.9375rem` | — | 0.02em |

### Special Type Styles

| Class | Font | Style | Purpose |
|---|---|---|---|
| `.eyebrow` | Sans | Regular, subtle color | Section labels |
| `.maker` | Display | Italic, clay color, 1.05rem | Brand/maker names |
| `.figures` | Inherited | `tabular-nums lining-nums` | Prices, counters |

---

## Spacing System

| Token | Value | Usage |
|---|---|---|
| `--spacing-section` | `clamp(5rem, 3.5rem + 7vw, 10rem)` | Major section padding |
| `--spacing-section-sm` | `clamp(3.5rem, 2.5rem + 4vw, 6rem)` | Smaller section padding |
| `--spacing-gutter` | `clamp(1.25rem, 0.5rem + 3.2vw, 3.5rem)` | Page horizontal padding |

### Shell (Max Width Container)
- `max-width: 92rem` (1472px)
- `padding-inline: var(--spacing-gutter)`
- `margin-inline: auto`

---

## Layout Dimensions

### Header
- Height: `h-16` (mobile) / `h-20` (desktop, `sm:` breakpoint)
- Position: `fixed`, `z-40`
- Background: transparent → `bg-canvas/85` + `backdrop-blur-lg` on scroll

### Hero Section
- Min height: `100svh`
- Dial size: `min(78vw, 26rem)` mobile / `min(40vw, 36rem)` desktop
- Grid: 12-column, 50/50 split on `lg:`

### Wrist Stage
- Section height: `clamp(24rem, 62svh, 40rem)`
- Band height: 56% of stage
- Watch aspect: `3/5`, height `72%` of stage

### Content Sections
- Grid: 12-column on `lg:`
- Image aspect: `4/5`
- Closing section: `min-h-[80svh]`

### Footer
- Background: `bg-surface-deep` with `.on-dark`
- Wordmark SVG: viewBox `0 0 1000 118`, full width stretch

---

## Border Radii

| Token/Usage | Value |
|---|---|
| `--radius-card` | `0px` (square cards) |
| Buttons | `999px` (pill shape) |
| Watch thumbnails | `rounded-md` (6px) |
| Product cards | `rounded-lg` (8px) |
| Stage navigation buttons | `rounded-full` |

---

## Shadows

| Element | Shadow |
|---|---|
| Dial face | `inset 0 0 0 1px rgb(237 228 211 / 0.08), inset 0 2rem 4rem rgb(0 0 0 / 0.35), 0 3rem 8rem rgb(0 0 0 / 0.55)` |
| Wrist band | `drop-shadow(0 1.75rem 1.5rem rgb(13 21 34 / 0.32))` |
| Watch on wrist | `drop-shadow(0 1.25rem 1.1rem rgb(0 0 0 / 0.4))` |
| Product card hover | `0 1.25rem 2.5rem -1.25rem rgb(13 21 34 / 0.25)` |
| Watch cutout (collection) | `drop-shadow(0 0.9rem 0.9rem rgb(13 21 34 / 0.18))` |

---

## Backgrounds and Gradients

### Hero
- Radial gradient overlay: `radial-gradient(60% 70% at 72% 45%, #e8edf5 0%, transparent 70%)`

### Dial Face (`.dial-face`)
```css
background:
  conic-gradient(from var(--light), transparent 0deg, rgb(255 255 255 / 0.13) 35deg, transparent 85deg, transparent 180deg, rgb(237 228 211 / 0.1) 215deg, transparent 265deg),
  repeating-conic-gradient(rgb(255 255 255 / 0.025) 0deg 0.6deg, transparent 0.6deg 1.2deg),
  radial-gradient(circle, #1d3354 0%, #13233c 55%, #0a1322 100%);
```

### Wrist Band Gradient
```
#050a14 → #13243f → #27446f → #1d3354 → #0e1b33 → #050a14
```

### Closing Section Overlay
```css
linear-gradient(to right, rgb(7 12 20 / 0.9), rgb(7 12 20 / 0.2))
```

### Product Card Background
```css
radial-gradient(75% 60% at 50% 45%, #ffffff 0%, var(--color-surface-muted) 100%)
```

---

## Animation Timing

### Easing Functions

| Token | Value | Usage |
|---|---|---|
| `--ease-luxury` | `cubic-bezier(0.22, 1, 0.36, 1)` | Primary easing — long deceleration |
| `--ease-glide` | `cubic-bezier(0.65, 0, 0.35, 1)` | Symmetric ease-in-out |

### Durations

| Token | Value | Usage |
|---|---|---|
| `--duration-slow` | `1100ms` | (defined but used less than custom durations) |
| `--duration-base` | `450ms` | Button/field transitions |
| Rise-in animation | `1200ms` | Text line rise |
| Fade-in animation | `1200ms` | Element fade up |
| Page-in animation | `900ms` | Route transition |
| SplitText reveal | `1300ms` | `expo.out` per line, 100ms stagger |
| Data-reveal fade | `1100ms` | `power2.out` |
| Image reveal | `1200ms` frame, `1800ms` zoom | `power2.out` + `power3.out` |
| Wrist watch slide out | `800ms` | `power3.in` |
| Wrist watch slide in | `1100ms` | `expo.out`, 350ms delay |
| Dial wind-up | `2600ms` | `expo.inOut` |
| Dial scale entrance | `2000ms` | `expo.out` |
| Button fill wipe | `600ms` | `--ease-luxury` |
| Link underline draw | `700ms` | `--ease-luxury` |
| Header transition | `700ms` | `--ease-luxury` |
| Scroll cue pulse | `2400ms` | `--ease-glide`, infinite |

---

## Responsive Breakpoints

Tailwind v4 default breakpoints used:

| Prefix | Min Width |
|---|---|
| `sm:` | 640px |
| `md:` | 768px |
| `lg:` | 1024px |
| `xl:` | 1280px |

### Key Breakpoint Behaviors
- **Mobile (< 768px)**: Hamburger menu, stacked hero, smaller dial
- **Tablet (768-1023px)**: Hidden mobile menu, scroll cue visible
- **Desktop (≥ 1024px)**: Full nav, side-by-side hero, sticky sidebar in "how it works", side-sliding request sheet

---

## Hero Composition

The hero section occupies `100svh` with this layout:

```
┌─────────────────────────────────────────────────────┐
│  [Header - transparent, fixed]                      │
│                                                     │
│  ┌──────────────────┐  ┌──────────────────────────┐ │
│  │                  │  │                          │ │
│  │   (Dial - SVG    │  │  "Time, kept well"       │ │
│  │    clock face    │  │                          │ │
│  │    w/ sunburst   │  │  Body paragraph          │ │
│  │    background)   │  │                          │ │
│  │                  │  │  [Browse] [See on wrist] │ │
│  │                  │  │                          │ │
│  └──────────────────┘  └──────────────────────────┘ │
│                                                     │
│  Radial gradient overlay behind everything          │
│                                                     │
│           │ (scroll cue - pulsing line)              │
└─────────────────────────────────────────────────────┘
```

**Mobile**: Dial above text (order-1/order-2 swap)
**Desktop**: Text left (col-span-6), dial right (col-span-6)

---

## Theme Color

- `themeColor: "#0d1522"` (browser chrome matches the deep navy)
- `color-scheme: light` (always light base)

---

*Extracted from `globals.css`, `layout.tsx`, `hero-dial.tsx`, `wrist-stage.tsx`, `site-header.tsx`, `site-footer.tsx`, and `motion.tsx`. All values are from actual source code.*
