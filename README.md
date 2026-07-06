<div align="center">

# Body by Xenia — wethesavage.com

### Elite online coaching, rebuilt as an Awwwards-grade experience.
**A hand-built Vite + React showcase for IFBB Figure Pro Xenia Busigin — designed and built by [kr8tiv.io](https://kr8tiv.io).**

*Fierce, feminine, fast — a Framer export retired for real, type-safe code.*

</div>

[![Built by kr8tiv.io](https://img.shields.io/badge/built%20by-kr8tiv.io-D94F96?style=for-the-badge)](https://kr8tiv.io)
[![Vite + React 19](https://img.shields.io/badge/Vite%20%2B%20React%2019-TypeScript-8A63D2?style=for-the-badge)](#tech-stack)
[![Motion](https://img.shields.io/badge/motion-GSAP%20%2B%20Three.js%20%2B%20Lenis-251C2E?style=for-the-badge)](#the-motion)
[![Version](https://img.shields.io/badge/build-V2-D94F96?style=for-the-badge)](#)

---

## What this is

**Savage Fit** grew up. The brand was rebuilt and rebranded to **Body by Xenia** — the online coaching business of **Xenia Busigin, IFBB Figure Pro** — and the website was rebuilt to match: a porcelain-white canvas, rose-to-lilac gradient accents, elegant serif display type, and photography blended straight into the page instead of trapped in boxes.

This repo is that **V2 rebuild**. The old site was a Framer export; this replaces it with a hand-built, **type-safe Vite + React 19** single-page app — a six-page marketing and commerce site with cinematic scroll choreography, a WebGL hero, and every checkout wired to a single source of truth.

It's the studio's answer to the question every fitness coach asks: *how do I look like a national brand without a national budget?* Real code, real motion, no template.

---

## The look

A deliberate pivot from the old high-contrast "savage" aesthetic to something more premium and women-first.

- **Palette:** porcelain `#fdfbfa` canvas · plum `#251c2e` ink · a **rose `#d94f96` → lilac `#8a63d2`** gradient that carries every accent, italic serif word, and CTA.
- **Type:** **Fraunces** (display serif) for the big statements, **Great Vibes** (script) for the *"by Xenia"* signature, **Manrope** for body — all via Google Fonts.
- **Photography, unboxed:** portrait shots are **background-removed** (`public/img/cut/`, generated with [rembg](https://github.com/danielgatis/rembg)) so the subject floats on pastel radial washes rather than sitting in a hard-edged rectangle. It's the signature move of the whole design.
- **One design system:** every token and component class lives in `src/styles/global.css`; pages compose from shared primitives, never bespoke CSS.

---

## The motion

Choreography is the product here — the site is built to feel expensive in motion.

- **Preloader** — a *"Body by Xenia"* lockup with a counting meter that lifts away on first load.
- **WebGL hero** — a brand-tinted **Three.js** particle nebula that reacts to the cursor.
- **GSAP 3.13** (ScrollTrigger + SplitText) — line-by-line heading reveals, scrubbed parallax, and a pinned **horizontal transformation rail** of client before/afters.
- **Lenis** — smooth-scroll easing under the whole page.
- **Framer Motion** — route transitions, the full-screen menu overlay, magnetic buttons, and accordions.
- **Custom cursor** — a magnetic pointer that responds to interactive elements on fine-pointer devices.

---

## The pages

| Route | What it is |
|---|---|
| `/` | Home — hero nebula, the coach story, transformation rail, testimonials, FAQ |
| `/subscription` | **The Savage Society** — all-access training subscription tiers |
| `/training` | **1-on-1 Custom Coaching** — fully personalized programming with Xenia and coaches |
| `/challenges` | **Savage in 6** — the six-week group transformation challenge (Lite + Full) |
| `/spring-aesthetic` | **The Glute Growth Protocol** — a focused seasonal program |
| `/products` | Programs & products catalog |
| `*` | A branded 404 |

Every purchase button routes to **Trainerize**, and every checkout URL lives in one place — `src/data/site.ts` — so prices and plans are never hardcoded across pages.

---

## Tech stack

| Layer | What | Why |
|---|---|---|
| **Framework** | [Vite](https://vitejs.dev/) + [React 19](https://react.dev/) + TypeScript | Fast dev, type-safe, no framework lock-in |
| **Routing** | react-router-dom v7 | Client-side SPA routing across six pages |
| **Scroll motion** | [GSAP 3.13](https://gsap.com/) — ScrollTrigger + SplitText | Line reveals, scrubbed parallax, pinned rails |
| **Smooth scroll** | [Lenis](https://lenis.darkroom.engineering/) | Eased wheel/scroll under the whole app |
| **WebGL** | [Three.js](https://threejs.org/) | Cursor-reactive particle hero |
| **UI motion** | [Framer Motion](https://www.framer.com/motion/) | Route transitions, overlays, magnetic buttons |
| **Type** | Fraunces · Great Vibes · Manrope (Google Fonts) | Display serif, script signature, clean body |
| **Commerce** | [Trainerize](https://www.trainerize.me/) deep links | Checkout without a custom backend |
| **Newsletter** | Mailchimp embedded form | List capture, no server needed |
| **Backend** | None | Static SPA — deploy anywhere |

---

## Project structure

```
body-by-xenia-v2/
├── index.html              # Vite entry
├── vite.config.ts
├── tsconfig.json
├── CONTRACT.md             # component contract for contributors (see below)
├── public/
│   └── img/                # photography + logos + og
│       └── cut/            # background-removed (rembg) portraits
└── src/
    ├── main.tsx            # app bootstrap
    ├── App.tsx             # routes + layout
    ├── data/site.ts        # single source of truth: checkout, social, routes
    ├── lib/                # gsap setup · SmoothScroll (Lenis)
    ├── styles/global.css   # design tokens + every component class
    ├── components/         # Nav, Footer, HeroCanvas, Preloader, Cursor,
    │                       #   Magnetic, Marquee, PriceCard, Reveal,
    │                       #   SectionHead, PageHero, Accordion, Stat
    └── pages/              # Home, Subscription, Training, Challenges,
                            #   SpringAesthetic, Products, NotFound
```

---

## Run it

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # type-checks (tsc -b) then builds to dist/
npm run preview    # serve the production build locally
```

**Deploying:** it's a client-routed SPA — serve `dist/` and rewrite all routes to `index.html`. For GitHub Pages, copy `dist/index.html` to `dist/404.html` as the SPA fallback. Netlify/Vercel handle the rewrite automatically.

---

## Contributing

Page components follow a strict recipe so the site stays consistent: one file per page under `src/pages/`, composed only from the shared primitives and the `global.css` design system, with all commerce links pulled from `src/data/site.ts`. The full component contract — props, classes, imagery, and voice rules — is documented in **[`CONTRACT.md`](./CONTRACT.md)**.

---

## Credits

- **Design + build:** Matt Haynes — [Matt-Aurora-Ventures](https://github.com/Matt-Aurora-Ventures) · [kr8tiv.io](https://kr8tiv.io)
- **Client / coach:** Xenia Busigin, IFBB Figure Pro — [@ifbb_pro_xenia](https://www.instagram.com/ifbb_pro_xenia)
- **Motion:** [GSAP](https://gsap.com/) · [Lenis](https://lenis.darkroom.engineering/) · [Three.js](https://threejs.org/) · [Framer Motion](https://www.framer.com/motion/)
- **Type:** Fraunces · Great Vibes · Manrope (Google Fonts)
- **Commerce:** [Trainerize](https://www.trainerize.me/)

---

## License

Template **source code** (components, styles, motion, structure): **MIT**.

**Photography** in `public/img/` — portraits of Xenia Busigin, the coaches, and client transformation images — is © its respective subjects / Body by Xenia and is included **for portfolio and demonstration reference only**. Please don't reuse it commercially without permission. Swap in your own imagery before shipping your own build.

---

<div align="center">

*Strong is the standard.*

**[kr8tiv.io](https://kr8tiv.io)** — branding alchemy, no corporate cringe.

</div>
