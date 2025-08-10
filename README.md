
# AbiKem Montessori — Kingster-inspired static site (Netlify-ready)

This repo is a static, Netlify-friendly version of your site with a Kingster-style layout (no PHP/WordPress).
Push to GitHub and connect the repo to Netlify. No build step required.

## Structure
- `index.html` — Home
- `programs.html`, `curriculum.html`, `admissions.html`, `parents.html`, `faq.html`, `contact.html`
- `assets/css/kingster.css`, `assets/js/site.js`, `assets/img/`
- `404.html`, `robots.txt`, `sitemap.xml`, `netlify.toml`

## Customize
- Replace `/assets/img/*.jpg` with your photos.
- In `contact.html`, update the Formspree endpoint or swap for your preferred form provider.
- Update address/map link if needed.

## Deploy
1. Create a GitHub repo and push these files.
2. In Netlify, “Add new site” → “Import from GitHub” → pick the repo.
3. Build command: _none_. Publish directory: root (`/`).
4. Set domain in Netlify and you're live.
