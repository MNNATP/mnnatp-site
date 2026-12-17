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
3. Point mnnatptax.com at Netlify (keep Google Workspace MX/TXT records).
4. Update event JSON-LD when events change; drop past events.
5. Submit the sitemap in Google Search Console.
