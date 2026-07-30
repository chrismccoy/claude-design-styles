# Design Styles

When building or styling a frontend, I'll specify a style by name. Read the
matching spec file in `spec/` and apply it exactly.

The file is `spec/<slug>.md`, where `<slug>` is the style name lowercased,
spaces as hyphens, with the word "style" dropped. Examples:
`bento style` → `spec/bento.md`, `sci-fi hud style` → `spec/sci-fi-hud.md`,
`pure brutalist style` → `spec/pure-brutalist.md`.

If no style is specified, ask which one to use. Read only the one requested
style file — the others stay out of context. Do **not** use `@`-import syntax
for these files; that would inline every style into each session and defeat
the split.

**Available styles:**
- `bento style` — Apple/macOS-inspired bento grid, clean and minimal
- `clay style` — Clay morphism, chunky rounded cards with physical depth
- `pure brutalist style` — Monochrome black/white, hard shadows, monospace, no color
- `neobrutalist style` — Hard black shadows with vivid neon color accents
- `pop art style` — Cyan/pink/yellow on loud background, floating bordered container
- `soft modern style` — White bg, blurred orb accents, rounded, friendly and accessible
- `dark cosmic style` — Dark slate, glowing indigo/cyan, radial dot grid, glassmorphism
- `dark action style` — Dark gradient bg, yellow/gold accents, Oswald font, cinematic energy
- `dark saas style` — Slate-950, sky blue accent, stagger animations, clean SaaS
- `acid brutalist style` — Pure black, acid yellow + red, Anton/Bebas fonts, noise grain
- `enterprise editorial style` — White/dark alternating sections, indigo, large rounded app cards
- `utility terminal style` — White bg, strict 1px borders, monospace, no rounding, grid texture
- `dark cinema style` — Near-black, red glow, Bebas Neue, noise overlay, floating labels
- `dark mono style` — Dark zinc surfaces, cyan + pink accents, monospace, scanline texture
- `blueprint style` — Deep blueprint blue, white grid lines, Courier Prime, technical drawing aesthetic
- `monolith style` — White bg, dark navy shadows, thick top border accent, monospace brutalism
- `dot grid style` — Gray dotted background, Archivo Black + Space Mono, hot pink accent, hard shadows
- `pink neo style` — Hot pink dotted background, Archivo Black + Space Mono, pink/yellow/blue palette
- `glassmorphism style` — Frosted glass cards on gradient mesh backgrounds, soft blurs and translucency
- `newspaper style` — Black ink on newsprint, serif fonts, editorial column layouts
- `retro terminal style` — Green-on-black CRT monitor aesthetic with phosphor glow effects
- `memphis style` — 80s/90s geometric shapes, bright pastels, squiggles and confetti
- `luxury style` — Cream/off-white, serif display font, gold accents, generous whitespace
- `skeuomorphic style` — Realistic material textures, depth and shadows mimicking physical objects
- `vaporwave style` — Purple/teal gradients, retro grid floors, synthwave glow and glitch effects
- `swiss style` — Helvetica-inspired, rigid typographic grid, black/red only, zero decoration
- `dark neon style` — Black background, multiple vivid neon glow colors, bleed and bloom effects
- `organic style` — Earthy tones, rounded organic shapes, warm and natural hand-crafted feel
- `neumorphism style` — Soft same-color shadows creating pushed/extruded soft UI on light gray
- `cyberpunk style` — Yellow/black warning stripes, HUD overlays, neon on dark, danger aesthetics
- `art deco style` — Geometric gold ornaments, symmetry, 1920s glamour and opulence
- `isometric style` — 3D isometric grid illustrations, flat-color depth and layered objects
- `groovy style` — Warm oranges/browns, 70s swirls, rounded retro lettering, psychedelic curves
- `zine style` — Photocopied DIY aesthetic, cut-and-paste collage, raw indie energy
- `sci-fi hud style` — Heads-up display, corner brackets, data readouts, radar and targeting UI
- `pixel style` — 8-bit pixelated fonts, game UI, sprite aesthetic, retro game feel
- `scandinavian style` — Cold whites, extreme negative space, hygge minimalism, quiet luxury
- `gothic style` — Dark greens/blacks, ornate serif, candle-wax drips, moody atmosphere
- `handwritten style` — Hand-drawn borders, pencil textures, imperfect sketch-like lines
- `aurora style` — Flowing multi-color gradient backgrounds, silk light effect, soft and dreamy
- `tropical style` — Coral, turquoise, warm vacation energy, Miami/resort vibes
- `grunge style` — Worn textures, splatter marks, distressed rough torn edges
- `y2k style` — Windows 95 beveled gray UI, system fonts, chunky pixel buttons, early internet
- `kawaii style` — Super cute pastel, bubble rounded, character illustration accents
- `manga style` — Speed lines, bold ink outlines, dramatic panel layouts, high contrast
- `dashboard style` — Chart-forward, dense metrics, sidebar navigation, admin/analytics feel
- `maximalist style` — Everything layered, dense pattern-on-pattern, opulent visual chaos
- `corporate style` — Conservative trust blues, structured grid, buttoned-up B2B professionalism
- `psychedelic style` — Acid swirls, melting text, rainbow overflow, mind-bending distortion
- `athletic style` — Diagonal cuts, bold color blocks, high-impact sport energy
- `cottagecore style` — Floral patterns, watercolor washes, storybook softness and whimsy
- `japanese style` — Wabi-sabi imperfection, ink brush strokes, kanji-inspired negative space
- `longform style` — Full-bleed hero images, pull quotes, drop caps, rich magazine editorial flow
