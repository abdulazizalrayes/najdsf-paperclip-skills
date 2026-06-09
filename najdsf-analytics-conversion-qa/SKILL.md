---
name: najdsf-analytics-conversion-qa
description: NajdSF-only analytics, conversion tracking, CRO, contact form, and attribution QA skill for non-visual measurement and lead-generation reliability.
---

# NajdSF Analytics and Conversion QA

Use this skill for NajdSF analytics, GTM/GA4, Search Console, form preservation, conversion events, and non-visual CRO verification.

## Boundaries

- Work only on `https://najdsf.com` and NajdSF-owned accounts.
- Owner emails/accounts in scope only when explicitly confirmed for NajdSF.
- Do not use or overwrite another company's Gmail, analytics, GTM, Search Console, Vercel, GitHub, or Paperclip assets.

## Required Checks

- Confirm GA4/GTM snippets are present only where intended and do not duplicate events.
- Confirm contact form events are measurable without changing user-visible behavior.
- Confirm production contact form endpoint works through the approved non-cPanel sender before any cPanel retirement recommendation.
- Confirm form validation, success/failure states, spam/abuse controls, and privacy-safe event payloads.
- Confirm key conversion events: contact form submit, quote request click, phone click, email click, language switch, and service page engagement.
- Confirm Search Console sitemap and indexing monitoring are recorded in Paperclip.
- Check CRO basics without visual changes: first-viewport offer clarity, trust signals, CTA availability, form friction, and proof gaps. Put visual/content recommendations into owner-approval queue.

## Privacy and Security

- Do not place secrets in prompts, docs, code comments, repos, logs, or Paperclip comments.
- Do not send test emails or change sender behavior unless explicitly approved or already within the approved test scope.
- Do not collect unnecessary personal data in analytics events.

## Output Standard

Every update must include:

- Findings
- What exists
- What changed
- Tests / verification
- Risks
- Rollback plan
- Owner decisions needed
- Next actions
