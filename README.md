# Design Styles for Claude

A `CLAUDE.md` design system library — drop it into any project and instantly give Claude a complete visual language for building landing pages, UIs, and frontends in over 50 distinct styles.

## What It Does

This repo contains a single `CLAUDE.md` file that defines a comprehensive catalog of named design styles. When Claude reads this file, it knows exactly how to implement any style — fonts, colors, shadows, layout patterns, components, animations, and more — producing production-ready HTML in a single output.

## How to Use

1. Copy `CLAUDE.md` into your project root (or reference this repo via Claude Projects)
2. Ask Claude to build something and specify a style by name

---

### Example 1 — Style from scratch

Describe your product inline — name, what it does, key features, and the CTA:

```
Read CLAUDE.md and build a landing page using bento style.

Product: Pinpoint
A time-tracking app for freelancers. Automatically tracks time across apps
and projects, generates invoices, and syncs with Stripe.

Features:
- Automatic time tracking across Mac apps
- Project and client tagging
- One-click invoice generation
- Stripe integration for payments
- Weekly summary reports

CTA: "Start Free Trial"
```

```
Read CLAUDE.md and build a landing page using dark cosmic style.
Keep all copy minimal and direct — don't over-explain features.

Product: Beacon
An uptime monitoring service for developers. Pings your endpoints every
60 seconds and alerts you via Slack, email, or PagerDuty the moment
something goes down.

Features:
- 60-second check intervals
- Multi-region monitoring
- Slack, email, and PagerDuty alerts
- Status page builder
- 90-day response time history

CTA: "Monitor Free for 14 Days"
```

---

### Example 2 — Style from a feature list in README.md

Point Claude at your existing `README.md` to pull the product name, features, and copy automatically:

```
Read CLAUDE.md and README.md.
Build a landing page using neobrutalist style based on the features and
descriptions in README.md. Keep copy tight — headline, subheadline,
feature grid, and a single CTA.
```

Claude will extract the product name, feature list, and any relevant description from your README and compose the page around them — no copy-writing needed.

---

### Example 3 — Restyle an existing landing page

Pass in an existing HTML file to have Claude rebuild it in a new style while preserving all your content and structure:

```
Read CLAUDE.md and landingpage.html.
Rebuild the landing page using dark cinema style. Keep all existing
sections, copy, and CTAs — only change the visual design.
```

Claude reads your current page, extracts every section and content block, then re-implements it pixel-by-pixel in the target style. Useful for quickly A/B testing visual directions without touching copy.

---

That's it. Claude handles the rest — typography, color palette, layout grid, components, and interactions — all consistent with the named style spec.

## Available Styles

### Minimal & Clean
- 🍎 **Bento Style** — Apple/macOS-inspired bento grid, clean and minimal
- 🌿 **Soft Modern Style** — White bg, blurred orb accents, rounded, friendly and accessible
- ❄️ **Scandinavian Style** — Cold whites, extreme negative space, hygge minimalism, quiet luxury
- 🏢 **Corporate Style** — Conservative trust blues, structured grid, buttoned-up B2B professionalism
- 📐 **Swiss Style** — Helvetica-inspired, rigid typographic grid, black/red only, zero decoration

### Dark & Atmospheric
- 🌌 **Dark Cosmic Style** — Dark slate, glowing indigo/cyan, radial dot grid, glassmorphism
- 🎬 **Dark Action Style** — Dark gradient bg, yellow/gold accents, Oswald font, cinematic energy
- 🚀 **Dark SaaS Style** — Slate-950, sky blue accent, stagger animations, clean SaaS
- 🎭 **Dark Cinema Style** — Near-black, red glow, Bebas Neue, noise overlay, floating labels
- 💾 **Dark Mono Style** — Dark zinc surfaces, cyan + pink accents, monospace, scanline texture
- 🌠 **Dark Neon Style** — Black background, multiple vivid neon glow colors, bleed and bloom effects
- 🌌 **Vaporwave Style** — Purple/teal gradients, retro grid floors, synthwave glow and glitch effects

### Brutalist & Bold
- ⬛ **Pure Brutalist Style** — Monochrome black/white, hard shadows, monospace, no color
- ⚡ **Neobrutalist Style** — Hard black shadows with vivid neon color accents
- ☢️ **Acid Brutalist Style** — Pure black, acid yellow + red, Anton/Bebas fonts, noise grain
- 🔧 **Utility Terminal Style** — White bg, strict 1px borders, monospace, no rounding, grid texture
- 🏗️ **Monolith Style** — White bg, dark navy shadows, thick top border accent, monospace brutalism

### Retro & Nostalgic
- 📺 **Retro Terminal Style** — Green-on-black CRT monitor aesthetic with phosphor glow effects
- 🕹️ **Pixel Style** — 8-bit pixelated fonts, game UI, sprite aesthetic, retro game feel
- 🖥️ **Y2K Style** — Windows 95 beveled gray UI, system fonts, chunky pixel buttons, early internet
- 🌊 **Groovy Style** — Warm oranges/browns, 70s swirls, rounded retro lettering, psychedelic curves
- 🎨 **Memphis Style** — 80s/90s geometric shapes, bright pastels, squiggles and confetti
- 🌴 **Tropical Style** — Coral, turquoise, warm vacation energy, Miami/resort vibes

### Artistic & Expressive
- 🎪 **Pop Art Style** — Cyan/pink/yellow on loud background, floating bordered container
- 🍭 **Kawaii Style** — Super cute pastel, bubble rounded, character illustration accents
- 💥 **Manga Style** — Speed lines, bold ink outlines, dramatic panel layouts, high contrast
- 🌈 **Psychedelic Style** — Acid swirls, melting text, rainbow overflow, mind-bending distortion
- 🗞️ **Zine Style** — Photocopied DIY aesthetic, cut-and-paste collage, raw indie energy
- 🔆 **Aurora Style** — Flowing multi-color gradient backgrounds, silk light effect, soft and dreamy

### Elegant & Luxury
- 👑 **Luxury Style** — Cream/off-white, serif display font, gold accents, generous whitespace
- 🌸 **Art Deco Style** — Geometric gold ornaments, symmetry, 1920s glamour and opulence
- 🌺 **Cottagecore Style** — Floral patterns, watercolor washes, storybook softness and whimsy
- 🌙 **Gothic Style** — Dark greens/blacks, ornate serif, candle-wax drips, moody atmosphere
- ✒️ **Japanese Style** — Wabi-sabi imperfection, ink brush strokes, kanji-inspired negative space

### Technical & Structured
- 🔷 **Blueprint Style** — Deep blueprint blue, white grid lines, Courier Prime, technical drawing aesthetic
- 🔴 **Dot Grid Style** — Gray dotted background, Archivo Black + Space Mono, hot pink accent, hard shadows
- 🟣 **Pink Neo Style** — Hot pink dotted background, Archivo Black + Space Mono, pink/yellow/blue palette
- 📊 **Dashboard Style** — Chart-forward, dense metrics, sidebar navigation, admin/analytics feel
- 🤖 **Sci-Fi HUD Style** — Heads-up display, corner brackets, data readouts, radar and targeting UI
- ⚠️ **Cyberpunk Style** — Yellow/black warning stripes, HUD overlays, neon on dark, danger aesthetics

### Specialty & Immersive
- 💎 **Glassmorphism Style** — Frosted glass cards on gradient mesh backgrounds, soft blurs and translucency
- 🏛️ **Neumorphism Style** — Soft same-color shadows creating pushed/extruded soft UI on light gray
- 📦 **Clay Style** — Clay morphism, chunky rounded cards with physical depth
- 🖨️ **Newspaper Style** — Black ink on newsprint, serif fonts, editorial column layouts
- 📖 **Longform Style** — Full-bleed hero images, pull quotes, drop caps, rich magazine editorial flow
- 🎵 **Skeuomorphic Style** — Realistic material textures, depth and shadows mimicking physical objects
- 🌸 **Organic Style** — Earthy tones, rounded organic shapes, warm and natural hand-crafted feel
- ✍️ **Handwritten Style** — Hand-drawn borders, pencil textures, imperfect sketch-like lines

### Energy & Motion
- 🏆 **Athletic Style** — Diagonal cuts, bold color blocks, high-impact sport energy
- 🌍 **Grunge Style** — Worn textures, splatter marks, distressed rough torn edges
- 🔮 **Isometric Style** — 3D isometric grid illustrations, flat-color depth and layered objects
- 🎭 **Maximalist Style** — Everything layered, dense pattern-on-pattern, opulent visual chaos
- 🔣 **Enterprise Editorial Style** — White/dark alternating sections, indigo, large rounded app cards

## What Each Style Spec Includes

Every style definition in `CLAUDE.md` covers:

- 🔤 **Typography** — Font families, weights, sizes, letter-spacing
- 🎨 **Color palette** — All CSS custom properties with exact values
- 🪞 **Shadow system** — Named shadow levels used across components
- 🃏 **Card variants** — Background, border, hover states
- 🔘 **Button variants** — Primary, secondary, ghost, active/pressed states
- 📐 **Layout patterns** — Grid structures, hero layouts, section flows
- 🧩 **Components** — Pills, badges, stat cards, nav, marquee, footer
- ✨ **Animations** — Transitions, keyframes, scroll effects where applicable
- ⚙️ **Implementation notes** — CDN links, font imports, special CSS tricks

## Output Format

Claude generates a **single self-contained HTML file** with:

- Inline CSS (no external stylesheet needed)
- Tailwind CSS via CDN
- Google Fonts via CDN
- Font Awesome 6 via CDN
- Vanilla JS for any interactions

No build step. Open the file in a browser and it works.

## See It in Action

Every style has a **live demo** you can open right now — no build step, no dependencies.

### Live Demos

All 53 rendered pages live in the `results/` directory. Open any file directly in your browser:

### Screenshots

Full-page screenshots of every style are available in the `screenshots/` directory — useful for quickly comparing aesthetics without opening each file.

| Style | Live Demo | Screenshot |
|---|---|---|
| 🍎 Bento | [results/bento.html](results/bento.html) | [screenshots/bento.png](screenshots/bento.png) |
| 🌌 Dark Cosmic | [results/dark-cosmic.html](results/dark-cosmic.html) | [screenshots/dark-cosmic.png](screenshots/dark-cosmic.png) |
| ⚡ Neobrutalist | [results/neobrutalist.html](results/neobrutalist.html) | [screenshots/neobrutalist.png](screenshots/neobrutalist.png) |
| 📺 Retro Terminal | [results/retro-terminal.html](results/retro-terminal.html) | [screenshots/retro-terminal.png](screenshots/retro-terminal.png) |
| 🌿 Soft Modern | [results/soft-modern.html](results/soft-modern.html) | [screenshots/soft-modern.png](screenshots/soft-modern.png) |
| ❄️ Scandinavian | [results/scandinavian.html](results/scandinavian.html) | [screenshots/scandinavian.png](screenshots/scandinavian.png) |
| 🏢 Corporate | [results/corporate.html](results/corporate.html) | [screenshots/corporate.png](screenshots/corporate.png) |
| 📐 Swiss | [results/swiss.html](results/swiss.html) | [screenshots/swiss.png](screenshots/swiss.png) |
| 🎬 Dark Action | [results/dark-action.html](results/dark-action.html) | [screenshots/dark-action.png](screenshots/dark-action.png) |
| 🚀 Dark SaaS | [results/dark-saas.html](results/dark-saas.html) | [screenshots/dark-saas.png](screenshots/dark-saas.png) |
| 🎭 Dark Cinema | [results/dark-cinema.html](results/dark-cinema.html) | [screenshots/dark-cinema.png](screenshots/dark-cinema.png) |
| 💾 Dark Mono | [results/dark-mono.html](results/dark-mono.html) | [screenshots/dark-mono.png](screenshots/dark-mono.png) |
| 🌠 Dark Neon | [results/dark-neon.html](results/dark-neon.html) | [screenshots/dark-neon.png](screenshots/dark-neon.png) |
| 🌌 Vaporwave | [results/vaporwave.html](results/vaporwave.html) | [screenshots/vaporwave.png](screenshots/vaporwave.png) |
| ⬛ Pure Brutalist | [results/pure-brutalist.html](results/pure-brutalist.html) | [screenshots/pure-brutalist.png](screenshots/pure-brutalist.png) |
| ☢️ Acid Brutalist | [results/acid-brutalist.html](results/acid-brutalist.html) | [screenshots/acid-brutalist.png](screenshots/acid-brutalist.png) |
| 🔧 Utility Terminal | [results/utility-terminal.html](results/utility-terminal.html) | [screenshots/utility-terminal.png](screenshots/utility-terminal.png) |
| 🏗️ Monolith | [results/monolith.html](results/monolith.html) | [screenshots/monolith.png](screenshots/monolith.png) |
| 🕹️ Pixel | [results/pixel.html](results/pixel.html) | [screenshots/pixel.png](screenshots/pixel.png) |
| 🖥️ Y2K | [results/y2k.html](results/y2k.html) | [screenshots/y2k.png](screenshots/y2k.png) |
| 🌊 Groovy | [results/groovy.html](results/groovy.html) | [screenshots/groovy.png](screenshots/groovy.png) |
| 🎨 Memphis | [results/memphis.html](results/memphis.html) | [screenshots/memphis.png](screenshots/memphis.png) |
| 🌴 Tropical | [results/tropical.html](results/tropical.html) | [screenshots/tropical.png](screenshots/tropical.png) |
| 🎪 Pop Art | [results/pop-art.html](results/pop-art.html) | [screenshots/pop-art.png](screenshots/pop-art.png) |
| 🍭 Kawaii | [results/kawaii.html](results/kawaii.html) | [screenshots/kawaii.png](screenshots/kawaii.png) |
| 💥 Manga | [results/manga.html](results/manga.html) | [screenshots/manga.png](screenshots/manga.png) |
| 🌈 Psychedelic | [results/psychedelic.html](results/psychedelic.html) | [screenshots/psychedelic.png](screenshots/psychedelic.png) |
| 🗞️ Zine | [results/zine.html](results/zine.html) | [screenshots/zine.png](screenshots/zine.png) |
| 🔆 Aurora | [results/aurora.html](results/aurora.html) | [screenshots/aurora.png](screenshots/aurora.png) |
| 👑 Luxury | [results/luxury.html](results/luxury.html) | [screenshots/luxury.png](screenshots/luxury.png) |
| 🌸 Art Deco | [results/art-deco.html](results/art-deco.html) | [screenshots/art-deco.png](screenshots/art-deco.png) |
| 🌺 Cottagecore | [results/cottagecore.html](results/cottagecore.html) | [screenshots/cottagecore.png](screenshots/cottagecore.png) |
| 🌙 Gothic | [results/gothic.html](results/gothic.html) | [screenshots/gothic.png](screenshots/gothic.png) |
| ✒️ Japanese | [results/japanese.html](results/japanese.html) | [screenshots/japanese.png](screenshots/japanese.png) |
| 🔷 Blueprint | [results/blueprint.html](results/blueprint.html) | [screenshots/blueprint.png](screenshots/blueprint.png) |
| 🔴 Dot Grid | [results/dot-grid.html](results/dot-grid.html) | [screenshots/dot-grid.png](screenshots/dot-grid.png) |
| 🟣 Pink Neo | [results/pink-neo.html](results/pink-neo.html) | [screenshots/pink-neo.png](screenshots/pink-neo.png) |
| 📊 Dashboard | [results/dashboard.html](results/dashboard.html) | [screenshots/dashboard.png](screenshots/dashboard.png) |
| 🤖 Sci-Fi HUD | [results/sci-fi-hud.html](results/sci-fi-hud.html) | [screenshots/sci-fi-hud.png](screenshots/sci-fi-hud.png) |
| ⚠️ Cyberpunk | [results/cyberpunk.html](results/cyberpunk.html) | [screenshots/cyberpunk.png](screenshots/cyberpunk.png) |
| 💎 Glassmorphism | [results/glassmorphism.html](results/glassmorphism.html) | [screenshots/glassmorphism.png](screenshots/glassmorphism.png) |
| 🏛️ Neumorphism | [results/neumorphism.html](results/neumorphism.html) | [screenshots/neumorphism.png](screenshots/neumorphism.png) |
| 📦 Clay | [results/clay.html](results/clay.html) | [screenshots/clay.png](screenshots/clay.png) |
| 🖨️ Newspaper | [results/newspaper.html](results/newspaper.html) | [screenshots/newspaper.png](screenshots/newspaper.png) |
| 📖 Longform | [results/longform.html](results/longform.html) | [screenshots/longform.png](screenshots/longform.png) |
| 🎵 Skeuomorphic | [results/skeuomorphic.html](results/skeuomorphic.html) | [screenshots/skeuomorphic.png](screenshots/skeuomorphic.png) |
| 🌸 Organic | [results/organic.html](results/organic.html) | [screenshots/organic.png](screenshots/organic.png) |
| ✍️ Handwritten | [results/handwritten.html](results/handwritten.html) | [screenshots/handwritten.png](screenshots/handwritten.png) |
| 🏆 Athletic | [results/athletic.html](results/athletic.html) | [screenshots/athletic.png](screenshots/athletic.png) |
| 🌍 Grunge | [results/grunge.html](results/grunge.html) | [screenshots/grunge.png](screenshots/grunge.png) |
| 🔮 Isometric | [results/isometric.html](results/isometric.html) | [screenshots/isometric.png](screenshots/isometric.png) |
| 🎭 Maximalist | [results/maximalist.html](results/maximalist.html) | [screenshots/maximalist.png](screenshots/maximalist.png) |
| 🔣 Enterprise Editorial | [results/enterprise-editorial.html](results/enterprise-editorial.html) | [screenshots/enterprise-editorial.png](screenshots/enterprise-editorial.png) |
