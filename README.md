# MN NATP chapter website

Static site for the Minnesota Chapter of the National Association of Tax Professionals (mnnatptax.com).

- `index.html` — home page
- `scholarships.html` — scholarship program page (served at /scholarships)
- No build step
- `logo-mn.png` — NATP Minnesota logo

Hosting: Netlify, deploying from the `main` branch of MNNATP/mnnatp-site. No build command; publish directory is the repo root.

Status: draft preview for board review. The page carries a `noindex` tag until launch.

## SEO

- `<head>` carries title, description, canonical (https://mnnatptax.com/), Open Graph/Twitter tags and JSON-LD (Organization, WebSite, both events).
- `robots.txt` + `sitemap.xml` point at mnnatptax.com.
- Social share image: `og-image.png` (1200×630). Icons: `favicon-32.png`, `apple-touch-icon.png`.

## Launch checklist

1. Remove the `<meta name="robots" content="noindex, nofollow">` tag from BOTH `index.html` and `scholarships.html`.
2. On both pages, delete only the block marked `DRAFT ONLY` (the `.draft`/`.tog` style block), the `.draft` banner div and the toggle `<script>`. Do not delete the header/nav style block below it. The site then renders in light mode only.
3. Update the copyright year in both footers.
4. Point mnnatptax.com at Netlify: replace only the Squarespace Domain Forwarding A records (and remove the Workspace naked-domain redirect). Keep MX smtp.google.com and all TXT/CNAME email records below.
5. Confirm info@ and scholarships@ deliver (info@ group members added).
6. Submit the sitemap in Google Search Console.
7. After Jan 11, 2027: update hero, "Next event" card, event card and JSON-LD; drop past events.

## Email DNS (done 2026-12-18, Squarespace)

- TXT @ — SPF: v=spf1 include:_spf.google.com include:zcsend.net ~all (Google Workspace + Zoho Campaigns; one SPF record only)
- TXT 181315._domainkey — Zoho Campaigns DKIM
- TXT google._domainkey — Google Workspace DKIM
- TXT _dmarc — v=DMARC1; p=none (monitoring; tighten later)
- CNAME zma — 952018125.zcsend.net (Zoho custom return path)
- MX @ — smtp.google.com (Workspace mail)
