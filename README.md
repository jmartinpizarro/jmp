# jmp

My personal component library: Astro components + Tailwind CSS v4, zero client JavaScript.

```
packages/ui   → @jmp/ui: components (.astro) and design tokens (theme.css)
apps/docs     → Astro site to preview components and a sample MDX post
```

## Develop

```sh
npm install
npm run dev      # http://localhost:4321
```

## Use in another Astro project

```css
/* src/styles/global.css */
@import "tailwindcss";
@import "@jmp/ui/theme.css";
```

```astro
---
import { Hero, Section, ProjectCard } from "@jmp/ui";
---
```

The theme registers its own `@source`, so Tailwind picks up the library's classes automatically.

## Tokens

| Token | Use |
| --- | --- |
| `paper`, `surface` | backgrounds |
| `ink`, `muted` | text |
| `line` | hairline borders |
| `accent` | the single highlight colour |
| `font-serif` / `font-sans` / `font-mono` | Newsreader / Inter / JetBrains Mono |
| `max-w-prose` / `max-w-page` | 40rem reading column / 64rem layout |

Light and dark palettes follow `prefers-color-scheme`.
