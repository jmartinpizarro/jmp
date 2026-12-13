# jmp

My personal component library: Astro components + Tailwind CSS v4, zero client JavaScript.

```
packages/ui   → @jmartinpizarro/ui: components (.astro) and design tokens (theme.css)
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
@import "@jmartinpizarro/ui/theme.css";
```

```astro
---
import { Hero, Section, ProjectCard } from "@jmartinpizarro/ui";
---
```

The theme registers its own `@source`, so Tailwind picks up the library's classes automatically.

## Publish

Configure npm trusted publishing for `@jmartinpizarro/ui` with the GitHub repository
`jmartinpizarro/jmp` and workflow `publish.yml`. To publish a release, update
the version in `packages/ui/package.json` and `package-lock.json`, then create
and push a matching tag on a commit in `main`:

```sh
git tag v1.0.0
git push origin v1.0.0
```

The workflow builds the docs and publishes `@jmartinpizarro/ui` to npm. The tag must match
the package version exactly and point to a commit reachable from `main`.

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
