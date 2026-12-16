# Architecture

How michellesartorio.com is put together. Paths are illustrative; the source repo is private.

## Request flow

```
Browser
  |
  v
Locale middleware (next-intl)
  |  reads the URL, picks EN or ES, rewrites to /[locale]/...
  |  skips static files, API routes and the CV PDF
  v
App Router page under src/app/[locale]/
  |  loads the message bundle for that locale
  |  reads MDX content for that locale when the page needs it
  v
Rendered HTML + JSON-LD + per-page Open Graph image URL
```

## Folder shape

```
src/
  app/
    [locale]/            pages: home, blog, case-studies, resources, privacy
    api/og/              server-rendered Open Graph images
  components/
    sections/            hero, about, projects, case studies, skills, FAQ, contact
    blog/  resources/    content layouts
    motion/              animation wrappers that respect reduced motion
  hooks/                 consent state, reduced-motion detection
  i18n/
    messages/en.json     UI strings, English
    messages/es.json     UI strings, Spanish
    routing.ts           locale list and default
  lib/
    mdx.ts               reads content files, parses front matter
    structuredData.ts    JSON-LD builders
    consent.ts           cookie consent storage
content/
  en/blog  en/resources
  es/blog  es/resources
public/
  case-studies/          flow diagrams and output screenshots
  cv/                    downloadable PDF
```

## Decisions

| Decision | Why |
|---|---|
| Content as MDX files, one per language | No CMS to maintain. A post is a pull request. Both languages ship together or not at all. |
| Middleware-based locale routing | URLs stay clean (`/es/blog/...`) and search engines index each language separately. |
| Analytics behind consent | Visitors from the EU and Israel get a real choice. Scripts do not load until they say yes. |
| Smooth scroll on desktop only | Lenis adds weight and fights native scrolling on phones. It is disabled below 1024px. |
| Backgrounds deferred past first paint | The animated hero background is the heaviest asset. Loading it after content keeps the first render fast. |
| CSP in the framework config, not a hosting dashboard | The policy lives with the code, is reviewed in pull requests, and travels with the repo. |

## Performance habits

- Heavy visual components are loaded with dynamic imports after the page is interactive.
- Motion is capped: few animated elements per view, all disabled under `prefers-reduced-motion`.
- Fonts are loaded through Next.js font handling to avoid layout shift.
