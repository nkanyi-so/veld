# Veld — default design brief

My personal default design system for proof-of-concept projects. The goal is a screen that looks finished and unmistakably mine in minutes, with zero design decisions per project. Follow the constraints exactly; explore freely inside them.

## Identity in one line

Soft modern minimalism on warm paper: near-mono with a single forest green accent, pill-soft geometry, Plus Jakarta Sans. The name is the reference: the winter Highveld, dry-grass gold with green living in it. When a visual question isn't answered below, that image decides.

## Palette

Warm neutrals only, plus one accent, plus one error red. Nothing else.

- Page: #F6F1E8 (paper)
- Card / raised surface: #FDFBF7
- Ink (primary text): #292019
- Muted text: #74695C
- Hairline border: #E2DACB
- Accent (forest green): #1E6B4C, on-accent #ECFDF3, tint #DCEBE0 with #14442F text
- Error only: #A3341F
- Dark mode is warm dark (brown-black #1C1712, lifted green #57A87F), never blue-black

## Colour discipline

At most one green-filled element per view. Green may also appear as a text link or a small tint chip, sparingly. Everything else is ink on paper. No blue links, no rainbow charts (charts use greens and earth tones), no gradients.

## Type

One family for everything: Plus Jakarta Sans, weights 400 and 500 only. Display is the same family, larger, weight 500, slightly tight tracking. JetBrains Mono for code and data. No serif anywhere.

## Shape and surface

Generous radii: 16px controls, 20px cards, fully rounded pill buttons. Flat surfaces with 0.5–1px warm hairline borders. Shadows only on floating layers (popovers, dialogs) and kept soft and small. Generous whitespace; nothing touches an edge.

## Motion

Quiet and quick: small fades and 150–250ms ease-out transforms. No springy bounces, no scroll theatrics.

## Never

No terracotta or clay accents, no serif display type, no cream-plus-serif editorial look (reads as Anthropic and as the current AI-startup default). No cool grey Tailwind defaults. No glassmorphism, gradients, noise textures, or drop-shadow stacks.

## Per-project levers (may change per project)

Density (comfortable by default, compact for dense tools), accent hue if the project truly demands it, an added display face for content-heavy sites.

## Constants (never change)

Warm temperature, soft geometry, mono discipline, two type weights, quiet motion.
