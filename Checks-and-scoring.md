# Checks and scoring

## What is checked

105 rules in 15 categories, plus 9 site-wide checks. The generated list with every rule's ID, title and severity is [`docs/rules.md`](https://github.com/Abdulkader-Safi/sitevet/blob/main/docs/rules.md), or run `sitevet rules`.

| Category | Rules | Covers |
| --- | --- | --- |
| `core-seo` | 11 | Title, meta description, H1, canonical, charset, viewport, indexability, Open Graph basics |
| `content` | 6 | Heading order, word count, empty headings, keyword stuffing, text to HTML ratio, `lang` |
| `links` | 5 | Broken internal and external links, redirect chains, anchor text, external `rel` |
| `images` | 6 | Alt text, dimensions, formats, lazy loading, file names, empty `src` |
| `structured-data` | 13 | JSON-LD validity and types, Organization, Article, breadcrumbs, FAQPage, HowTo |
| `security` | 12 | HTTPS, HSTS, CSP and the other security headers, mixed content, secure cookies, server and framework disclosure |
| `crawlability` | 6 | robots.txt present and valid, sitemap, indexability, canonical, `X-Robots-Tag` |
| `url-structure` | 8 | Lowercase, hyphens, spaces, ASCII, query parameters, readable words, length, path depth |
| `social-media` | 4 | Twitter card, absolute `og:image`, `og:url` matching the canonical, profile links |
| `internationalization` | 2 | hreflang |
| `legal` | 6 | Privacy, terms, cookie consent, contact, refund page, ads or affiliate disclosure |
| `analytics` | 2 | Analytics tag and consent mode |
| `eeat` | 7 | Author, dates, citations, about page, contact details, editorial policy, NAP consistency |
| `accessibility` | 1 | The full axe-core pass (needs a browser) |
| `performance` | 16 | Render-blocking scripts, caching, compression, Core Web Vitals, fonts, HTTP version, third-party scripts |

### Site-wide checks

These run once after the crawl and compare pages:

`core-seo/duplicate-title`, `core-seo/duplicate-description`, `content/duplicate-h1`, `content/near-duplicate` (pages 80% similar or more), `crawlability/orphan-pages` (in the sitemap, linked from nowhere), `crawlability/click-depth` (deeper than `click_depth_warn`), `links/internal-redirects`, `crawlability/sitemap-not-crawlable` and `crawlability/missing-from-sitemap`. Each finding lists the pages it affects.

### Measurements

Next to the findings, every page gets measurements that never touch the score: title and description lengths, link and heading tables, Open Graph and Twitter tags, word counts and readability in the page's language, keyword tables, answer-engine signals (an answer near the top, question headings, AI crawler access, `llms.txt`), the structured data tree, author and dates, the tech stack (analytics, ad pixels, CMS, frameworks and CDN, found from scripts, markup, headers, cookies and meta tags), and with `--browser` the full timing breakdown. The site-wide measurements count each vendor across pages.

### Tech stack

sitevet recognises 36 vendors from its own signature list (no Wappalyzer data):

| Type | Vendors |
| --- | --- |
| Analytics | Google Analytics, Google Tag Manager, Hotjar, Microsoft Clarity, Matomo, Plausible, Fathom |
| Ad pixel | Google Ads, Meta Pixel, TikTok Pixel, LinkedIn Insight Tag, X Pixel, Pinterest Tag, Snap Pixel |
| CMS | WordPress, Shopify, Webflow, Wix, Drupal, Joomla, Squarespace, Ghost |
| Framework or library | React, Next.js, Vue, Nuxt, Angular, Svelte, jQuery, Laravel |
| CDN or host | Cloudflare, Fastly, Akamai, Amazon CloudFront, Vercel, Netlify |

A vendor counts as found when any of its patterns match a `<script src>` URL, the raw HTML, a response header, a cookie the page sets, or a meta tag such as `generator`.

Each page gets the `analytics/tech-stack` table, one row per vendor. Its Found by column shows the first match, for example `script https://www.googletagmanager.com/gtag/js?id=G-...`, `header cf-ray` or `meta generator "WordPress 6.5"`. A cookie match reports only the cookie name (`cookie laravel_session`). The value can be a session secret, so it never reaches the report.

Laravel is found by its default `laravel_session` cookie. A renamed session cookie or an `XSRF-TOKEN` also counts when its value is Laravel's encrypted format (it starts with `eyJpdiI6`). Another framework's `*_session` cookie does not.

The site-wide `site/tech-stack` table counts the pages each vendor appears on. Both tables are measurements and never move a score. The `analytics/tag-present` rule still decides the analytics finding.

The signatures live in [`crates/sitevet/data/fingerprints.toml`](https://github.com/Abdulkader-Safi/sitevet/blob/main/crates/sitevet/data/fingerprints.toml). Adding a vendor is one `[[vendor]]` entry there, with no engine change. Open a pull request if one you need is missing.

## Rendered checks

7 rules need a rendered page: `accessibility/axe`, `performance/lcp`, `performance/cls`, `performance/ttfb`, `performance/dom-size`, `performance/page-weight` and `performance/request-count`.

| Setup | What happens |
| --- | --- |
| `--browser` | Every page renders in your installed Chrome: axe-core, Core Web Vitals, timings, slow requests |
| `SITEVET_PSI_KEY`, no browser | The first `psi_max_pages` pages (default 5) go to PageSpeed Insights, which fills the same 7 rules |
| Neither | The 7 rules are listed under "Skipped rules" and do not touch the score |

INP always shows "not measurable without interaction": an audit never clicks or types, and INP needs a real interaction.

## Scoring

Each finding has a status and a severity.

**A page score** (0 to 100) weighs findings by severity: error 10, warning 4, info 1. A pass earns its full weight, a warn a quarter of it, a fail nothing. Info results and skipped rules do not count at all.

**A category score** uses the same formula over every finding in that category, across all pages, plus the site-wide findings in it.

**The overall score** starts at 100 and subtracts a penalty for each rule, by the share of pages it fails or warns on: an error-severity rule costs up to 22 points, a warning 11, an info 1, and a warn counts 55% of a fail. A rule failing on half the pages costs half its weight. Site-wide findings subtract the same way, scaled by the share of pages they affect.

Measurements, info findings and skipped rules never move any score.
