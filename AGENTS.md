## Commands

```sh
pnpm dev              # dev server (port 4321)
pnpm build            # build to dist/
pnpm preview          # preview production build
pnpm astro            # astro CLI passthrough
astro dev --background  # headless dev server
astro dev stop|status|logs  # manage background server
```

## Style

- **Tailwind v4** via `@tailwindcss/vite` plugin. No PostCSS config.
- Dark mode: `.dark` class on `<html>`. Toggled via localStorage `theme` key.
- Dark variant: `@custom-variant dark (&:where(.dark, .dark *))`.

## Import paths

`@/*` maps to `src/*` (tsconfig path alias).

## Components

Vue components in `src/components/*.vue`. Astro components in `src/**/*.astro`.

## Package manager

pnpm 11. `packageManager` field in `package.json`. Do not use npm.

## Notes

- No test, lint, or typecheck scripts configured.
- `CLAUDE.md` stale copy of old AGENTS.md — ignore it.
