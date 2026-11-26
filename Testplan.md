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
| Lighthouse over time | Speedlify | Same metrics, automated | multiple runs |
| Functional | Playwright | Menu open/close, focus trap, links | per framework |
| Accessibility | Playwright + axe | Number of a11y errors | per framework |
| Without JavaScript | Playwright (`javaScriptEnabled: false`) | Is the content there without JS? | per framework |
| Bundle size | Playwright (network) | KB of JS / CSS / HTML / fonts, number of requests | per framework |
| Build | Terminal | Build time, output folder size, number of dependencies | 3x → average |

## Conditions
- Device / browser: MacBook - Chrome
- Lighthouse: default mobile throttling, incognito, no extensions
- Hosting: Netlify or Local

## Recording results
Raw results go in issue #5 and the Playwright issue, and the conclusions go in the wiki.