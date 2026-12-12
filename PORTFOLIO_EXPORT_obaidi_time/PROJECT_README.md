# Obaidi Time — Luxury Pre-Owned Watch Commerce Platform

## Project Overview

**Obaidi Time** is a luxury pre-owned watch e-commerce platform built for **Mustafa Al Obaidi** (Instagram: [@obaidi.time](https://www.instagram.com/obaidi.time/)). It is a full-stack application featuring a curated storefront for authenticated pre-owned timepieces and a comprehensive admin dashboard.

The design direction is **luxury, elegant, minimal, premium, and sophisticated** — deliberately modeled after the experience of walking into a high-end watch boutique. The platform uses an inquiry-based model: customers do not check out online. Instead, they "request" a watch, and the owner contacts them personally by phone.

## Purpose and Intended Users

- **Storefront visitors**: Collectors and buyers browsing the curated watch collection
- **Store owner (Mustafa Al Obaidi)**: Managing inventory, prices, inquiries, content, and site settings via the admin dashboard
- **Model**: Request-based commerce — no online payments, no cart checkout

## Key Features

### Implemented
1. **Interactive SVG Watch Dial Hero** — A fully functional clock face rendered in SVG showing real local time with hour/minute/second hands, sunburst conic-gradient background with pointer-tracking light reflection, and GSAP scroll-driven parallax
2. **Wrist Stage Carousel** — A draggable watch-on-wrist showcase where cutout PNGs of watches are displayed on a navy SVG wrist band with GSAP-powered slide transitions, drag gestures, and dynamic light sheen
3. **CMS-Driven Homepage** — Content sections (hero title, brand story, etc.) fetched from backend API, with hardcoded fallbacks
4. **Inquiry System** — "Request this watch" workflow with dialog sheet (slide-in panel on desktop, bottom sheet on mobile)
5. **Full Admin Dashboard** — Product CRUD, inquiry management, site settings, CMS homepage sections, social links
6. **Scroll Choreography System** — Declarative data-attribute animations: `data-split` (line-by-line text reveal), `data-reveal` (fade up), `data-parallax` (image drift), `data-draw` (rule drawing)
7. **Smooth Scrolling** — Lenis integration with GSAP ScrollTrigger
8. **Responsive Navigation** — Auto-hiding header on scroll-down, transparent-to-solid transition, full-page mobile menu with staggered rise animation
9. **Collection Page** — Category filter pills with animated transitions, available/sold separation
10. **Product Detail Pages** — Gallery, specifications, inquiry sheet integration
11. **Payment Infrastructure** — Stripe provider abstraction (configurable, returns 503 when unconfigured)

### Planned / Incomplete
- Full Stripe payment flow (infrastructure exists, needs real keys)
- Journal/blog section (retired, redirects to `/about`)
- Newsletter section
- Cart/checkout (retired by design — redirects to `/shop`)

## Complete Technology Stack

### Frontend
| Technology | Version | Purpose |
|---|---|---|
| Next.js | 16.3.5 | App Router, SSR, ISR |
| React | 19.2.8 | UI framework |
| TypeScript | ^5 | Type safety |
| Tailwind CSS | v4 | Utility-first styling (with `@tailwindcss/postcss`) |
| GSAP | ^3.15.0 | Animations (ScrollTrigger, SplitText) |
| Lenis | ^1.3.26 | Smooth scrolling |
| Three.js | ^0.186.0 | 3D (dependency of Vanta) |
| Vanta | ^0.5.24 | Background effects (installed but not actively used on homepage) |

### Backend
| Technology | Purpose |
|---|---|
| FastAPI | REST API framework |
| SQLAlchemy 2 | ORM |
| Alembic | Database migrations |
| Pydantic v2 | Request/response validation |
| PostgreSQL | Production database |
| SQLite | Local development database |

### Fonts
| Font | Source | Usage |
|---|---|---|
| **Bodoni Moda** | Google Fonts | Display/headlines (`--font-display`) — Didone serif |
| **Jost** | Google Fonts | Body/UI text (`--font-sans`) — geometric sans-serif |

## Frontend Architecture

```
frontend/
├── app/                          # Next.js App Router
│   ├── layout.tsx                # Root layout: fonts, header, footer, Motion
│   ├── template.tsx              # Page-enter fade animation
│   ├── page.tsx                  # Homepage (server component)
│   ├── globals.css               # Design tokens, components, animations
│   ├── about/                    # About page
│   ├── shop/                     # Collection + product detail pages
│   ├── contact/                  # Contact/inquiry page
│   ├── admin/                    # Admin dashboard
│   ├── error.tsx                 # Error boundary
│   ├── not-found.tsx             # 404 page
│   ├── robots.ts                 # SEO robots.txt
│   └── sitemap.ts                # SEO sitemap
├── components/
│   ├── hero-dial.tsx             # SVG clock dial hero (client)
│   ├── wrist-stage.tsx           # Watch-on-wrist carousel (client)
│   ├── motion.tsx                # Scroll choreography engine (client)
│   ├── site-header.tsx           # Responsive header + mobile menu (client)
│   ├── site-footer.tsx           # Footer with stretched SVG wordmark (server)
│   ├── collection.tsx            # Product grid + filters (client)
│   ├── primitives.tsx            # Arrow, DialMark, PhotoPlaceholder (server)
│   ├── inquiry.tsx               # Request sheet dialog (client)
│   ├── product-gallery.tsx       # Product image gallery (client)
│   └── admin/                    # Admin dashboard components
├── lib/
│   ├── api.ts                    # Typed API client + display helpers
│   ├── types.ts                  # TypeScript types mirroring backend schemas
│   ├── admin.ts                  # Admin API client
│   └── admin-types.ts            # Admin-specific types
└── public/
    ├── editorial/                # Atmosphere photography (Unsplash, CC)
    ├── watches/                  # Lead watch photographs (Unsplash, CC)
    ├── products/                 # Owner's actual watch PNGs
    ├── cutouts/                  # Transparent background watch cutouts
    └── pieces/                   # Additional watch piece imagery
```

## Backend Architecture

```
backend/
├── app/
│   ├── main.py                   # FastAPI application entry
│   ├── db.py                     # Database session management
│   ├── models.py                 # All ORM models
│   ├── schemas.py                # Pydantic request/response contracts
│   ├── seed.py                   # Development seed with real catalog
│   ├── core/                     # Config, security, errors, rate limiting
│   ├── api/                      # Public + admin API routes
│   ├── services/                 # Business logic (pricing, inventory, etc.)
│   └── payments/                 # Provider abstraction + Stripe implementation
├── alembic/                      # Database migrations
└── tests/                        # Pytest suite
```

## Database and External Integrations

- **Database**: PostgreSQL (production), SQLite (development)
- **Payment Provider**: Stripe (via abstraction layer, configurable)
- **External APIs**: None — all content is self-hosted
- **Image Hosting**: Static files in `public/` served by Next.js
- **Social**: Instagram link integration (CMS-managed)

## Important UI Components

| Component | File | Description |
|---|---|---|
| `HeroDial` | `components/hero-dial.tsx` | SVG clock face showing real time, sunburst light tracking, scroll parallax |
| `WristStage` | `components/wrist-stage.tsx` | Drag/swipe carousel of watches on a navy SVG wrist |
| `Motion` | `components/motion.tsx` | Site-wide scroll animation engine using data attributes |
| `SiteHeader` | `components/site-header.tsx` | Auto-hiding transparent header, mobile menu |
| `SiteFooter` | `components/site-footer.tsx` | Dark footer with stretched SVG wordmark |
| `Collection` | `components/collection.tsx` | Filterable product grid with category pills |
| `Arrow` / `DialMark` | `components/primitives.tsx` | Reusable SVG primitives |

## Animations and Interactions

1. **Hero Dial Wind-Up** — Clock hands animate from zero to current time on page load (GSAP timeline)
2. **Sunburst Light Tracking** — CSS `@property --light` with `conic-gradient` follows mouse pointer angle
3. **Scroll Parallax** — Dial scales/rotates on scroll; hero copy fades out
4. **SplitText Line Reveal** — Headlines split into lines that rise from masked containers
5. **Data-Reveal Fade** — Elements fade up when entering viewport (once)
6. **Image Reveal** — Photos fade in with subtle zoom settle
7. **Parallax Images** — `data-parallax` images drift vertically against scroll
8. **Data-Draw Rule** — Vertical rules draw down as section scrolls past
9. **Wrist Carousel** — Watches slide along wrist axis with rotation and scale
10. **Button Hover Fill** — `::before` pseudo-element wipes up from below
11. **Link Underline Draw** — Background-image underline draws in from left
12. **Page Enter** — Template wrapper applies opacity fade on each navigation
13. **Scroll Cue** — A small indicator at hero bottom pulses downward

## Installation and Development

### Backend
```bash
cd backend
python -m venv .venv
.venv/Scripts/python.exe -m pip install -r requirements.txt
cp .env.example .env
# Fill in SECRET_KEY and ADMIN_PASSWORD
.venv/Scripts/python.exe -m alembic upgrade head
.venv/Scripts/python.exe -m app.seed
.venv/Scripts/python.exe -m uvicorn app.main:app --reload --port 8000
```

### Frontend
```bash
cd frontend
npm install
cp .env.local.example .env.local
npm run dev   # http://localhost:3000
```

## Environment Variables (Names Only)

### Frontend
- `NEXT_PUBLIC_API_BASE_URL`

### Backend
- `ENVIRONMENT`
- `DATABASE_URL`
- `SECRET_KEY`
- `CORS_ORIGINS`
- `SESSION_COOKIE_SECURE`
- `ADMIN_EMAIL`
- `ADMIN_PASSWORD`
- `STOREFRONT_URL`
- `PAYMENT_PROVIDER`
- `PAYMENT_SECRET_KEY`
- `PAYMENT_WEBHOOK_SECRET`

## Technical Challenges Identifiable from the Code

1. **Real-Time SVG Clock at 28,800 vph** — Simulates a high-beat mechanical movement by stepping the seconds hand 8 times per second using `gsap.ticker`
2. **CSS `@property` Sunburst** — Uses registered custom property `--light` (type `<angle>`) to smoothly transition a conic-gradient rotation, creating a realistic dial reflection
3. **Declarative Scroll Choreography** — Server components stay pure by opting into animations via data attributes; a single client component (`Motion`) discovers and wires them all
4. **Wrist Band SVG Geometry** — Custom SVG path modeling a tapered forearm shape with radial gradient sheen that shifts as watches change
5. **Cutout Mask System** — `mask-image` linear gradient fades strap edges to simulate the watch wrapping under a wrist
6. **Inquiry-Only Commerce** — Complete absence of cart/checkout flow, replacing it with dialog-based inquiry submission
7. **CMS Fallback Pattern** — Every CMS-driven field has a hardcoded fallback so the site renders even when the backend is unreachable

## Portfolio-Ready Summary

> **Obaidi Time** is a production-grade luxury watch e-commerce platform featuring a **real-time SVG clock dial hero** with pointer-tracking sunburst reflections, a **draggable watch-on-wrist carousel** with GSAP-powered transitions, and a full **scroll choreography system** built on declarative data attributes. The frontend uses Next.js 16 with Tailwind v4 and GSAP, while the backend runs FastAPI with SQLAlchemy 2 and Alembic. The platform replaces traditional e-commerce checkout with a personal inquiry model where every sale begins with a phone call — reflecting the considered, one-piece-at-a-time approach of its owner.

---

*This document was generated from source code analysis on 2026-09-25. It reflects the codebase as-is, distinguishing implemented features from planned functionality.*
