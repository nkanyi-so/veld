# Veld

Veld is my personal default design system for proof-of-concept projects: soft modern minimalism on warm paper. Near-mono with a single forest green accent, pill-soft geometry, and Plus Jakarta Sans (weights 400 and 500) with JetBrains Mono for code and data. The name is the reference — the winter Highveld, dry-grass gold with green living in it — and when a visual question isn't answered in the brief, that image decides. See [`design-brief.md`](./design-brief.md) for the full palette, colour discipline, type, shape, motion rules, and the list of things Veld never does.

## Usage

### shadcn/ui on Tailwind v4

[`theme.css`](./theme.css) is a drop-in `globals.css` for shadcn/ui on Tailwind v4. Copy it over your project's `app/globals.css`, then:

1. Load the fonts (Next.js example):

   ```tsx
   import { Plus_Jakarta_Sans, JetBrains_Mono } from "next/font/google"

   const sans = Plus_Jakarta_Sans({ subsets: ["latin"], variable: "--font-jakarta" })
   const mono = JetBrains_Mono({ subsets: ["latin"], variable: "--font-mono-jb" })

   <html className={`${sans.variable} ${mono.variable}`}>
   ```

2. Make buttons pills: in `components/ui/button.tsx`, swap `rounded-md` for `rounded-full`.

Dark mode is warm dark (brown-black, lifted green) and is toggled with the `.dark` class.

### Claude Design

This repo is importable into Claude Design as a design system — point it at the repo and it will pick up `theme.css` for tokens and `design-brief.md` for the rules and rationale.
