---
name: najdsf-technical-indexing-qa
description: NajdSF-only technical SEO and indexing QA skill for sitemap, robots, redirects, canonicalization, schema, security headers, and production verification.
---

# NajdSF Technical Indexing QA

Use this skill when validating or fixing NajdSF technical SEO, indexing, crawlability, production routing, or non-visual website quality.

## NajdSF Boundaries

- Production domain: `https://najdsf.com`
- Online Paperclip: `https://ai.eijarat.com/NAJ`
- GitHub/Vercel project: NajdSF only
- Never use another company's Search Console, analytics, repo, Vercel project, Paperclip task, or credentials.

## Required Checks

- Crawl sitemap URLs and confirm every URL returns HTTP 200 with self-canonical and `index, follow`.
- Confirm sitemap contains only actual canonical NajdSF URLs, no `vercel.app`, no `www` variants, no tracking-parameter URLs, and no old migration/template pages.
- Confirm common legacy paths (`/blog`, `/news`, `/portfolio`, `/projects`, `/case-studies`, `/ajax/*`, `/migration/*`) are either intentionally live NajdSF pages or return a proper 404.
- Confirm `robots.txt` allows intended crawling and points to the canonical sitemap.
- Confirm redirects are intentional: `www` to apex, `/index.html` to `/`, and trailing slash variants to canonical paths.
- Validate hreflang clusters for all active languages and service pages.
- Validate structured data syntax and truthfulness. Do not invent reviews, FAQs, clients, awards, or case studies.
- Check security headers and sensitive file exposure: package files, scripts, migration bundles, env files, backups, and internal docs must not be public.
- Verify production after every deploy using `https://najdsf.com`, not a `vercel.app` URL.

## Fix Policy

Safe autonomous fixes:

- Non-visual redirects, rewrites, 404 guards, robots/sitemap corrections, canonical/hreflang/schema fixes, headers, sitemap resubmission notes, and removal/blocking of template junk.

Stop for approval:

- Visual changes, production DNS changes, deletion of business/user data, email behavior changes, paid tools/ads, credentials, or legal/commercial commitments.

## Completion Evidence

Record in Paperclip:

- Exact URLs checked
- HTTP statuses
- Sitemap URL count
- Search Console status when accessible
- Code commit/deployment IDs
- Tests run
- Rollback commit or deployment
