# Test plan: framework comparison

## What I'm testing
- **Page:** homepage (nav, hero, footer). The project has no detail pages,
  so I'm comparing a single page on mobile and desktop.
- **Frameworks:** SvelteKit (team project, baseline), Eleventy, Astro, Next.js

| Framework | Live URL | Branch | Rendering strategy |
|---|---|---|---|
| SvelteKit | ... | `dev-web` | SSR + hydration (or prerender) |
| Eleventy | ... | `11ty-prologg` | SSG, no framework JS |
| Astro | ... | `astro` | SSG, 0 KB framework JS by default |
| Next.js | ... | `next.js` | ... |

## Tests
| Test | Tool | What it measures | Repetitions |
|---|---|---|---|
| Lighthouse | PageSpeed Insights / DevTools | Performance, A11y, Best Practices, SEO, LCP, CLS, TBT | 3x mobile, 3x desktop → median |
| Lighthouse