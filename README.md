<div align="center">

# michellesartorio.com

**Bilingual portfolio site, English and Spanish, built with Next.js and deployed on Vercel.**

![Status](https://img.shields.io/badge/Status-Live-brightgreen?style=for-the-badge)
![Languages](https://img.shields.io/badge/Languages-EN%20%2B%20ES-blue?style=for-the-badge)
![Commits](https://img.shields.io/badge/Commits-126-lightgrey?style=for-the-badge)

![Next.js](https://img.shields.io/badge/Next.js_16-000?style=flat-square&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=000)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS_v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000?style=flat-square&logo=vercel&logoColor=white)

**Live:** [michellesartorio.com](https://michellesartorio.com)

</div>

---

## What it is

My personal portfolio: who I am, what I build, case studies of automations running in production, a short blog, and free resources. One codebase serves two languages with full routing, metadata and content in each.

The source code is private. This repo documents how the site is built, the decisions behind it, and what it demonstrates.

---

## Features

| Area | What is there |
|---|---|
| **Bilingual routing** | `/` for English, `/es` for Spanish. Every page, menu label, metadata string and content file exists in both languages. |
| **Content pipeline** | Blog posts and resources are MDX files with front matter, read at build time. Adding a post means adding one file per language. |
| **Case studies** | Dedicated section with flow diagrams and real output screenshots from live automations. |
| **Open Graph images** | Generated on the server per page, so every shared link gets its own preview card. |
| **Structured data** | JSON-LD on key pages for search engines. |
| **Cookie consent** | Analytics load only after consent. A manage-cookies control on the privacy page lets visitors change their choice. |
| **Reduced motion** | Animations respect the visitor's system setting. Heavy backgrounds load after the first paint. |
| **Downloadable CV** | In-page CV viewer with a direct PDF download. |

---

## Stack

| Layer | Choice |
|---|---|
| Framework | Next.js 16, App Router, React 19 |
| Language | TypeScript |
| Styling | Tailwind CSS v4, shadcn/ui primitives |
| Motion | Framer Motion, GSAP, Lenis smooth scroll on desktop only |
| i18n | next-intl with locale middleware |
| Content | MDX via next-mdx-remote and gray-matter |
| Analytics | Vercel Analytics and Speed Insights, consent-gated |
| Hosting | Vercel |

---

## Security choices

- **Content Security Policy** set in the Next.js config: scripts and connections limited to the site and Vercel's analytics hosts, `frame-ancestors 'none'`, `object-src 'none'`, `form-action 'self'`.
- **No `unsafe-eval` in production.** The token Next.js needs for hot reload is added only when `NODE_ENV` is development, so production builds compile it out.
- **No secrets in the repo.** The `.gitignore` covers every `.env` variant. A full history scan found no keys, tokens or webhooks.
- **Dependency audit notes live in the config.** A known npm audit false positive is documented inline with the reason it does not apply, so future reviewers do not repeat the analysis.

---

## Build history

| Period | What happened |
|---|---|
| April 2026 | Initial build. Over 100 commits in the first month: layout, sections, i18n, content pipeline, motion. |
| May 2026 | Polish, performance passes, accessibility fixes. |
| July 2026 | Positioning refresh, copy updates. |
| December 2026 | Case studies section, The Builder's Apprentice section, CV refresh. |

Built with Claude Code as the pair programmer. Every visual change ran through a taste and accessibility check before shipping.

---

## What this demonstrates

- Shipping and maintaining a production Next.js site over nine months, not a one-weekend template.
- Internationalization done fully: routes, metadata, content and UI strings, not a translate button.
- Security headers and consent handled on a personal site, where most people skip them.
- Content as files, so writing a post needs no CMS and no database.

---

## Related

- [AI Ops Case Studies](https://github.com/sartoriomi-ops/ai-ops-case-studies): the automations featured on the site, with flow diagrams and results.
- [The Builder's Apprentice](https://thebuildersapprentice.com): AI-for-beginners brand, launched December 2026.

---

Built by [Michelle Sartorio](https://michellesartorio.com)
