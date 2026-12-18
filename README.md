# MN NATP chapter website

Static site for the Minnesota Chapter of the National Association of Tax Professionals (mnnatptax.com).

- `index.html` — the whole site (one page, no build step)
- `logo-mn.png` — NATP Minnesota logo

Hosting: Netlify, deploying from the `main` branch of MNNATP/mnnatp-site. No build command; publish directory is the repo root.

Status: draft preview for board review. The page carries a `noindex` tag until launch.

## SEO

- `<head>` carries title, description, canonical (https://mnnatptax.com/), Open Graph/Twitter tags and JSON-LD (Organization, WebSite, both events).
- `robots.txt` + `sitemap.xml` point at mnnatptax.com.
- Social share image: `og-image.png` (1200×630). Icons: `favicon-32.png`, `apple-touch-icon.png`.

## Launch checklist

1. Remove the `<meta name="robots" content="noindex, nofollow">` tag.
2. Remove the yellow draft banner and the light/dark toggle script.
3. Point mnnatptax.com at Netlify: replace only the Squarespace Domain Forwarding A records (and remove the Workspace naked-domain redirect). Keep MX smtp.google.com and all TXT/CNAME email records below.
4. Update event JSON-LD when events change; drop past events.
5. Submit the sitemap in Google Search Console.

## Email DNS (done 2026-12-18, Squarespace)

- TXT @ — SPF: v=spf1 include:_spf.google.com include:zcsend.net ~all (Google Workspace + Zoho Campaigns; one SPF record only)
- TXT 181315._domainkey — Zoho Campaigns DKIM
- TXT google._domainkey — Google Workspace DKIM
- TXT _dmarc — v=DMARC1; p=none (monitoring; tighten later)
- CNAME zma — 952018125.zcsend.net (Zoho custom return path)
- MX @ — smtp.google.com (Workspace mail)
